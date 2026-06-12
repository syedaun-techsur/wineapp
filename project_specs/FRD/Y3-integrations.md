---

## Y3: Integration Points

This section documents all external system dependencies, infrastructure integration contracts, and the boundaries between the application and its runtime environment.

---

### 1. PostgreSQL 16 (via Docker Compose)

| Attribute | Value |
|-----------|-------|
| Service name | `db` |
| Image | `postgres:16` |
| Port | 5432 (internal Docker network only) |
| DATABASE_URL host | `db` (MUST NOT be `localhost`) |
| Named volume | `postgres_data` (persists across container restarts) |
| Healthcheck | `pg_isready -U $POSTGRES_USER` |

**Connection string format:**
```
DATABASE_URL=postgres://<user>:<password>@db:5432/<dbname>
```

**Application dependency:**  
The `app` service MUST declare `depends_on: db: condition: service_healthy` in `docker-compose.yml` so the app container does not start before PostgreSQL is accepting connections.

**Connection pool:**  
The application SHOULD use a connection pool (e.g., `pg` Node.js client with pool, or `postgres.js`) with a max pool size of 10 for the containerized single-user workload.

---

### 2. Database Migrations

| Attribute | Value |
|-----------|-------|
| Migration file location | `db/` directory (e.g., `db/001_initial_schema.sql`) |
| Execution command | `npm run migrate` |
| When executed | Container entrypoint: `npm run migrate && npm start` |
| Idempotency | Migrations MUST use `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING` for seed data |
| Ordering | Files executed in lexicographic (alphabetical) order by filename |

**Migration script contract (`package.json`):**
```json
{
  "scripts": {
    "migrate": "node scripts/migrate.js"
  }
}
```

The migrate script MUST:
1. Connect to `DATABASE_URL`.
2. Read all `.sql` files from `db/` in lexicographic order.
3. Execute each file in a transaction.
4. Exit with code 0 on success, non-zero on failure (so the container start fails visibly).

---

### 3. Next.js 14 App Router

| Attribute | Value |
|-----------|-------|
| Config file | `next.config.mjs` ONLY — NEVER `next.config.ts` |
| Rendering | Server Components for data-read pages; Client Components for interactive UI |
| API routes | `app/api/.../route.ts` handlers |
| Server Actions | Used for form submissions (`'use server'` directive) |
| Port | 3000 (exposed from Docker container) |

**Frame-blocking headers MUST NOT be emitted:**  
`next.config.mjs` MUST NOT include `X-Frame-Options: DENY` or any `Content-Security-Policy` directive containing `frame-ancestors`.  
If a `headers()` function is defined in `next.config.mjs`, explicitly omit these headers.

**Example safe headers config in `next.config.mjs`:**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          // DO NOT add X-Frame-Options
          // DO NOT add Content-Security-Policy with frame-ancestors
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        ],
      },
    ];
  },
};

export default nextConfig;
```

---

### 4. Docker Compose Stack

**Service: `db`**
```yaml
db:
  image: postgres:16
  environment:
    POSTGRES_USER: wineapp
    POSTGRES_PASSWORD: wineapp
    POSTGRES_DB: wineapp
  volumes:
    - postgres_data:/var/lib/postgresql/data
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U wineapp"]
    interval: 5s
    timeout: 5s
    retries: 10
```

**Service: `app`**
```yaml
app:
  build: .
  ports:
    - "3000:3000"
  depends_on:
    db:
      condition: service_healthy
  environment:
    DATABASE_URL: postgres://wineapp:wineapp@db:5432/wineapp
    NODE_ENV: production
```

**Named volume:**
```yaml
volumes:
  postgres_data:
```

---

### 5. Environment Variables

| Variable | Required | Default (dev) | Description |
|----------|----------|---------------|-------------|
| `DATABASE_URL` | Yes | `postgres://wineapp:wineapp@db:5432/wineapp` | PostgreSQL connection string; host MUST be `db` in Docker |
| `NODE_ENV` | No | `development` | Next.js environment mode |

No other environment variables are required for the MVP. No API keys, no auth secrets, no third-party service credentials.

---

### 6. Fonts

The application uses Google Fonts (or self-hosted equivalents) loaded via Next.js `next/font`:

| Font | Weight(s) | Usage |
|------|-----------|-------|
| Montserrat | 900 | Display headings, wine names |
| Open Sans | 400, 600 | Body text, form labels |
| JetBrains Mono | 400 | Uppercase labels, badges, metadata |

If self-hosted, font files SHOULD be placed in `public/fonts/` and referenced via CSS `@font-face`. No external CDN calls required.

---

### 7. No External Services

The MVP has no external service integrations beyond:
- PostgreSQL (self-hosted in Docker)
- Google Fonts (optional; can be self-hosted)

There are no integrations with:
- Authentication providers (Auth0, Cognito, etc.)
- Wine databases or APIs (Wine Searcher, Vivino, etc.)
- Email services
- Analytics platforms
- Object storage (S3, etc.)

All data is local to the Docker Compose stack.

---
