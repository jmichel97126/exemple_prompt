# Application Backend — Copilot Instructions

> **Référence complète :** [constitution.md](../.specify/memory/constitution.md) · [ADR-001](../.specify/memory/decisions/ADR-001-archunit-java21.md) · [ADR-002](../.specify/memory/decisions/ADR-002-cross-module-infra-usersync.md) · [Glossaire](../.specify/memory/glossary/glossaire-metier.md)

---

## Stack & versions fixes

- **Java 21** · **Spring Boot 3.5.12** · **Maven** (`.\mvnw.cmd`)
- ArchUnit 1.4.1 + ASM 9.7 → **ne pas dépasser Java 22** (bytecode incompatible — ADR-001)
- MapStruct 1.6.3 uniquement pour le mapping infra — pas de mappers Spring

---

## Architecture hexagonale — structure de packages

```
com.sogeti.wavecare.<module>/
  domain/
    model/          — agrégats (constructeur privé, factory create/reconstitute), VOs (records), enums
    event/          — records immuables, requireNonNull dans compact constructor
    policy/         — final class, static uniquement
    service/        — final class, static uniquement
    exception/      — RuntimeException métier
  application/
    port/in/        — interfaces *UseCase + Command/Query records
    port/out/       — interfaces ports sortants (Long en paramètre, jamais TypedId)
    usecase/        — @Service uniquement ici (command/ et query/)
    usecase/dto/    — DTOs de réponse
    usecase/mapper/ — mapping manuel ou MapStruct, pas de bean Spring
  infrastructure/
    in/web/         — @RestController, @RestControllerAdvice
    out/            — *Adapter (@Component), @Entity, JpaRepository, mail
```

### Règles de dépendance (vérifiées par ArchUnit — 18 règles)

| Couche           | Peut dépendre de        | Interdit                                     |
|------------------|-------------------------|----------------------------------------------|
| `domain`         | —                       | `application`, `infrastructure`, Spring, JPA |
| `application`    | `domain`                | `infrastructure`, Spring HTTP, JPA           |
| `infrastructure` | `application`, `domain` | —                                            |
| `config`         | Tout                    | —                                            |

**Exception ADR-002 :** `ResetPasswordPersistenceAdapter` → `UserRepository` (cross-infra, jamais cross-domain).

---

## Gotchas critiques

### Typed value objects (`PatientId`, `TicketId`)
- Les **ports OUT gardent `Long`** — les adapters font le pont `Long ↔ TypedId` en interne
- Ne jamais laisser fuiter un `*Id` dans un port, un DTO ou un contrat REST — unwrap via `.value()`

### Domain events
- Publiés via `ApplicationEventPublisher` depuis les UseCases
- Listeners : `@TransactionalEventListener(phase = AFTER_COMMIT)` + `@Async("applicationTaskExecutor")`

### Tests IT avec `@MockBean JavaMailSender`
- Ajouter `management.health.mail.enabled: false` dans `application-test.yml` — sinon `mailHealthContributor 'beans' must not be empty` fait échouer le contexte Spring

---

## Tests

```bash
.\mvnw.cmd test      # Unitaires — 217 tests, 0 failure (seuil à ne pas régresser)
mvn verify           # Suite complète unit + IT (Docker requis)
.\mvnw.cmd compile   # Vérification compilation seule
```

- Unitaires : Mockito pur, **pas de Spring context**, MockMvc `standaloneSetup` pour les controllers
- IT (`*IT.java`) : `@SpringBootTest` + `AbstractIntegrationTest` (Testcontainers PostgreSQL + Keycloak)

---

## Sécurité & API

- Auth JWT/OAuth2 Keycloak — realm `Keycloak_WaveCare`, rôles `ADMINISTRATOR` / `RADIOLOGIST`
- `@PreAuthorize` systématique sur toute opération d'écriture
- Pas de PII dans les logs (`email`, `firstName`, `lastName`, `nss`, `ins`)
- Base REST : `/api/v1/` — **jamais modifier un contrat API** sans contract-test + approbation SME
- Endpoints publics : `POST /api/v1/tickets`, `POST /api/v1/login`, `/api/v1/password-reset/**`
- Toute modification de schéma DB → migration Liquibase dans `src/main/resources/liquibase/`
- Pagination (`Pageable`) obligatoire sur tous les endpoints liste

---

## Interdictions

- Pas de logique métier dans les controllers
- Pas de `@Service` / `@Component` Spring dans le domaine
- Pas d'entité JPA (`@Entity`) hors de `..infrastructure.out.persistence..`
- Pas d'entité JPA exposée via l'API REST
- Pas de SQL natif sans paramètres liés
