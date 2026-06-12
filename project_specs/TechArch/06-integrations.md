---

## 7. Integration Points

### 1. PostgreSQL 16 (Docker Compose `db` service)

The only external system dependency. Self-hosted inside the Docker Compose stack.

| Attribute | Value |
|-----------|-------|
| Service name | `db` |
| Image | `postgres:16` |
| Internal port | `5432` (not exposed to host; Docker internal network only) |
| `DATABASE_URL` host | `db` — MUST NOT be `localhost` |
| Named volume | `postgres_data` → `/var/lib/postgresql/data` |
| Healthcheck | `pg_isready -U wineapp` |
| Max pool connections | 10 (single-user workload) |

Connection string:
```
postgres://wineapp:wineapp@db:5432/wineapp
```

The `app` service declares `depends_on: db: condition: service_healthy` so migrations only run after PostgreSQL is accepting connections.

---

### 2. Database Migrations

Migrations are plain SQL files in `db/`, executed by a Node.js runner script at container start.

| Attribute | Value |
|-----------|-------|
| Migration files | `db/*.sql` — lexicographic execution order |
| Runner script | `scripts/migrate.js` |
| npm script | `npm run migrate` |
| Container entrypoint | `npm run migrate && npm start` |
| Idempotency | `CREATE TABLE IF NOT EXISTS`; `ON CONFLICT DO NOTHING` for seed data |

#### Migration Runner: `scripts/migrate.js`

```javascript
// scripts/migrate.js
const { Pool } = require('pg');
const fs = require('fs');
const path = require('path');

async function migrate() {
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });

  try {
    const migrationDir = path.join(process.cwd(), 'db');
    const files = fs.readdirSync(migrationDir)
      .filter(f => f.endsWith('.sql'))
      .sort(); // lexicographic order

    console.log(`Running ${files.length} migration file(s)...`);

    for (const file of files) {
      const filePath = path.join(migrationDir, file);
      const sql = fs.readFileSync(filePath, 'utf8');

      console.log(`  → ${file}`);
      const client = await pool.connect();
      try {
        await client.query('BEGIN');
        await client.query(sql);
        await client.query('COMMIT');
        console.log(`  ✓ ${file} applied`);
      } catch (err) {
        await client.query('ROLLBACK');
        console.error(`  ✗ ${file} failed:`, err.message);
        throw err; // exits with non-zero via catch below
      } finally {
        client.release();
      }
    }

    console.log('Migrations complete.');
  } finally {
    await pool.end();
  }
}

migrate().catch(err => {
  console.error('Migration failed:', err);
  process.exit(1);
});
```

---

### 3. Next.js 14 App Router

| Attribute | Value |
|-----------|-------|
| Config file | `next.config.mjs` ONLY — never `.ts` |
| Server Components | Data-read pages (Dashboard, Wine Detail, etc.) |
| Client Components | Interactive UI (WineForm, CellarList, QuantityControls, LocationsManager) |
| API routes | `app/api/.../route.ts` |
| Server Actions | Form submissions (`'use server'` directive) |
| Port | 3000 |

---

### 4. Docker Compose Stack

#### `docker-compose.yml`

```yaml
version: '3.9'

services:
  db:
    image: postgres:16
    restart: unless-stopped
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

  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: postgres://wineapp:wineapp@db:5432/wineapp
      NODE_ENV: production

volumes:
  postgres_data:
```

---

### 5. Dockerfile

```dockerfile
# Dockerfile
# Multi-stage build for minimal production image

# ── Stage 1: deps ────────────────────────────────────────────────
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --only=production --ignore-scripts

# ── Stage 2: builder ─────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

# ── Stage 3: runner ──────────────────────────────────────────────
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Create non-root user
RUN addgroup --system --gid 1001 nodejs \
 && adduser  --system --uid 1001 nextjs

# Copy built assets
COPY --from=builder /app/public         ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static     ./.next/static

# Copy migration files and runner script
COPY --from=builder /app/db             ./db
COPY --from=builder /app/scripts        ./scripts
COPY --from=builder /app/node_modules   ./node_modules
COPY --from=builder /app/package.json   ./package.json

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# Auto-migrate then start
CMD ["sh", "-c", "npm run migrate && node server.js"]
```

> **Note:** Requires `output: 'standalone'` in `next.config.mjs` for the standalone build output. If not using standalone mode, replace `node server.js` with `npx next start`.

---

### 6. Fonts (Google Fonts / Self-Hosted)

| Font | Weights | Usage | Loading |
|------|---------|-------|---------|
| Montserrat | 900 | Display headings, wine names | `next/font/google` or `public/fonts/` |
| Open Sans | 400, 600 | Body text, labels | `next/font/google` or `public/fonts/` |
| JetBrains Mono | 400 | Uppercase labels, badges | `next/font/google` or `public/fonts/` |

