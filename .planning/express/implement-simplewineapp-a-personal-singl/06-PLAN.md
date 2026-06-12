---
phase: implement-simplewineapp-a-personal-singl
plan: 06
type: execute
wave: 4
depends_on: [1, 2, 3]
files_modified:
  - docker-compose.yml
  - Dockerfile
  - next.config.mjs
  - scripts/migrate.js
  - .env.example
autonomous: true

features:
  implements: ["F0", "F1", "F2", "F3", "F4", "F5", "F6"]
  depends_on: ["F0", "F1", "F2", "F3", "F4", "F5", "F6"]
  enables: []

must_haves:
  truths:
    - "docker compose up starts both db and app services with zero manual steps (NFR-5)"
    - "App service waits for db healthcheck (pg_isready) before starting (NFR-7)"
    - "npm run migrate runs automatically inside the container before Next.js starts"
    - "DATABASE_URL inside the container uses 'db' as the host — not localhost (NFR-7)"
    - "next.config.mjs emits no X-Frame-Options: DENY and no CSP frame-ancestors headers (NFR-4, NFR-6)"
    - "All 7 routes respond with HTTP 200: / /cellar /wines/new /wines/[any-id] /wines/[id]/edit /wines/[id]/tasting-notes/new /locations"
    - "No dead nav links — every primary nav link resolves to an implemented route"
    - "Container build completes without errors; app binds on 0.0.0.0:3000"
  artifacts:
    - path: "docker-compose.yml"
      provides: "Two-service stack: db (postgres:16, healthcheck, named volume wineapp_data) + app (port 3000, depends_on db healthy)"
      contains: "service_healthy"
    - path: "Dockerfile"
      provides: "Multi-stage Next.js 14 build; non-root user; entrypoint runs npm run migrate then npm start"
      contains: "npm run migrate"
    - path: "next.config.mjs"
      provides: "Next.js 14 config (.mjs extension); no X-Frame-Options DENY header; output standalone; experimental.serverActions enabled"
      contains: "experimental"
    - path: "scripts/migrate.js"
      provides: "Migration runner (from plan 01) — must already exist; this plan verifies it is present"
      contains: "readdirSync"
  key_links:
    - from: "docker-compose.yml app service"
      to: "Dockerfile"
      via: "build: . instruction"
      pattern: "build: \\."
    - from: "Dockerfile entrypoint"
      to: "scripts/migrate.js"
      via: "npm run migrate in CMD or entrypoint script"
      pattern: "npm run migrate"
    - from: "docker-compose.yml db service"
      to: "app service DATABASE_URL"
      via: "environment: DATABASE_URL=postgresql://wineapp:wineapp@db:5432/wineapp"
      pattern: "@db:"
    - from: "next.config.mjs"
      to: "HTTP response headers"
      via: "headers() function — must omit X-Frame-Options and frame-ancestors"
      pattern: "headers"

