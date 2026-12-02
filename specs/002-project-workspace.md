# SPEC-002 — Project Workspace и persistence

**Статус:** Draft  
**Версия:** 0.1  
**Приоритет:** High  
**Этап:** Неделя 2  
**Связанные документы:** `PLAN.md`, `PRODUCT-000`, `ADR-001`

## 1. Цель

Создать минимальное постоянное рабочее пространство проекта, на котором позднее будут строиться Source Intake, Discovery и Planning. Эта спецификация не реализует требования, планирование, embeddings или загрузку репозиториев.

## 2. Scope

Входит:
- создание проекта;
- получение проекта по ID;
- список проектов с pagination;
- хранение сообщений диалога, привязанных к проекту;
- хранение append-only ProjectEvent для ключевых пользовательских/системных событий;
- PostgreSQL, SQLAlchemy 2 Async, Alembic;
- транзакции, валидация, обработка ошибок и тесты.

Не входит:
- authentication/authorization для внешних пользователей (если приложение пока single-user local, зафиксировать это ограничение);
- SourceAsset upload и parsing;
- Requirement/Task/Plan entities;
- vector search;
- фоновые очереди;
- frontend.

## 3. Предлагаемые сущности

### Project
- `id`: UUID primary key
- `name`: non-empty string, bounded length
- `description`: nullable text
- `created_at`, `updated_at`: timezone-aware timestamps
- `archived_at`: nullable timestamp (soft archive)

### Conversation
- `id`: UUID primary key
- `project_id`: FK to Project
- `created_at`, `updated_at`

### Message
- `id`: UUID primary key
- `conversation_id`: FK to Conversation
- `role`: constrained enum (`system`, `user`, `assistant`)
- `content`: text
- `created_at`: timestamp
- optional metadata JSON for request/model metadata; never store secrets

### ProjectEvent
- `id`: UUID primary key
- `project_id`: FK to Project
- `event_type`: bounded string/enum
- `payload`: JSON object validated by application layer
- `created_at`: timestamp
- `actor`: `user` or `system` for MVP

ProjectEvent is an audit/history aid, not a replacement for normalized current-state tables. Do not store all project state only as arbitrary JSON.

## 4. API (initial proposal)

- `POST /api/v1/projects` — create project
- `GET /api/v1/projects` — paginated project list
- `GET /api/v1/projects/{project_id}` — get project
- `POST /api/v1/projects/{project_id}/conversations` — create conversation
- `GET /api/v1/projects/{project_id}/conversations/{conversation_id}/messages` — paginated messages

Exact response DTOs, pagination convention and error schema must be fixed before implementation. All child resource access must verify that the resource belongs to the project in the path.

## 5. Architecture constraints

- Router handles HTTP mapping only.
- Application service owns use case orchestration.
- Domain/application code must not depend on FastAPI or SQLAlchemy.
- Repository abstractions are introduced only where they improve testability or isolate persistence; avoid generic repository frameworks.
- Database sessions are request/use-case scoped; transaction boundaries are explicit.
- Migrations must be reproducible from an empty database.

## 6. Non-functional and safety requirements

- UUIDs are not authorization; do not claim multi-user security until authentication and access control exist.
- Foreign-key constraints and indexes support project-scoped queries.
- Pagination has bounded page size.
- Message content and event payloads are untrusted data.
- No secrets or full environment configuration are persisted in messages/events.
- Use timezone-aware timestamps.

## 7. Tests

- Unit tests for application use cases and validation.
- Integration tests against a disposable test PostgreSQL database.
- Tests for cross-project resource access (must not leak another project's child records).
- Tests for pagination boundaries, missing IDs, transaction rollback and migration from empty DB.

## 8. Acceptance criteria

- [ ] Project create/get/list works through API.
- [ ] Conversation and messages are scoped to a project.
- [ ] Project events are persisted for defined actions.
- [ ] Cross-project child resource access is rejected/not found.
- [ ] Pagination is bounded and deterministic.
- [ ] Migrations build schema from an empty database.
- [ ] Application/domain use cases can be tested without FastAPI.
- [ ] Integration tests use a test database and pass.
- [ ] README explains local setup and the single-user/auth limitation.

## 9. Open questions before approval

- Will the MVP be strictly local single-user, or should authentication be included? Default recommendation: local single-user first, but document the limitation.
- Should conversation messages be persisted from day one, or should the first Project Workspace only store project metadata? Keep them only if they are used by Discovery.
- Which pagination convention will the API use (limit/offset or cursor)? Choose one consistently.
