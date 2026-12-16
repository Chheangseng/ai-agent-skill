---
name: golang-gin-clean-architecture
description: Write clean, maintainable Go services using Gin with domain-based folder structure, explicit domain errors, centralized HTTP error mapping, and context-aware logging.
---

# Golang Gin Clean Architecture Skill

## Core Principles

1. **Domain-first organization:** Group files by business domain (`ledger`, `auth`, `chat`, `billing`) rather than splitting the entire repo into flat `controllers/`, `services/`, and `repositories/` folders.
2. **Dependency direction:** HTTP handlers (`gin`) depend on domain application/service interfaces; services depend on repository/gateway interfaces; persistence and external SDKs implement those interfaces. Never import `gin` inside domain service or repository packages.
3. **Explicit error flow:** Domain and data layers return typed or sentinel errors enriched with context (`fmt.Errorf("...: %w", err)`). Only the HTTP transport layer maps errors to HTTP status codes and JSON responses.
4. **Context propagation:** Pass `context.Context` as the first parameter across service, repository, and outbound client calls for cancellation, deadlines, request IDs, and structured logging.
5. **Fail fast and validate at boundaries:** Bind and validate request payloads/params/headers at the Gin handler boundary; keep domain invariants inside service methods.

---

## Domain-Based Project Structure

```text
cmd/
  api/
    main.go                  # Wire config, DB, logger, domains, and Gin router
internal/
  platform/                  # Cross-cutting infrastructure (no business logic)
    config/                  # Env/config loading & validation
    database/                # DB connection pool, tx helpers, migrations runner
    httpx/                   # Gin middleware, error mapper, response helpers, binding
    logger/                  # Structured logger setup & context injection
    apperr/                  # Base error types, sentinel errors, error codes
  domain/
    <feature>/               # e.g., auth, ledger, room, notification
      handler.go             # Gin HTTP handlers, DTO binding, response calls
      service.go             # Business rules, transactions, orchestration
      repository.go          # Data access interface + SQL/query implementation
      model.go               # Domain entities & value types
      dto.go                 # Request/response structs & validation tags
      errors.go              # Domain-specific sentinel/typed errors