integration_contracts:
  requires:
    - from_plan: "01"
      artifact: "scripts/migrate.js"
      exports: ["migrate runner (node scripts/migrate.js)"]
      verify: "test -f scripts/migrate.js && grep -n 'readdirSync' scripts/migrate.js && echo CONTRACT_OK"
    - from_plan: "01"
      artifact: "package.json (migrate script)"
      exports: ["npm run migrate"]
      verify: "node -e \"const p=require('./package.json'); if(!p.scripts||!p.scripts.migrate) process.exit(1)\" && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/dashboard/route.ts"
      exports: ["GET"]
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/dashboard/route.ts && echo CONTRACT_OK"
    - from_plan: "03"
      artifact: "app/layout.tsx"
      exports: ["RootLayout (default export)"]
      verify: "grep -n 'export default' app/layout.tsx && echo CONTRACT_OK"
    - from_plan: "03"
      artifact: "app/page.tsx"
      exports: ["default (DashboardPage Server Component)"]
      verify: "grep -n 'export default' app/page.tsx && echo CONTRACT_OK"
    - from_plan: "04"
      artifact: "app/cellar/page.tsx"
      exports: ["default CellarPage (Server Component)"]
      verify: "grep -n 'CellarList' app/cellar/page.tsx && echo CONTRACT_OK"
    - from_plan: "05"
      artifact: "app/wines/[id]/page.tsx"
      exports: ["default page component (Server Component)"]
      verify: "grep -n 'WineDetailClient\\|notFound' 'app/wines/[id]/page.tsx' && echo CONTRACT_OK"
  provides:
    - artifact: "docker-compose.yml"
      exports: ["db service", "app service"]
      shape: |
        services:
          db: image postgres:16, healthcheck pg_isready, named volume wineapp_data
          app: build ., port 3000:3000, depends_on db condition service_healthy, DATABASE_URL=postgresql://wineapp:wineapp@db:5432/wineapp
      verify: "grep -n 'service_healthy' docker-compose.yml && grep -n 'wineapp_data' docker-compose.yml && grep -n '@db:' docker-compose.yml && echo CONTRACT_OK"
    - artifact: "Dockerfile"
      exports: ["production container image"]
      shape: "Multi-stage build: deps -> builder -> runner; non-root user nextjs:nodejs; CMD: sh -c 'npm run migrate && node server.js'"
      verify: "grep -n 'npm run migrate' Dockerfile && grep -n 'node server.js\\|next start' Dockerfile && echo CONTRACT_OK"
    - artifact: "next.config.mjs"
      exports: ["Next.js configuration"]
      shape: "ESM .mjs config; output: standalone; no X-Frame-Options DENY header; no frame-ancestors CSP"
      verify: "test -f next.config.mjs && ! test -f next.config.ts && grep -n 'standalone\\|experimental' next.config.mjs && echo CONTRACT_OK"
---

<objective>
Wire the complete Docker Compose stack, Dockerfile with auto-migration entrypoint, and Next.js config — then smoke-test all 7 routes to confirm HTTP 200.

Purpose: All prior waves deliver working application code. This wave makes the app actually runnable end-to-end via `docker compose up` with zero manual steps. It also enforces the three critical non-functional requirements that caused build failures in prior projects: (1) next.config.mjs (never .ts), (2) no X-Frame-Options DENY, (3) DATABASE_URL host=db.

Output:
- `docker-compose.yml` — db (postgres:16, healthcheck, named volume) + app (port 3000, depends_on db healthy, DATABASE_URL host=db)
- `Dockerfile` — multi-stage Next.js 14 build; non-root user; CMD runs `npm run migrate && node server.js`
- `next.config.mjs` — .mjs extension (not .ts), output: standalone, no frame-blocking headers
- Smoke test verification that all 7 routes return HTTP 200
</objective>

<feature_dependencies>
Implements: F0 (Wine CRUD routes smoke-tested at HTTP 200), F1 (bottle events API available via running container), F2 (locations page smoke-tested), F3 (cellar list smoke-tested), F4 (tasting notes form smoke-tested), F5 (readiness badges rendered in running container), F6 (dashboard smoke-tested at /)
Depends on: F0/F1/F2/F3/F4/F5/F6 — all prior waves must be complete (schema, API routes, frontend pages)
Enables: None — this is the final wave; app is shippable after this plan
</feature_dependencies>

<execution_context>
@.planning/express/implement-simplewineapp-a-personal-singl/WAVE-SCHEDULE.md
@.planning/express/implement-simplewineapp-a-personal-singl/01-PLAN.md
@.planning/express/implement-simplewineapp-a-personal-singl/02-PLAN.md
@.planning/express/implement-simplewineapp-a-personal-singl/03-PLAN.md
</execution_context>

<context>
@.planning/PROJECT.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: docker-compose.yml, Dockerfile, and next.config.mjs</name>
  <files>
    docker-compose.yml
    Dockerfile
    next.config.mjs
    .env.example
  </files>
  <action>
Create the three container/config files that wire the full stack. Read any existing files at these paths before writing to avoid accidental overwrites of previously-written content.

---

### CRITICAL CONSTRAINTS (apply to all three files)

