---

## 5. Security Architecture

### Authentication & Authorization

**No authentication.** SimpleWineApp is a single-user personal application. There is no login screen, no session management, no authentication middleware, and no authorization checks. All routes and API endpoints are openly accessible.

This is an explicit product decision documented in PRD §4 and FRD Critical Technical Constraints. It is acceptable because:
- The app is deployed locally via Docker Compose, not exposed to the internet
- It serves a single known user (the person who runs `docker compose up`)
- Adding auth would introduce friction that conflicts with the product's core value proposition

### Frame Embedding (iframe Compatibility)

The app MUST render correctly inside Pivota's preview iframe. The following headers MUST NOT be emitted:

| Header | Prohibited Value | Risk if Emitted |
|--------|-----------------|-----------------|
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Browser refuses to load page in iframe |
| `Content-Security-Policy` | `frame-ancestors 'none'` or `frame-ancestors 'self'` | Same browser refusal |

**Implementation in `next.config.mjs`:**

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          // SAFE headers — do not block iframe embedding
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
          // X-Frame-Options: DELIBERATELY OMITTED — app must render in iframe
          // Content-Security-Policy: DELIBERATELY OMITTED — no frame-ancestors directive
        ],
      },
    ];
  },
};

export default nextConfig;
```

Next.js 14 by default does NOT emit `X-Frame-Options`. The explicit omission above documents this intent and prevents a future developer from accidentally adding it.

### SQL Injection Prevention

All database interactions MUST use parameterized queries via the `pg` driver's placeholder syntax (`$1`, `$2`, …). String interpolation into SQL is forbidden.

```typescript
// CORRECT — parameterized
const result = await pool.query(
  'SELECT * FROM wines WHERE id = $1',
  [wineId]
);

// FORBIDDEN — string interpolation (SQL injection risk)
const result = await pool.query(
  `SELECT * FROM wines WHERE id = '${wineId}'`  // ← NEVER DO THIS
);
```

### Input Validation

All write operations (POST, PUT, PATCH) validate inputs at two layers:

1. **Client-side** (Client Components): Immediate inline feedback on blur/submit. Prevents trivially invalid submissions but MUST NOT be trusted as the only guard.

2. **Server-side** (API routes / Server Actions): Authoritative validation before any DB write. Returns 422 with field-level error messages on failure.

Validation rules enforced server-side:
- `name`, `producer`: trim whitespace; reject empty after trim; max length
- `vintage_year`: integer; 1900 ≤ value ≤ `new Date().getFullYear() + 1`
- `wine_type`: must be one of the six enum values
- `bottle_size_ml`: must be one of [375, 750, 1000, 1500, 3000, 6000]
- `quantity`: non-negative integer; NEVER go below 0
- `storage_location_id`: valid UUID; existence verified via DB lookup
- `drink_window_start`/`drink_window_end`: integers in [1900, 2200]; start ≤ end
- `event_type`: must be `consumed`, `gifted`, or `opened`
- `date_tasted`/`occurred_at`: valid ISO 8601; not in the future
- `rating`: integer within configured scale range
- `would_buy_again`: must be `yes`, `no`, or `maybe`

### Database Constraints as Safety Net

PostgreSQL CHECK constraints enforce critical business rules at the database level, independent of application-layer validation:

```sql
CHECK (quantity >= 0)
CHECK (vintage_year >= 1900 AND vintage_year <= 2200)
CHECK (wine_type IN ('Red','White','Rosé','Sparkling','Dessert','Fortified'))
CHECK (bottle_size_ml IN (375, 750, 1000, 1500, 3000, 6000))
CHECK (purchase_price IS NULL OR purchase_price >= 0)
CHECK (drink_window_start <= drink_window_end)   -- when both non-null
CHECK (event_type IN ('consumed', 'gifted', 'opened'))
CHECK (would_buy_again IN ('yes', 'no', 'maybe'))
```

If application validation is bypassed, the DB layer prevents data corruption.

### Transaction Integrity

Two operations require atomic multi-step execution:

| Operation | Transaction Steps |
|-----------|------------------|
| Decrement quantity + bottle event | SELECT quantity (lock) → UPDATE quantity → INSERT event |
| Delete location | UPDATE wines SET storage_location_id = NULL → DELETE location |

Both MUST be wrapped in `BEGIN … COMMIT` (with `ROLLBACK` on any error). The `withTransaction()` helper in `lib/db/pool.ts` provides this pattern.

### Data Protection

- **No PII collected.** The app stores wine data only. No user profile, no email, no passwords.
- **Local deployment.** Data never leaves the Docker Compose stack. No cloud sync, no analytics, no external API calls.
- **Named volume persistence.** `postgres_data` volume persists data across container restarts. Data is lost only if the volume is explicitly deleted (`docker volume rm`).

### Environment Variable Handling

- `DATABASE_URL` is the only sensitive value. It contains the PostgreSQL credentials.
- Provide `.env.example` with placeholder values. Do NOT commit a `.env` file with real credentials to the repository.
- The DATABASE_URL host MUST be `db` (Docker Compose service name), never `localhost`.

```
# .env.example
DATABASE_URL=postgres://wineapp:wineapp@db:5432/wineapp
NODE_ENV=production
```

---