Self-hosting (no external CDN calls):
```
public/
  fonts/
    Montserrat-Black.woff2
    OpenSans-Regular.woff2
    OpenSans-SemiBold.woff2
    JetBrainsMono-Regular.woff2
```

---

### 7. No External Services

The MVP has zero third-party service integrations beyond the Docker Compose stack.

| Category | Status | Note |
|----------|--------|------|
| Authentication providers | ❌ None | Single-user; no login needed |
| Wine databases / APIs | ❌ None | No Vivino, Wine Searcher, etc. |
| Email / notifications | ❌ None | No notifications needed |
| Analytics | ❌ None | No tracking |
| Object storage | ❌ None | No image uploads |
| CDN | ❌ None | Served directly from Docker |
| Google Fonts CDN | Optional | Can self-host font files instead |

---

## 8. Directory Structure

```
wineapp/
├── app/                          # Next.js 14 App Router
│   ├── layout.tsx                # Root layout: fonts, nav, global styles
│   ├── page.tsx                  # / — Dashboard (Server Component)
│   ├── cellar/
│   │   └── page.tsx              # /cellar — Collection list
│   ├── wines/
│   │   ├── new/
│   │   │   └── page.tsx          # /wines/new — Add wine form
│   │   └── [id]/
│   │       ├── page.tsx          # /wines/[id] — Wine detail
│   │       ├── edit/
│   │       │   └── page.tsx      # /wines/[id]/edit — Edit wine form
│   │       └── tasting-notes/
│   │           └── new/
│   │               └── page.tsx  # /wines/[id]/tasting-notes/new
│   ├── locations/
│   │   └── page.tsx              # /locations — Storage locations
│   └── api/
│       ├── wines/
│       │   ├── route.ts          # GET /api/wines, POST /api/wines
│       │   └── [id]/
│       │       ├── route.ts      # GET/PUT/DELETE /api/wines/[id]
│       │       ├── bottle-events/
│       │       │   └── route.ts  # GET/POST /api/wines/[id]/bottle-events
│       │       ├── quantity/
│       │       │   └── route.ts  # PATCH /api/wines/[id]/quantity
│       │       └── tasting-notes/
│       │           └── route.ts  # GET/POST /api/wines/[id]/tasting-notes
│       ├── locations/
│       │   ├── route.ts          # GET /api/locations, POST /api/locations
│       │   └── [id]/
│       │       └── route.ts      # PUT/DELETE /api/locations/[id]
│       ├── settings/
│       │   ├── route.ts          # GET /api/settings
│       │   └── rating-system/
│       │       └── route.ts      # PUT /api/settings/rating-system
│       └── dashboard/
│           └── route.ts          # GET /api/dashboard
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   ├── Modal.tsx
│   │   ├── Input.tsx
│   │   ├── Select.tsx
│   │   ├── Textarea.tsx
│   │   ├── ErrorMessage.tsx
│   │   └── EmptyState.tsx
│   ├── wines/
│   │   ├── WineForm.tsx          # 'use client' — Add/Edit form
│   │   ├── WineCard.tsx          # Wine card for list/shelf views
│   │   └── ReadinessBadge.tsx
│   ├── cellar/
│   │   ├── CellarList.tsx        # 'use client' — filter/sort state
│   │   ├── FilterPanel.tsx
│   │   └── FilterChips.tsx
│   ├── bottle-events/
│   │   ├── QuantityControls.tsx  # 'use client'
│   │   └── DecrementModal.tsx
│   ├── tasting-notes/
│   │   └── TastingNoteForm.tsx   # 'use client'
│   ├── locations/
│   │   └── LocationsManager.tsx  # 'use client'
│   └── dashboard/
│       ├── StatCards.tsx
│       ├── DrinkNowShelf.tsx
│       └── BreakdownSection.tsx
├── lib/
│   ├── db/
│   │   ├── pool.ts               # Singleton pg.Pool
│   │   └── queries/
│   │       ├── wines.ts
│   │       ├── locations.ts
│   │       ├── events.ts
│   │       ├── notes.ts
│   │       ├── dashboard.ts
│   │       └── settings.ts
│   ├── validations/
│   │   ├── wine.ts
│   │   ├── location.ts
│   │   ├── event.ts
│   │   └── note.ts
│   └── utils/
│       └── readiness.ts          # getReadinessBadge() pure function
├── db/
│   └── 001_initial_schema.sql    # Full DDL + seed data
├── scripts/
│   └── migrate.js                # Migration runner (Node.js)
├── public/
│   └── fonts/                    # Self-hosted font files (optional)
├── styles/
│   └── globals.css               # CSS variables, USWDS overrides, brand tokens
├── Dockerfile
├── docker-compose.yml
├── next.config.mjs               # NEVER next.config.ts
├── tsconfig.json
├── package.json
└── .env.example
```

---