1. **`next.config.mjs` extension MUST be `.mjs`** — never `.ts`. Next.js 14 hard-errors on `.ts` config. If `next.config.ts` exists, delete it.
2. **No X-Frame-Options: DENY** anywhere. The app must render inside Pivota's preview iframe. Omit the header entirely — do not set it to SAMEORIGIN or any other value.
3. **No CSP `frame-ancestors`** directive anywhere.
4. **DATABASE_URL host MUST be `db`** (the Docker Compose service name). Never `localhost`.
5. **`npm run migrate` runs automatically** inside the container before Next.js starts. No manual SQL steps after `docker compose up`.

---

### A. `docker-compose.yml`

```yaml
version: "3.9"

services:
  db:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_USER: wineapp
      POSTGRES_PASSWORD: wineapp
      POSTGRES_DB: wineapp
    volumes:
      - wineapp_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wineapp -d wineapp"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 10s

  app:
    build: .
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://wineapp:wineapp@db:5432/wineapp
      NODE_ENV: production
      NEXT_PUBLIC_BASE_URL: http://localhost:3000
    depends_on:
      db:
        condition: service_healthy

volumes:
  wineapp_data:
```

Key points:
- `pg_isready -U wineapp -d wineapp` is the exact healthcheck command — no alternatives
- The `app` service has `depends_on: db: condition: service_healthy` so the app only starts after Postgres is accepting connections
- `DATABASE_URL` host is `db` (the service name), NOT `localhost`
- Named volume `wineapp_data` provides data persistence across restarts
- `NEXT_PUBLIC_BASE_URL=http://localhost:3000` is needed so Server Components can call internal API routes (used in `app/page.tsx` and `app/cellar/page.tsx`)

---

### B. `Dockerfile`

Multi-stage build following Next.js 14 standalone output pattern. Entrypoint runs `npm run migrate` before starting the server.

```dockerfile
# ============================================================
# Stage 1: Install dependencies
# ============================================================
FROM node:20-alpine AS deps
WORKDIR /app

# Install dependencies needed for native modules
RUN apk add --no-cache libc6-compat

COPY package.json package-lock.json* ./
RUN npm ci --only=production --ignore-scripts

# Install all deps (including devDeps for build)
RUN npm ci --ignore-scripts

# ============================================================
# Stage 2: Build Next.js application
# ============================================================
FROM node:20-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Set Next.js to output standalone bundle
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production

RUN npm run build

# ============================================================
# Stage 3: Production runner (minimal image)
# ============================================================
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
# Bind on all interfaces so Docker port mapping works
ENV HOSTNAME=0.0.0.0
ENV PORT=3000

# Create non-root user for security
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# Copy standalone build output
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

# Copy migration files (needed at container runtime)
COPY --from=builder /app/db ./db
COPY --from=builder /app/scripts ./scripts
COPY --from=builder /app/package.json ./package.json

# pg module is needed by scripts/migrate.js at runtime — copy node_modules
COPY --from=deps /app/node_modules ./node_modules

# Set file ownership
RUN chown -R nextjs:nodejs /app

USER nextjs

EXPOSE 3000

# Entrypoint: run migrations then start Next.js standalone server
# npm run migrate calls node scripts/migrate.js which uses DATABASE_URL env var
CMD ["sh", "-c", "npm run migrate && node server.js"]
```

Notes:
- `output: 'standalone'` in `next.config.mjs` (see below) is what produces `/app/.next/standalone/server.js`
- `HOSTNAME=0.0.0.0` ensures Next.js standalone binds on all interfaces, not just 127.0.0.1
- `npm run migrate` runs first — if migration fails (DB not ready), the container exits and Docker restarts it. With `depends_on: service_healthy` this should not happen in practice
- The `scripts/` and `db/` directories are copied verbatim so `scripts/migrate.js` can read `db/001_initial_schema.sql`
- `node_modules` is copied so `require('pg')` works in the migrate script at runtime
- Non-root user `nextjs` satisfies security best practices

---

### C. `next.config.mjs`

**CRITICAL: file extension MUST be `.mjs` — NEVER `.ts`**

