---
name: idempotency-concurrency-checker
description: >
  Audit functions, HTTP endpoints, webhooks, or queue consumers for idempotency
  gaps and concurrency hazards (race conditions, TOCTOU, double-spend, lost
  updates). Outputs a structured risk report and proposes fixes, waiting for
  explicit user approval before modifying code or schema.
trigger:
  - "is this endpoint idempotent"
  - "does this function need idempotency key"
  - "check concurrency issue"
  - "race condition review"
  - "review this handler for duplicate submissions"
inputs:
  - code: source snippet (function, handler, or service method)
  - context: (optional) HTTP method/path, DB schema, queue/webhook type, SLO
  - mode: (optional) "report-only" | "propose-then-fix" # default: propose-then-fix
output: structured_report
permissions:
  read_code: true
  write_code: ask
  run_migrations: ask
  modify_schema: ask
---

# Idempotency & Concurrency Checker

## Rules
- **Approval Gate:** Never apply edits, diffs, or migrations automatically. Always output the report first and wait for explicit user approval (e.g., `"Apply F-01"`).
- **No False Positives:** Do not demand `Idempotency-Key` headers on naturally idempotent actions (`GET`, `DELETE` by ID, pure `PUT` replacements) unless hidden non-idempotent side effects exist.

## What to Check
1. **Duplicate Requests & Re-deliveries:** Non-idempotent writes (`POST`, payments, ledger inserts) or at-least-once webhooks/queues missing a unique constraint or `Idempotency-Key` (scoped per actor, bound to payload hash, handling in-flight collisions).
2. **TOCTOU (Check-Then-Act):** `SELECT` / `Exists` followed by `INSERT` / `UPDATE` in app memory without `SELECT ... FOR UPDATE`, `ON CONFLICT`, or unique DB index.
3. **Lost Updates:** Read-modify-write in app code (e.g., `balance -= amount`) instead of atomic SQL (`SET balance = balance - $1 WHERE balance >= $1`) or optimistic locking (`version`).
4. **Transaction & Cache Boundaries:** External HTTP/event calls inside an open DB transaction, or cache invalidation before transaction commit.

## Output Format (`structured_report`)

### Summary
- **Target:** `<function or METHOD /path>`
- **Idempotent:** `Yes` | `Partial` | `No` | **Concurrency Risk:** `Critical` | `High` | `Medium` | `Low`
- **Verdict:** `<1-sentence summary>`

### Findings
*(If safe, state why under retries and concurrent load.)*
- **[F-01] `<Title>`** (`Critical | High | Medium | Low` — `Idempotency | TOCTOU | Lost Update | Boundary`)
  - **Evidence:** `<line/symbol>`
  - **Race/Retry Scenario:** `<how concurrent calls or retries corrupt state>`
  - **Fix:** `<concrete DB constraint, lock, atomic query, or key pattern>`

### Proposed Patch *(omit if `mode: report-only`)*
```diff
// Proposed changes awaiting approval