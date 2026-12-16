# REST API Pagination Guard

Whenever you design, implement, or review a REST API list/collection endpoint:

1. **Never return unbounded database results:**
   - Do not fetch or return all records from a table (`SELECT *` without `LIMIT`, `findAll()` without a `Pageable`/limit, etc.).
   - Every collection endpoint must enforce pagination.

2. **Default to offset/page-based pagination:**
   - Use page-based pagination (`page`, `limit`/`size`) by default for standard list endpoints, admin tables, and UIs that need page numbers or total counts.
   - Use **cursor-based pagination** (`cursor`, `limit`) when dealing with large datasets, high-write tables, real-time feeds, or infinite scroll where offset drift and `OFFSET` performance degradation are concerns.

3. **Enforce safe defaults and bounds:**
   - Always apply a sensible default page size (e.g., `limit = 20`) and a strict maximum cap (e.g., `max = 100`) so clients cannot request `limit=1000000`.
   - Validate `page >= 1` (or `>= 0` depending on convention) and `limit >= 1`.

4. **Return consistent pagination metadata:**
   - **Page-based:** include `data`/`items` along with `page`, `limit`, `total`, and `totalPages` (or `hasNext`/`hasPrev`).
   - **Cursor-based:** include `data`/`items` along with `nextCursor` and `hasMore`.

5. **Flag unbounded endpoints:**
   - If an existing or proposed endpoint queries all rows without pagination or a hard limit, warn about memory/latency/DoS risks and recommend adding page-based (default) or cursor-based pagination.