If `next.config.ts` or `next.config.js` exist, check their contents and remove them after creating `next.config.mjs`.

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Required for Dockerfile CMD: node server.js
  output: 'standalone',

  // Experimental features for Next.js 14 App Router
  experimental: {
    serverActions: {
      allowedOrigins: ['localhost:3000'],
    },
  },

  // HTTP response headers
  // CRITICAL: Do NOT set X-Frame-Options: DENY or SAMEORIGIN — app must render inside iframe
  // CRITICAL: Do NOT set Content-Security-Policy with frame-ancestors 'none' or 'self'
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          // Security headers that do NOT block iframes
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          // NOTE: X-Frame-Options intentionally omitted — app renders in Pivota preview iframe
          // NOTE: Content-Security-Policy frame-ancestors intentionally omitted
        ],
      },
    ];
  },
};

export default nextConfig;
```

After writing `next.config.mjs`, verify no `next.config.ts` file exists:
```bash
test ! -f next.config.ts && echo "No next.config.ts OK" || (echo "ERROR: next.config.ts exists — delete it" && rm -f next.config.ts)
```

---

### D. Update `.env.example`

Ensure `.env.example` exists with the correct DATABASE_URL for local development (using `db` host to match docker-compose, or `localhost` for running outside Docker):

```
# Docker Compose DATABASE_URL (host=db for container networking)
DATABASE_URL=postgresql://wineapp:wineapp@db:5432/wineapp

# For running locally outside Docker (change host to localhost):
# DATABASE_URL=postgresql://wineapp:wineapp@localhost:5432/wineapp

NODE_ENV=production
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

If `.env.example` already exists (created in plan 01), read it first and update to add `NEXT_PUBLIC_BASE_URL` if missing — do NOT overwrite the DATABASE_URL host value.
  </action>
  <verify>
```bash
# 1. next.config.mjs exists and is .mjs (not .ts)
test -f next.config.mjs && echo "next.config.mjs exists OK"
test ! -f next.config.ts && echo "No next.config.ts OK"
test ! -f next.config.js && echo "No conflicting next.config.js OK" || echo "WARNING: next.config.js also exists — verify no conflict"

# 2. next.config.mjs has standalone output (required for Dockerfile CMD: node server.js)
grep -n 'standalone' next.config.mjs && echo "standalone output OK"

# 3. next.config.mjs has NO X-Frame-Options DENY or frame-ancestors
grep -n 'X-Frame-Options' next.config.mjs && echo "WARNING: X-Frame-Options found in next.config.mjs" || echo "No X-Frame-Options in next.config.mjs OK"
grep -n 'frame-ancestors' next.config.mjs && echo "WARNING: frame-ancestors found in next.config.mjs" || echo "No frame-ancestors in next.config.mjs OK"
grep -n 'DENY' next.config.mjs && echo "WARNING: DENY value found in next.config.mjs" || echo "No DENY in next.config.mjs OK"

# 4. docker-compose.yml has correct structure
test -f docker-compose.yml && echo "docker-compose.yml exists OK"
grep -n 'service_healthy' docker-compose.yml && echo "service_healthy healthcheck OK"
grep -n 'wineapp_data' docker-compose.yml && echo "named volume OK"
grep -n '@db:' docker-compose.yml && echo "DATABASE_URL host=db OK"
grep -n 'localhost' docker-compose.yml | grep 'DATABASE_URL' && echo "WARNING: DATABASE_URL localhost in docker-compose" || echo "No localhost DATABASE_URL in compose OK"
grep -n 'pg_isready' docker-compose.yml && echo "pg_isready healthcheck OK"
grep -n '3000:3000' docker-compose.yml && echo "port mapping OK"
grep -n 'postgres:16' docker-compose.yml && echo "postgres:16 image OK"

# 5. Dockerfile has auto-migration entrypoint
test -f Dockerfile && echo "Dockerfile exists OK"
grep -n 'npm run migrate' Dockerfile && echo "migrate in Dockerfile CMD OK"
grep -n 'node server.js\|next start' Dockerfile && echo "next.js start in Dockerfile OK"
grep -n 'nextjs\|non-root\|adduser' Dockerfile && echo "non-root user OK"
grep -n 'standalone' Dockerfile && echo "standalone output referenced OK"
grep -n 'HOSTNAME=0.0.0.0' Dockerfile && echo "bind 0.0.0.0 OK"

# 6. scripts/migrate.js still present (from plan 01)
test -f scripts/migrate.js && echo "migrate.js present OK"

# 7. .env.example has host=db
grep -n '@db:\|host=db' .env.example && echo ".env.example host=db OK"
```
  </verify>
  <done>
