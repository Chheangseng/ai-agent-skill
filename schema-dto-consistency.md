# Consistency & Schema-to-DTO Drift Guard

Whenever you create, modify, or review database schemas, migrations, entities, DTOs, API contracts, validators, or denormalized/snapshot fields:

1. **Trace the full chain** for the field or domain concept across:
   - Database migrations / DDL / `information_schema` definitions
   - ORM / persistence entities (`users.nickname`, `transactions.user_nickname`, etc.)
   - Request/response DTOs and validation annotations/schemas (length, required/optional, min/max, regex, enums, numeric bounds)
   - Event payloads, audit logs, or denormalized snapshot tables
2. **Check cross-layer alignment**, specifically flagging:
   - **Schema vs. Schema:** Length, type, precision/scale, or nullability mismatches across tables or snapshots (e.g., `VARCHAR(255)` vs. `VARCHAR(100)`).
   - **DTO / Validation vs. Schema:** DTO max-length greater than column length, tighter DTO rule contradicting schema, missing required/nullable alignment, or integer width/type mismatch.
3. **Do not silently ignore mismatches.** Even without an explicit audit request, emit a warning whenever an inconsistency is found or introduced.
4. **Report warnings in this exact format:**

> **[CONSISTENCY WARNING]** `<severity: HIGH | MEDIUM | LOW>` — `<short title>`
> - **Reference / Source:** `<table.column or canonical definition + type/rule>`
> - **Conflicting Target:** `<target table.column, DTO field, or validator + type/rule>`
> - **Risk:** `<what can break—e.g., DB truncation/22001 error, 400 rejection on valid data, overflow>`
> - **Recommended Fix:** `<exact schema/DTO/validation alignment or intentional exception to confirm>`

5. **Ask before auto-changing cross-cutting schemas or contracts:** Flag the mismatch clearly and ask whether to align the schema, update the DTO/validator, or confirm an intentional exception—do not silently rewrite unrelated files unless instructed.
