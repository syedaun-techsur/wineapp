---

## 2. Component Architecture

### Backend Components

#### DB Connection Pool (`lib/db/pool.ts`)

Manages the PostgreSQL connection pool. Exported as a singleton so all Server Components and API routes share one pool across the Node.js process lifetime.

```
lib/
  db/
    pool.ts          ← singleton pg.Pool; reads DATABASE_URL
    queries/
      wines.ts       ← all wine-related SQL helpers
      locations.ts   ← storage location SQL helpers
      events.ts      ← bottle event SQL helpers
      notes.ts       ← tasting note SQL helpers
      dashboard.ts   ← aggregate query helpers
      settings.ts    ← app settings read/write
```

Responsibilities:
- Open connection pool on first import (`max: 10`)
- Expose `query(sql, params)` wrapper
- Expose `withTransaction(fn)` helper for atomic operations (decrement+event, delete location)

#### API Route Handlers (`app/api/`)

All API routes are Next.js 14 App Router route files (`route.ts`). They:
- Parse and validate the request body / path params
- Delegate to the query helpers in `lib/db/queries/`
- Return structured JSON responses with correct HTTP status codes
- Never emit frame-blocking headers (controlled globally in `next.config.mjs`)

#### Server Actions (`app/actions/`)

Used for form submissions from Client Components. Server Actions replace traditional form POST to API routes for create/update/delete operations initiated from forms. They run on the server, call the same `lib/db/queries/` helpers, and trigger redirects via `redirect()` from `next/navigation`.

#### Migration Runner (`scripts/migrate.js`)

Node.js script executed as `npm run migrate` before Next.js starts. Reads `.sql` files from `db/` in lexicographic order, executes each in a transaction, and exits with code 0 on success.

---

### Frontend Components

#### Layout & Navigation (`app/layout.tsx`)

Root layout providing:
- Google Fonts / self-hosted font loading (Montserrat 900, Open Sans 400/600, JetBrains Mono 400)
- Global CSS variables (brand colors, typography scale)
- Top navigation bar linking to: `/` (Dashboard), `/cellar` (Collection), `/locations` (Locations)
- Footer (optional)

Navigation links: ONLY to implemented routes — `/`, `/cellar`, `/locations`. No links to unimplemented routes.

#### Page Components (Server Components)

| File | Route | Data fetched |
|------|-------|-------------|
| `app/page.tsx` | `/` | Dashboard aggregate data |
| `app/cellar/page.tsx` | `/cellar` | All wines with location names + latest ratings |
| `app/wines/new/page.tsx` | `/wines/new` | Storage locations list |
| `app/wines/[id]/page.tsx` | `/wines/[id]` | Wine detail + events + notes |
| `app/wines/[id]/edit/page.tsx` | `/wines/[id]/edit` | Wine record + locations list |
| `app/wines/[id]/tasting-notes/new/page.tsx` | `/wines/[id]/tasting-notes/new` | Wine name/vintage + app_settings |
| `app/locations/page.tsx` | `/locations` | All locations with wine counts + app_settings |

#### Client Components

| Component | Purpose |
|-----------|---------|
| `WineForm` | Add/Edit wine form with client-side validation; calls Server Action |
| `CellarList` | Client Component receiving wines array; handles all F3 filter/sort/search state + sessionStorage persistence |
| `FilterPanel` | Filter controls (type, region, vintage, etc.) inside CellarList |
| `FilterChips` | Dismissible active filter chip badges |
| `QuantityControls` | +/− buttons on wine detail; PATCH/POST via fetch; shows modal for decrement |
| `Decrement Modal` | Event type selector + note textarea; triggered by − button |
| `TastingNotePrompt` | Post-consume/gift banner prompting tasting note creation |
| `LocationsManager` | Inline create/rename/delete for storage locations |
| `ReadinessBadge` | Pure display component for drinking window status |

#### Shared UI Components (`components/ui/`)

| Component | Description |
|-----------|-------------|
| `Button` | 2px-radius, uppercase, brand-compliant; variants: primary (gold), secondary (black), destructive |
| `Badge` | Readiness badge, Cellar Empty badge, Location Unknown badge |
| `Card` | Wine card used on cellar list, dashboard shelf, recently added/rated lists |
| `Modal` | Accessible dialog for delete confirmation, decrement event selection |
| `Input`, `Select`, `Textarea` | Form controls styled to USWDS + TechSur brand |
| `ErrorMessage` | Inline field validation error message |
| `EmptyState` | Empty collection / no-filter-match states |

---

### Data Flow: Add Wine

```
User fills /wines/new form
      │
      ▼
WineForm (Client Component)
  Client-side validation (required fields, vintage range, bottle size)
      │ on submit
      ▼
Server Action: createWine(formData)
  Server-side validation
      │
      ├─ fail → return field errors → WineForm shows inline messages
      │
      └─ pass → INSERT into wines
                    │
                    ▼
                redirect(303) → /wines/[new_id]
```

### Data Flow: Decrement + Bottle Event (Atomic)

```
User clicks − button on /wines/[id]
      │
      ▼
DecremantModal opens
  User selects event_type + optional note
      │ confirms
      ▼
POST /api/wines/[id]/bottle-events
      │
      ▼
API Route Handler
  BEGIN TRANSACTION
    CHECK quantity > 0           ← 409 if zero
    UPDATE wines SET quantity = quantity - 1 WHERE id = $1
    INSERT INTO bottle_events (wine_id, event_type, note, occurred_at)
  COMMIT
      │
      ├─ success → { quantity, event } → client updates display
      │
      └─ fail → ROLLBACK → 500 DB_ERROR
```

---