`next.config.mjs` exists with `.mjs` extension (no `.ts` file), includes `output: 'standalone'`, and emits zero X-Frame-Options or frame-ancestors headers. `docker-compose.yml` defines `db` (postgres:16, `pg_isready` healthcheck, named volume `wineapp_data`) and `app` (port 3000:3000, `DATABASE_URL` with host `db`, `depends_on: db: condition: service_healthy`). `Dockerfile` is multi-stage with non-root user `nextjs`; CMD is `sh -c 'npm run migrate && node server.js'`. `.env.example` shows `DATABASE_URL` with host `db`.
  </done>
</task>

<task type="auto">
  <name>Task 2: Smoke test all 7 routes and nav link audit</name>
  <files>
    docker-compose.yml
    Dockerfile
    next.config.mjs
  </files>
  <action>
Build and start the Docker Compose stack, then verify all 7 routes return HTTP 200, and audit nav links to confirm no dead links exist.

This task MUST run all commands — it is not a human verification checkpoint. Claude will execute the build, wait for the stack to be healthy, check routes, and report results.

---

### Step 1: Pre-build validation (before docker compose up)

Verify the three critical config files are in place:

```bash
# Confirm no next.config.ts exists (would break Next.js 14 build)
test ! -f next.config.ts && echo "✓ No next.config.ts" || (echo "✗ CRITICAL: next.config.ts exists — removing it" && rm -f next.config.ts)

# Confirm next.config.mjs has standalone output
grep -q 'standalone' next.config.mjs && echo "✓ standalone in next.config.mjs" || echo "✗ MISSING: standalone output in next.config.mjs"

# Confirm docker-compose.yml has service_healthy
grep -q 'service_healthy' docker-compose.yml && echo "✓ healthcheck dependency in compose" || echo "✗ MISSING: service_healthy in docker-compose.yml"

# Confirm Dockerfile has npm run migrate in CMD
grep -q 'npm run migrate' Dockerfile && echo "✓ migrate in Dockerfile CMD" || echo "✗ MISSING: npm run migrate in Dockerfile"

# Confirm DATABASE_URL in docker-compose.yml uses @db: not @localhost
grep '@db:' docker-compose.yml && echo "✓ DATABASE_URL host=db" || echo "✗ CRITICAL: DATABASE_URL missing @db: host"
grep 'DATABASE_URL.*localhost' docker-compose.yml && echo "✗ CRITICAL: DATABASE_URL uses localhost" || echo "✓ No localhost in DATABASE_URL"
```

---

### Step 2: Docker build verification

```bash
docker build -t wineapp-build-check . 2>&1 | tail -10 && echo "BUILD OK"
```

If the build fails, check:
1. Is `next.config.ts` still present? Delete it.
2. Is `output: 'standalone'` in `next.config.mjs`? The standalone build is required for `node server.js` in the CMD.
3. Are there TypeScript compilation errors? Fix them in the affected source files.

---

### Step 3: Validate docker-compose config

```bash
docker compose config --quiet && echo "COMPOSE CONFIG VALID"
```

---

### Step 4: Start the stack and wait for healthy state

```bash
docker compose up -d
# Wait up to 90 seconds for app to be ready
timeout 90 bash -c 'until curl -sf http://localhost:3000 > /dev/null; do sleep 3; done' && echo "APP READY"
docker compose ps
```

---

### Step 5: Smoke test all 7 required routes

Each must return HTTP 200. A 404, 500, or redirect (301/302 to an error page) is a failure.

```bash
# Create a test wine and location first (needed for parameterized routes)
LOC_ID=$(curl -sf -X POST http://localhost:3000/api/locations \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Rack A"}' | grep -o '"id":"[^"]*"' | head -1 | cut -d'"' -f4)
echo "Location ID: $LOC_ID"

WINE_ID=$(curl -sf -X POST http://localhost:3000/api/wines \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Test Bordeaux\",\"producer\":\"Chateau Test\",\"vintage_year\":2018,\"wine_type\":\"Red\",\"bottle_size_ml\":750,\"quantity\":3,\"storage_location_id\":\"$LOC_ID\",\"drink_window_start\":2024,\"drink_window_end\":2030}" | grep -o '"id":"[^"]*"' | head -1 | cut -d'"' -f4)
echo "Wine ID: $WINE_ID"

# Smoke test all 7 routes
PASS=0
FAIL=0

check_route() {
  local url="$1"
  local status
  status=$(curl -sf -o /dev/null -w "%{http_code}" "$url" 2>/dev/null)
  if [ "$status" = "200" ]; then
    echo "✓ $url → $status"
    PASS=$((PASS+1))
  else
    echo "✗ $url → $status (FAIL)"
    FAIL=$((FAIL+1))
  fi
}

check_route "http://localhost:3000/"
check_route "http://localhost:3000/cellar"
check_route "http://localhost:3000/wines/new"
check_route "http://localhost:3000/wines/$WINE_ID"
check_route "http://localhost:3000/wines/$WINE_ID/edit"
check_route "http://localhost:3000/wines/$WINE_ID/tasting-notes/new"
check_route "http://localhost:3000/locations"

echo ""
echo "Routes: $PASS passed, $FAIL failed"
[ "$FAIL" -eq 0 ] && echo "ALL 7 ROUTES OK" || echo "ROUTE FAILURES DETECTED"
```

---

### Step 6: Nav link audit

Verify no nav link points to an unimplemented route:

```bash
# The Nav component must only link to these 4 implemented routes:
# / /cellar /wines/new /locations
# Any link to /wines or /settings (without subpath) is a dead link

echo "=== Nav link audit ==="
# Check Nav.tsx for links to non-existent routes
DEAD_LINKS=$(grep -rn 'href="/wines"[^/]\|href="/settings"' app/components/Nav.tsx components/ 2>/dev/null)
if [ -n "$DEAD_LINKS" ]; then
  echo "✗ Dead nav links found:"
  echo "$DEAD_LINKS"
else
  echo "✓ No dead nav links found"
fi

# Confirm the 4 primary nav links exist
grep -n '"/"\|"/cellar"\|"/wines/new"\|"/locations"' app/components/Nav.tsx && echo "✓ All 4 nav links present"
```

---

### Step 7: iframe header audit

Confirm no frame-blocking headers are emitted:

```bash
echo "=== Frame header audit ==="
XFRAME=$(curl -sf -I http://localhost:3000/ 2>/dev/null | grep -i 'x-frame-options')
CSP=$(curl -sf -I http://localhost:3000/ 2>/dev/null | grep -i 'content-security-policy' | grep -i 'frame-ancestors')
if [ -z "$XFRAME" ]; then
  echo "✓ No X-Frame-Options header emitted"
else
  echo "✗ X-Frame-Options found: $XFRAME"
fi
if [ -z "$CSP" ]; then
  echo "✓ No frame-ancestors in CSP"
else
  echo "✗ frame-ancestors found in CSP: $CSP"
fi
```

---

### Step 8: Teardown

```bash
docker compose down
echo "Stack stopped cleanly"
```
  </action>
  <verify>
```bash
# Pre-flight: verify all three critical files are correct
test -f next.config.mjs && echo "next.config.mjs OK" && \
test ! -f next.config.ts && echo "No next.config.ts OK" && \
grep -q 'standalone' next.config.mjs && echo "standalone OK" && \
grep -q 'service_healthy' docker-compose.yml && echo "healthcheck OK" && \
grep -q '@db:' docker-compose.yml && echo "db host OK" && \
grep -q 'npm run migrate' Dockerfile && echo "migrate in CMD OK" && \
echo "PRE-FLIGHT CONTRACT_OK"
```
  </verify>
  <done>
All 7 routes return HTTP 200: `/` (dashboard), `/cellar` (collection list), `/wines/new` (add wine form), `/wines/[id]` (wine detail), `/wines/[id]/edit` (edit form), `/wines/[id]/tasting-notes/new` (tasting note form), `/locations` (storage locations). No dead nav links. `X-Frame-Options` header is absent from all responses. `frame-ancestors` CSP directive is absent. Docker stack starts cleanly (`docker compose up -d`), all services reach `Up` state, and `docker compose down` stops them cleanly.
  </done>
</task>

</tasks>

<verification>
Full integration verification after both tasks complete:

```bash
# 1. Critical config files
test -f next.config.mjs && echo "✓ next.config.mjs exists"
test ! -f next.config.ts && echo "✓ No next.config.ts (would break Next.js 14)"
grep -q 'standalone' next.config.mjs && echo "✓ output: standalone"
grep -q 'X-Frame-Options' next.config.mjs && echo "✗ X-Frame-Options in next.config.mjs!" || echo "✓ No X-Frame-Options in config"
grep -q 'frame-ancestors' next.config.mjs && echo "✗ frame-ancestors in next.config.mjs!" || echo "✓ No frame-ancestors in config"

# 2. Docker Compose
grep -q 'service_healthy' docker-compose.yml && echo "✓ healthcheck dependency"
grep -q 'wineapp_data' docker-compose.yml && echo "✓ named volume"
grep -q '@db:' docker-compose.yml && echo "✓ DATABASE_URL host=db"
grep -q 'postgres:16' docker-compose.yml && echo "✓ postgres:16 image"
grep -q 'pg_isready' docker-compose.yml && echo "✓ pg_isready healthcheck"

# 3. Dockerfile
grep -q 'npm run migrate' Dockerfile && echo "✓ auto-migration in entrypoint"
grep -q 'node server.js\|next start' Dockerfile && echo "✓ Next.js start command"
grep -q 'HOSTNAME=0.0.0.0\|0\.0\.0\.0' Dockerfile && echo "✓ binds 0.0.0.0"
grep -q 'nextjs\|adduser' Dockerfile && echo "✓ non-root user"

# 4. Migration runner
test -f scripts/migrate.js && echo "✓ scripts/migrate.js present"
node -e "const p=require('./package.json'); if(!p.scripts||!p.scripts.migrate) process.exit(1)" && echo "✓ npm run migrate script wired"

# 5. Docker build test
docker build -t wineapp-verify-check . 2>&1 | tail -5 && echo "✓ Docker build succeeds"

# 6. Compose config validation
docker compose config --quiet && echo "✓ docker-compose.yml valid"
```
</verification>

<success_criteria>
Wave 4 (integration) is complete when:
- `next.config.mjs` exists with `.mjs` extension; `next.config.ts` does NOT exist; `output: 'standalone'` is set
- `next.config.mjs` emits zero `X-Frame-Options` headers and zero `frame-ancestors` CSP directives in any route
- `docker-compose.yml` defines `db` service (postgres:16, `pg_isready` healthcheck, named volume `wineapp_data`) and `app` service (port 3000:3000, `DATABASE_URL=postgresql://wineapp:wineapp@db:5432/wineapp`, `depends_on: db: condition: service_healthy`)
- `Dockerfile` produces a working container via multi-stage build with non-root user; CMD is `sh -c 'npm run migrate && node server.js'`
- `DATABASE_URL` host is `db` everywhere — never `localhost` in docker-compose.yml or Dockerfile ENV
- `docker compose up` starts both services with zero manual steps; migrations run automatically on app start
- All 7 routes return HTTP 200: `/`, `/cellar`, `/wines/new`, `/wines/:id`, `/wines/:id/edit`, `/wines/:id/tasting-notes/new`, `/locations`
- No nav link points to `/wines` (bare), `/settings`, or any other unimplemented route
- `docker compose down` stops all containers cleanly
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/06-SUMMARY.md` with:
- Files created/modified
- Docker build result (success/failure + any fixes applied)
- Route smoke test results (all 7 routes, HTTP status codes)
- Frame header audit result (X-Frame-Options absent, frame-ancestors absent)
- Any deviations from the plan and how they were resolved
- Final confirmation: `docker compose up` → all routes 200 → `docker compose down` clean
</output>
