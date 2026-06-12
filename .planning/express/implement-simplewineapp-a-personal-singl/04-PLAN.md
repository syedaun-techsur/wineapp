---
phase: implement-simplewineapp-a-personal-singl
plan: 04
type: execute
wave: 3
depends_on: [1, 2]
files_modified:
  - app/cellar/page.tsx
  - app/components/CellarList.tsx
  - app/components/FilterPanel.tsx
  - app/components/FilterChips.tsx
  - app/components/WineCard.tsx
  - app/components/ReadinessBadge.tsx
  - app/globals.css
autonomous: true

features:
  implements: ["F3", "F5"]
  depends_on: ["F0", "F1", "F2"]
  enables: ["F6"]

must_haves:
  truths:
    - "Navigating to /cellar loads all wines from the server and renders wine cards with readiness badges"
    - "Typing in the search box filters the visible wine list client-side within 200–300 ms debounce"
    - "Selecting a filter dimension (type, region, readiness, etc.) narrows the list with AND logic across dimensions and OR within"
    - "Active filters appear as dismissible chip badges; clicking × removes that filter; Clear all resets everything"
    - "Sort dropdown changes the card ordering (drink window, vintage, newest, producer, rating)"
    - "Filter + sort state persists in sessionStorage key 'wineapp_cellar_filter_state' and is restored on return navigation"
    - "Each wine card shows the readiness badge (Drink Now / Approaching Peak / Hold / Past Window / No Window Set / Cellar Empty)"
    - "Result count label 'Showing N of M wines' updates reactively"
    - "Empty filter state shows 'No wines match your filters.' with a Clear all link"
    - "Empty collection state shows 'Your cellar is empty. Add your first wine →'"
  artifacts:
    - path: "app/cellar/page.tsx"
      provides: "Server Component — fetches all wines via GET /api/wines, passes to CellarList"
      contains: "CellarList"
    - path: "app/components/CellarList.tsx"
      provides: "Client Component — search/filter/sort/sessionStorage logic + renders WineCard list"
      exports: ["CellarList"]
    - path: "app/components/FilterPanel.tsx"
      provides: "Client Component — filter dimension overlay panel with checkboxes"
      exports: ["FilterPanel"]
    - path: "app/components/FilterChips.tsx"
      provides: "Client Component — dismissible active filter chips + Clear all"
      exports: ["FilterChips"]
    - path: "app/components/WineCard.tsx"
      provides: "Presentational component — wine card with ReadinessBadge, location, rating"
      exports: ["WineCard"]
    - path: "app/components/ReadinessBadge.tsx"
      provides: "Renders colored pill badge from ReadinessBadge shape; used by WineCard + detail page"
      exports: ["ReadinessBadge"]
  key_links:
    - from: "app/cellar/page.tsx"
      to: "/api/wines"
      via: "fetch in Server Component"
      pattern: "fetch.*api/wines"
    - from: "app/components/CellarList.tsx"
      to: "lib/utils/readiness.ts"
      via: "import getReadinessBadge for client-side readiness filter"
      pattern: "getReadinessBadge"
    - from: "app/components/CellarList.tsx"
      to: "sessionStorage"
      via: "wineapp_cellar_filter_state key on every filter/sort change"
      pattern: "wineapp_cellar_filter_state"
    - from: "app/components/WineCard.tsx"
      to: "app/components/ReadinessBadge.tsx"
      via: "ReadinessBadge component rendered inside WineCard"
      pattern: "ReadinessBadge"

integration_contracts:
  requires:
    - from_plan: "01"
      artifact: "db/001_initial_schema.sql"
      exports: ["wines table", "storage_locations table", "tasting_notes table"]
      verify: "grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/wines/route.ts"
      exports: ["GET"]
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/wines/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "lib/utils/readiness.ts"
      exports: ["getReadinessBadge", "ReadinessBadge", "ReadinessStatus"]
      verify: "grep -n 'getReadinessBadge' lib/utils/readiness.ts && echo CONTRACT_OK"
  provides:
    - artifact: "app/cellar/page.tsx"
      exports: ["default CellarPage (Server Component)"]
      shape: "Server Component; fetches GET /api/wines; renders <CellarList wines={wines} />"
      verify: "grep -n 'CellarList' app/cellar/page.tsx && echo CONTRACT_OK"
    - artifact: "app/components/CellarList.tsx"
      exports: ["CellarList"]
      shape: |
        'use client'
        interface CellarFilterState { search: string; filterTypes: string[]; filterProducers: string[]; filterCountries: string[]; filterRegions: string[]; filterVintages: (number|string)[]; filterGrapes: string[]; filterLocations: string[]; filterReadiness: ReadinessStatus[]; filterRatingMin: number | null; sortBy: SortOption; }
        export function CellarList({ wines }: { wines: WineWithMeta[] })
      verify: "grep -n 'CellarList\\|wineapp_cellar_filter_state' app/components/CellarList.tsx && echo CONTRACT_OK"
    - artifact: "app/components/ReadinessBadge.tsx"
      exports: ["ReadinessBadge"]
      shape: "export function ReadinessBadge({ badge }: { badge: ReadinessBadge }) — renders colored pill"
      verify: "grep -n 'export.*ReadinessBadge\\|export function ReadinessBadge' app/components/ReadinessBadge.tsx && echo CONTRACT_OK"
    - artifact: "app/components/WineCard.tsx"
      exports: ["WineCard"]
      shape: "export function WineCard({ wine }: { wine: WineWithMeta }) — card with ReadinessBadge, links to /wines/[id]"
      verify: "grep -n 'export.*WineCard\\|export function WineCard' app/components/WineCard.tsx && echo CONTRACT_OK"
---

<objective>
Build the Cellar/Collection list page at `/cellar` — the primary wine browsing screen implementing F3 (Search & Filter) and F5 (Drinking Window readiness badges on wine cards).

Purpose: This is the core navigation destination where users find, filter, and browse their collection. Client-side search + filter means instant feedback; sessionStorage persistence means filter state survives navigation to wine detail and back — the critical UX flow for the weekly collection audit (Flow-02).

Output:
- `app/cellar/page.tsx` — Server Component that loads all wines once and passes to CellarList
- `app/components/CellarList.tsx` — Client Component with full search/filter/sort/sessionStorage logic
- `app/components/FilterPanel.tsx` — overlay panel with per-dimension checkboxes
- `app/components/FilterChips.tsx` — dismissible active filter chips + Clear all
- `app/components/WineCard.tsx` — wine card with readiness badge, location, latest rating
- `app/components/ReadinessBadge.tsx` — reusable colored pill badge (used by WineCard + detail page)
- `app/globals.css` — global CSS variables (TechSur design tokens) if not already present
</objective>

<feature_dependencies>
Implements: F3: Search & Filter (client-side full-text search, 9 filter dimensions, dismissible chips, sort options, sessionStorage persistence); F5: Drinking Window (ReadinessBadge component uses getReadinessBadge() from lib/utils/readiness.ts on every render)
Depends on: F0 wines table + GET /api/wines (wave 1+2), F2 storage_locations table (wave 1), F5 getReadinessBadge() utility (wave 2)
Enables: F6 Dashboard links to /cellar?filter=... (wave 3c)
</feature_dependencies>

<execution_context>
@.planning/express/implement-simplewineapp-a-personal-singl/WAVE-SCHEDULE.md
@.planning/express/implement-simplewineapp-a-personal-singl/01-PLAN.md
@.planning/express/implement-simplewineapp-a-personal-singl/02-PLAN.md
</execution_context>

<context>
@.planning/PROJECT.md
@project_specs/UX-Mockup-wineapp.md
@project_specs/UserStories-wineapp.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: ReadinessBadge component, WineCard component, and global CSS tokens</name>
  <files>
    app/components/ReadinessBadge.tsx
    app/components/WineCard.tsx
    app/globals.css
  </files>
  <action>
Create the reusable presentational components and global CSS tokens. These are consumed by both the Cellar list (this plan) and future Wine Detail / Dashboard pages.

---

### A. `app/globals.css`

Create (or ensure it contains) the TechSur design tokens. If the file already exists, read it first and ONLY ADD the variables block if it is not already present — do NOT overwrite existing content.

```css
/* TechSur Design Tokens */
:root {
  --color-bg: #0A0A0A;
  --color-surface: #FAFAF7;
  --color-accent: #FBCA5C;
  --color-text: #1A1A1A;
  --color-text-inv: #FAFAF7;
  --color-text-muted: #6B7280;

  --badge-drink-now: #22C55E;
  --badge-approaching: #F59E0B;
  --badge-hold: #3B82F6;
  --badge-past: #EF4444;
  --badge-neutral: #9CA3AF;
  --badge-empty: #6B7280;
  --badge-location-unknown: #F59E0B;

  --font-display: 'Montserrat', sans-serif;
  --font-body: 'Open Sans', sans-serif;
  --font-label: 'JetBrains Mono', monospace;
  --radius-btn: 2px;
  --radius-card: 4px;
}

/* Global resets */
*, *::before, *::after { box-sizing: border-box; }
body {
  margin: 0;
  background-color: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-body);
}
```

Also add a Google Fonts import at the top if not already present. Since this is Next.js App Router, font imports go in `app/layout.tsx` (not globals.css), so only add CSS variables here — no @import for fonts.

---

### B. `app/components/ReadinessBadge.tsx`

```tsx
'use client';
import type { ReadinessBadge as ReadinessBadgeType } from '@/lib/utils/readiness';

const COLOR_MAP: Record<string, string> = {
  '--badge-drink-now': '#22C55E',
  '--badge-approaching': '#F59E0B',
  '--badge-hold': '#3B82F6',
  '--badge-past': '#EF4444',
  '--badge-neutral': '#9CA3AF',
  '--badge-empty': '#6B7280',
};

interface Props {
  badge: ReadinessBadgeType;
  /** Optional override for Cellar Empty state (when quantity=0) */
  cellarEmpty?: boolean;
}

export function ReadinessBadge({ badge, cellarEmpty = false }: Props) {
  const displayBadge = cellarEmpty
    ? { status: 'cellar_empty' as const, label: 'Cellar Empty', colorToken: '--badge-empty' }
    : badge;

  const bgColor = COLOR_MAP[displayBadge.colorToken] ?? '#9CA3AF';

  return (
    <span
      style={{
        display: 'inline-block',
        backgroundColor: bgColor,
        color: '#fff',
        fontFamily: 'var(--font-label)',
        fontSize: '10px',
        fontWeight: 700,
        letterSpacing: '0.08em',
        textTransform: 'uppercase',
        padding: '3px 8px',
        borderRadius: '2px',
        lineHeight: 1.4,
        whiteSpace: 'nowrap',
      }}
      aria-label={`Readiness: ${displayBadge.label}`}
    >
      {displayBadge.label}
    </span>
  );
}
```

---

### C. `app/components/WineCard.tsx`

The wine card renders all information shown in UX-Mockup Screen-01. It links to `/wines/[id]`.

The `WineWithMeta` type matches what `GET /api/wines` returns (from wave 2 `listWines()` query):
- All columns from `wines` table
- `storage_location_name: string | null` (from LEFT JOIN)
- `latest_rating: number | null` (from subquery)
- `drink_window_start: number | null`
- `drink_window_end: number | null`
- `quantity: number`

```tsx
'use client';
import Link from 'next/link';
import { getReadinessBadge } from '@/lib/utils/readiness';
import { ReadinessBadge } from './ReadinessBadge';

// Matches shape returned by GET /api/wines (listWines query from wave 2)
export interface WineWithMeta {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: string;
  grape_varieties: string | null;
  country: string | null;
  region: string | null;
  bottle_size_ml: number;
  quantity: number;
  storage_location_id: string | null;
  storage_location_name: string | null;
  drink_window_start: number | null;
  drink_window_end: number | null;
  notes: string | null;
  latest_rating: number | null;
  created_at: string;
  updated_at: string;
}

interface Props {
  wine: WineWithMeta;
  ratingSystem?: '5star' | '100pt';
}

function formatBottleSize(ml: number): string {
  if (ml === 375) return '375ml';
  if (ml === 750) return '750ml';
  if (ml === 1000) return '1L';
  if (ml === 1500) return '1.5L';
  if (ml === 3000) return '3L';
  if (ml === 6000) return '6L';
  return `${ml}ml`;
}

function formatRating(rating: number | null, system: '5star' | '100pt'): string {
  if (rating === null) return '';
  if (system === '5star') return '★'.repeat(rating) + '☆'.repeat(5 - rating);
  return `${rating}pt`;
}

export function WineCard({ wine, ratingSystem = '5star' }: Props) {
  const badge = getReadinessBadge(wine.drink_window_start, wine.drink_window_end);
  const cellarEmpty = wine.quantity === 0;
  const locationUnknown = wine.storage_location_id !== null && wine.storage_location_name === null
    || wine.storage_location_id === null;

  return (
    <Link
      href={`/wines/${wine.id}`}
      style={{ textDecoration: 'none', color: 'inherit', display: 'block' }}
      aria-label={`View details for ${wine.name} ${wine.vintage_year}`}
    >
      <article
        style={{
          backgroundColor: 'var(--color-surface)',
          borderRadius: 'var(--radius-card)',
          padding: '16px',
          marginBottom: '12px',
          border: '1px solid #E5E5E3',
          transition: 'box-shadow 0.15s ease, border-color 0.15s ease',
          cursor: 'pointer',
        }}
        onMouseEnter={e => {
          const el = e.currentTarget as HTMLElement;
          el.style.boxShadow = '0 2px 12px rgba(0,0,0,0.12)';
          el.style.borderColor = 'var(--color-accent)';
        }}
        onMouseLeave={e => {
          const el = e.currentTarget as HTMLElement;
          el.style.boxShadow = '';
          el.style.borderColor = '#E5E5E3';
        }}
      >
        {/* Readiness badge row */}
        <div style={{ marginBottom: '8px' }}>
          <ReadinessBadge badge={badge} cellarEmpty={cellarEmpty} />
        </div>

        {/* Wine name */}
        <h3
          style={{
            margin: '0 0 2px 0',
            fontFamily: 'var(--font-display)',
            fontWeight: 900,
            fontSize: '16px',
            color: 'var(--color-text)',
            lineHeight: 1.3,
          }}
        >
          {wine.name}
        </h3>

        {/* Producer */}
        <p
          style={{
            margin: '0 0 6px 0',
            fontFamily: 'var(--font-body)',
            fontSize: '13px',
            color: '#4B5563',
          }}
        >
          {wine.producer}
        </p>

        {/* Vintage · Type · Size · Quantity */}
        <p
          style={{
            margin: '0 0 8px 0',
            fontFamily: 'var(--font-body)',
            fontSize: '12px',
            color: '#6B7280',
          }}
        >
          {wine.vintage_year} · {wine.wine_type} · {formatBottleSize(wine.bottle_size_ml)} ·{' '}
          {wine.quantity} {wine.quantity === 1 ? 'bottle' : 'bottles'}
        </p>

        {/* Location + Rating row */}
        <div
          style={{
            display: 'flex',
            justifyContent: 'space-between',
            alignItems: 'center',
            gap: '8px',
            flexWrap: 'wrap',
          }}
        >
          <span
            style={{
              fontFamily: 'var(--font-label)',
              fontSize: '11px',
              textTransform: 'uppercase',
              letterSpacing: '0.05em',
              color: locationUnknown ? 'var(--badge-location-unknown)' : '#374151',
            }}
          >
            📍{' '}
            {locationUnknown
              ? 'Location Unknown'
              : wine.storage_location_name ?? 'Unknown'}
          </span>

          {wine.latest_rating !== null && (
            <span
              style={{
                fontFamily: 'var(--font-label)',
                fontSize: '11px',
                textTransform: 'uppercase',
                letterSpacing: '0.05em',
                color: '#374151',
              }}
            >
              {formatRating(wine.latest_rating, ratingSystem)}
            </span>
          )}
        </div>

        {/* Drinking window */}
        {(wine.drink_window_start || wine.drink_window_end) && (
          <p
            style={{
              margin: '6px 0 0 0',
              fontFamily: 'var(--font-body)',
              fontSize: '11px',
              color: '#9CA3AF',
            }}
          >
            Window: {wine.drink_window_start ?? '?'} – {wine.drink_window_end ?? '?'}
          </p>
        )}
      </article>
    </Link>
  );
}
```
  </action>
  <verify>
```bash
# ReadinessBadge component exists and exports
grep -n 'export function ReadinessBadge' app/components/ReadinessBadge.tsx && echo "ReadinessBadge OK"

# WineCard component exists and exports WineWithMeta interface
grep -n 'export function WineCard' app/components/WineCard.tsx && echo "WineCard OK"
grep -n 'export interface WineWithMeta' app/components/WineCard.tsx && echo "WineWithMeta interface OK"

# WineCard uses ReadinessBadge
grep -n 'ReadinessBadge' app/components/WineCard.tsx && echo "WineCard uses ReadinessBadge OK"

# WineCard uses getReadinessBadge from lib/utils/readiness
grep -n 'getReadinessBadge' app/components/WineCard.tsx && echo "WineCard uses getReadinessBadge OK"

# globals.css has design tokens
grep -n 'color-accent\|badge-drink-now\|font-display' app/globals.css && echo "globals.css tokens OK"
```
  </verify>
  <done>
`app/components/ReadinessBadge.tsx` exports `ReadinessBadge` function component with colored pill rendering for all 6 readiness states (including Cellar Empty override). `app/components/WineCard.tsx` exports `WineCard` and `WineWithMeta` interface; renders readiness badge via `getReadinessBadge()`, location (amber if unknown), latest rating, and links to `/wines/[id]`. `app/globals.css` contains all TechSur CSS custom properties.
  </done>
</task>

<task type="auto">
  <name>Task 2: FilterPanel, FilterChips, CellarList (Client Component), and Cellar page (Server Component)</name>
  <files>
    app/components/FilterPanel.tsx
    app/components/FilterChips.tsx
    app/components/CellarList.tsx
    app/cellar/page.tsx
  </files>
  <action>
Build the complete F3 filter/search/sort system and the cellar page.

---

### A. `app/components/FilterPanel.tsx`

Overlay panel that shows checkboxes for a single filter dimension. Controlled by parent (CellarList).

```tsx
'use client';

interface FilterPanelProps {
  title: string;
  options: string[];
  selected: string[];
  onToggle: (value: string) => void;
  onClose: () => void;
  onClear: () => void;
}

export function FilterPanel({ title, options, selected, onToggle, onClose, onClear }: FilterPanelProps) {
  if (options.length === 0) return null;

  return (
    <>
      {/* Backdrop */}
      <div
        onClick={onClose}
        style={{
          position: 'fixed',
          inset: 0,
          backgroundColor: 'rgba(0,0,0,0.4)',
          zIndex: 40,
        }}
        aria-hidden="true"
      />

      {/* Panel */}
      <div
        role="dialog"
        aria-modal="true"
        aria-label={`Filter by ${title}`}
        style={{
          position: 'fixed',
          bottom: 0,
          left: 0,
          right: 0,
          backgroundColor: 'var(--color-surface)',
          borderRadius: '8px 8px 0 0',
          padding: '20px',
          zIndex: 50,
          maxHeight: '70vh',
          overflowY: 'auto',
        }}
      >
        {/* Header */}
        <div
          style={{
            display: 'flex',
            justifyContent: 'space-between',
            alignItems: 'center',
            marginBottom: '16px',
          }}
        >
          <span
            style={{
              fontFamily: 'var(--font-label)',
              fontSize: '12px',
              fontWeight: 700,
              textTransform: 'uppercase',
              letterSpacing: '0.08em',
              color: 'var(--color-text)',
            }}
          >
            Filter: {title}
          </span>
          <button
            onClick={onClose}
            aria-label="Close filter panel"
            style={{
              background: 'none',
              border: 'none',
              cursor: 'pointer',
              fontSize: '20px',
              color: '#6B7280',
              padding: '4px 8px',
              minWidth: '44px',
              minHeight: '44px',
              display: 'flex',
              alignItems: 'center',
              justifyContent: 'center',
            }}
          >
            ×
          </button>
        </div>

        {/* Checkbox options */}
        <ul style={{ listStyle: 'none', padding: 0, margin: '0 0 16px 0' }}>
          {options.map(opt => (
            <li key={opt} style={{ marginBottom: '12px' }}>
              <label
                style={{
                  display: 'flex',
                  alignItems: 'center',
                  gap: '12px',
                  cursor: 'pointer',
                  fontFamily: 'var(--font-body)',
                  fontSize: '15px',
                  color: 'var(--color-text)',
                  minHeight: '44px',
                }}
              >
                <input
                  type="checkbox"
                  checked={selected.includes(opt)}
                  onChange={() => onToggle(opt)}
                  style={{ width: '18px', height: '18px', cursor: 'pointer', accentColor: 'var(--color-accent)' }}
                />
                {opt}
              </label>
            </li>
          ))}
        </ul>

        {/* Actions */}
        <div style={{ display: 'flex', gap: '12px' }}>
          <button
            onClick={onClear}
            style={{
              flex: 1,
              padding: '12px',
              background: 'none',
              border: '1px solid #D1D5DB',
              borderRadius: 'var(--radius-btn)',
              fontFamily: 'var(--font-label)',
              fontSize: '12px',
              fontWeight: 700,
              textTransform: 'uppercase',
              letterSpacing: '0.08em',
              cursor: 'pointer',
              color: 'var(--color-text)',
              minHeight: '44px',
            }}
          >
            Clear
          </button>
          <button
            onClick={onClose}
            style={{
              flex: 2,
              padding: '12px',
              backgroundColor: 'var(--color-accent)',
              border: 'none',
              borderRadius: 'var(--radius-btn)',
              fontFamily: 'var(--font-label)',
              fontSize: '12px',
              fontWeight: 700,
              textTransform: 'uppercase',
              letterSpacing: '0.08em',
              cursor: 'pointer',
              color: '#0A0A0A',
              minHeight: '44px',
            }}
          >
            Apply
          </button>
        </div>
      </div>
    </>
  );
}
```

---

### B. `app/components/FilterChips.tsx`

Displays active filters as dismissible chips. One chip per active filter value.

```tsx
'use client';

export interface ActiveChip {
  /** Human-readable label for display */
  label: string;
  /** Callback to remove this chip */
  onRemove: () => void;
}

interface FilterChipsProps {
  chips: ActiveChip[];
  onClearAll: () => void;
}

export function FilterChips({ chips, onClearAll }: FilterChipsProps) {
  if (chips.length === 0) return null;

  return (
    <div
      style={{ display: 'flex', flexWrap: 'wrap', gap: '8px', alignItems: 'center' }}
      aria-label="Active filters"
    >
      {chips.map((chip, idx) => (
        <span
          key={`${chip.label}-${idx}`}
          style={{
            display: 'inline-flex',
            alignItems: 'center',
            gap: '6px',
            backgroundColor: '#F3F4F6',
            border: '1px solid #D1D5DB',
            borderRadius: '999px',
            padding: '4px 10px 4px 12px',
            fontFamily: 'var(--font-label)',
            fontSize: '11px',
            fontWeight: 700,
            textTransform: 'uppercase',
            letterSpacing: '0.05em',
            color: 'var(--color-text)',
          }}
        >
          {chip.label}
          <button
            onClick={chip.onRemove}
            aria-label={`Remove filter: ${chip.label}`}
            style={{
              background: 'none',
              border: 'none',
              cursor: 'pointer',
              padding: '0',
              color: '#6B7280',
              fontSize: '14px',
              lineHeight: 1,
              display: 'flex',
              alignItems: 'center',
              justifyContent: 'center',
              width: '18px',
              height: '18px',
            }}
          >
            ×
          </button>
        </span>
      ))}
      <button
        onClick={onClearAll}
        style={{
          background: 'none',
          border: 'none',
          cursor: 'pointer',
          fontFamily: 'var(--font-label)',
          fontSize: '11px',
          fontWeight: 700,
          textTransform: 'uppercase',
          letterSpacing: '0.05em',
          color: '#EF4444',
          padding: '4px 8px',
          minHeight: '44px',
        }}
      >
        Clear all
      </button>
    </div>
  );
}
```

---

### C. `app/components/CellarList.tsx`

The core Client Component. Receives all wines from the Server Component, handles all search/filter/sort logic client-side, persists state to sessionStorage.

Key implementation details:
- sessionStorage key: `wineapp_cellar_filter_state` (F3-FR-11)
- Search debounce: 200ms (F3-FR-03)
- OR within dimension, AND across dimensions (F3-FR-05, F3-FR-06)
- Readiness filter uses `getReadinessBadge()` client-side (F3-FR-13)
- Vintage filter supports decade strings like "1990s" (F3-FR-14)
- Sort options: drink_window, newest, oldest, vintage_asc, vintage_desc, producer_az, rating_desc (F3-FR-09)
- If URL has `?readiness=drink-now` or `?type=Red` etc., parse on mount and pre-populate filters (for dashboard links)

```tsx
'use client';

import { useState, useEffect, useCallback, useRef } from 'react';
import { useSearchParams } from 'next/navigation';
import { getReadinessBadge, type ReadinessStatus } from '@/lib/utils/readiness';
import type { WineWithMeta } from './WineCard';
import { WineCard } from './WineCard';
import { FilterPanel } from './FilterPanel';
import { FilterChips, type ActiveChip } from './FilterChips';

const SESSION_KEY = 'wineapp_cellar_filter_state';

type SortOption =
  | 'drink_window'
  | 'newest'
  | 'oldest'
  | 'vintage_asc'
  | 'vintage_desc'
  | 'producer_az'
  | 'rating_desc';

interface CellarFilterState {
  search: string;
  filterTypes: string[];
  filterProducers: string[];
  filterCountries: string[];
  filterRegions: string[];
  filterVintages: (number | string)[];
  filterGrapes: string[];
  filterLocations: string[];
  filterReadiness: ReadinessStatus[];
  filterRatingMin: number | null;
  sortBy: SortOption;
}

const DEFAULT_STATE: CellarFilterState = {
  search: '',
  filterTypes: [],
  filterProducers: [],
  filterCountries: [],
  filterRegions: [],
  filterVintages: [],
  filterGrapes: [],
  filterLocations: [],
  filterReadiness: [],
  filterRatingMin: null,
  sortBy: 'drink_window',
};

function loadSessionState(): CellarFilterState {
  try {
    const raw = sessionStorage.getItem(SESSION_KEY);
    if (!raw) return DEFAULT_STATE;
    const parsed = JSON.parse(raw);
    return { ...DEFAULT_STATE, ...parsed };
  } catch {
    return DEFAULT_STATE;
  }
}

function saveSessionState(state: CellarFilterState) {
  try {
    sessionStorage.setItem(SESSION_KEY, JSON.stringify(state));
  } catch {
    // sessionStorage unavailable — silently ignore (US-3.3)
  }
}

function getReadinessStatusForWine(wine: WineWithMeta): ReadinessStatus {
  return getReadinessBadge(wine.drink_window_start, wine.drink_window_end).status;
}

function matchesDecade(year: number, decadeStr: string): boolean {
  const match = decadeStr.match(/^(\d{4})s$/);
  if (!match) return false;
  const start = parseInt(match[1], 10);
  return year >= start && year < start + 10;
}

function sortWines(wines: WineWithMeta[], sortBy: SortOption): WineWithMeta[] {
  const sorted = [...wines];
  const READINESS_ORDER: Record<ReadinessStatus, number> = {
    drink_now: 0,
    approaching_peak: 1,
    hold: 2,
    past_window: 3,
    no_window: 4,
  };
  switch (sortBy) {
    case 'drink_window':
      return sorted.sort((a, b) => {
        const ra = READINESS_ORDER[getReadinessStatusForWine(a)];
        const rb = READINESS_ORDER[getReadinessStatusForWine(b)];
        if (ra !== rb) return ra - rb;
        return (a.drink_window_end ?? 9999) - (b.drink_window_end ?? 9999);
      });
    case 'newest':
      return sorted.sort((a, b) => new Date(b.created_at).getTime() - new Date(a.created_at).getTime());
    case 'oldest':
      return sorted.sort((a, b) => new Date(a.created_at).getTime() - new Date(b.created_at).getTime());
    case 'vintage_asc':
      return sorted.sort((a, b) => a.vintage_year - b.vintage_year);
    case 'vintage_desc':
      return sorted.sort((a, b) => b.vintage_year - a.vintage_year);
    case 'producer_az':
      return sorted.sort((a, b) => a.producer.localeCompare(b.producer));
    case 'rating_desc':
      return sorted.sort((a, b) => (b.latest_rating ?? -1) - (a.latest_rating ?? -1));
    default:
      return sorted;
  }
}

interface Props {
  wines: WineWithMeta[];
  ratingSystem?: '5star' | '100pt';
}

export function CellarList({ wines, ratingSystem = '5star' }: Props) {
  const searchParams = useSearchParams();

  // Initialize state from sessionStorage, then override with URL params
  const [filterState, setFilterState] = useState<CellarFilterState>(() => {
    const saved = loadSessionState();
    // Apply URL params (from dashboard links like /cellar?readiness=drink-now)
    const urlReadiness = searchParams.get('readiness');
    const urlType = searchParams.get('type');
    const urlRegion = searchParams.get('region');
    const urlDecade = searchParams.get('decade');
    if (urlReadiness || urlType || urlRegion || urlDecade) {
      // URL params take precedence; reset other filters to default
      return {
        ...DEFAULT_STATE,
        filterReadiness: urlReadiness ? ([urlReadiness] as ReadinessStatus[]) : [],
        filterTypes: urlType ? [urlType] : [],
        filterRegions: urlRegion ? [urlRegion] : [],
        filterVintages: urlDecade ? [urlDecade] : [],
      };
    }
    return saved;
  });

  const [openPanel, setOpenPanel] = useState<string | null>(null);
  const [debouncedSearch, setDebouncedSearch] = useState(filterState.search);
  const debounceRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  // Debounce search input (200ms)
  useEffect(() => {
    if (debounceRef.current) clearTimeout(debounceRef.current);
    debounceRef.current = setTimeout(() => {
      setDebouncedSearch(filterState.search);
    }, 200);
    return () => {
      if (debounceRef.current) clearTimeout(debounceRef.current);
    };
  }, [filterState.search]);

  // Persist filter state on every change
  useEffect(() => {
    saveSessionState(filterState);
  }, [filterState]);

  const update = useCallback((patch: Partial<CellarFilterState>) => {
    setFilterState(prev => ({ ...prev, ...patch }));
  }, []);

  const clearAll = useCallback(() => {
    setFilterState(DEFAULT_STATE);
    setDebouncedSearch('');
  }, []);

  // Build unique filter options from wine data
  const allTypes = [...new Set(wines.map(w => w.wine_type))].sort();
  const allProducers = [...new Set(wines.map(w => w.producer))].sort();
  const allCountries = [...new Set(wines.map(w => w.country).filter(Boolean) as string[])].sort();
  const allRegions = [...new Set(wines.map(w => w.region).filter(Boolean) as string[])].sort();
  const allLocations = [...new Set(wines.map(w => w.storage_location_name).filter(Boolean) as string[])].sort();
  const allGrapes = [...new Set(
    wines.flatMap(w => w.grape_varieties ? w.grape_varieties.split(',').map(g => g.trim()) : []).filter(Boolean)
  )].sort();
  const allVintageDecades = [...new Set(wines.map(w => `${Math.floor(w.vintage_year / 10) * 10}s`))].sort();
  const READINESS_OPTIONS: ReadinessStatus[] = ['drink_now', 'approaching_peak', 'hold', 'past_window', 'no_window'];
  const READINESS_LABELS: Record<ReadinessStatus, string> = {
    drink_now: 'Drink Now',
    approaching_peak: 'Approaching Peak',
    hold: 'Hold',
    past_window: 'Past Window',
    no_window: 'No Window Set',
  };

  // Filter wines
  const filtered = wines.filter(wine => {
    // Full-text search (F3-FR-02)
    if (debouncedSearch.trim()) {
      const q = debouncedSearch.toLowerCase();
      const haystack = [wine.name, wine.producer, wine.grape_varieties ?? '', wine.notes ?? ''].join(' ').toLowerCase();
      if (!haystack.includes(q)) return false;
    }
    // Type filter (OR within dimension)
    if (filterState.filterTypes.length > 0 && !filterState.filterTypes.includes(wine.wine_type)) return false;
    // Producer filter
    if (filterState.filterProducers.length > 0 && !filterState.filterProducers.includes(wine.producer)) return false;
    // Country filter
    if (filterState.filterCountries.length > 0 && !filterState.filterCountries.includes(wine.country ?? '')) return false;
    // Region filter
    if (filterState.filterRegions.length > 0 && !filterState.filterRegions.includes(wine.region ?? '')) return false;
    // Vintage filter (exact year or decade string)
    if (filterState.filterVintages.length > 0) {
      const matches = filterState.filterVintages.some(v => {
        if (typeof v === 'number') return wine.vintage_year === v;
        if (typeof v === 'string' && v.endsWith('s')) return matchesDecade(wine.vintage_year, v);
        return wine.vintage_year === Number(v);
      });
      if (!matches) return false;
    }
    // Grape filter
    if (filterState.filterGrapes.length > 0) {
      const wineGrapes = (wine.grape_varieties ?? '').split(',').map(g => g.trim());
      if (!filterState.filterGrapes.some(g => wineGrapes.includes(g))) return false;
    }
    // Location filter
    if (filterState.filterLocations.length > 0 && !filterState.filterLocations.includes(wine.storage_location_name ?? '')) return false;
    // Readiness filter (F3-FR-13 — uses getReadinessBadge client-side)
    if (filterState.filterReadiness.length > 0) {
      const status = getReadinessStatusForWine(wine);
      if (!filterState.filterReadiness.includes(status)) return false;
    }
    // Rating min filter
    if (filterState.filterRatingMin !== null) {
      if (wine.latest_rating === null || wine.latest_rating < filterState.filterRatingMin) return false;
    }
    return true;
  });

  // Sort filtered wines
  const sorted = sortWines(filtered, filterState.sortBy);

  // Build active chips
  const chips: ActiveChip[] = [
    ...filterState.filterTypes.map(v => ({ label: v, onRemove: () => update({ filterTypes: filterState.filterTypes.filter(x => x !== v) }) })),
    ...filterState.filterProducers.map(v => ({ label: v, onRemove: () => update({ filterProducers: filterState.filterProducers.filter(x => x !== v) }) })),
    ...filterState.filterCountries.map(v => ({ label: v, onRemove: () => update({ filterCountries: filterState.filterCountries.filter(x => x !== v) }) })),
    ...filterState.filterRegions.map(v => ({ label: v, onRemove: () => update({ filterRegions: filterState.filterRegions.filter(x => x !== v) }) })),
    ...filterState.filterVintages.map(v => ({ label: String(v), onRemove: () => update({ filterVintages: filterState.filterVintages.filter(x => x !== v) }) })),
    ...filterState.filterGrapes.map(v => ({ label: v, onRemove: () => update({ filterGrapes: filterState.filterGrapes.filter(x => x !== v) }) })),
    ...filterState.filterLocations.map(v => ({ label: v, onRemove: () => update({ filterLocations: filterState.filterLocations.filter(x => x !== v) }) })),
    ...filterState.filterReadiness.map(v => ({ label: READINESS_LABELS[v], onRemove: () => update({ filterReadiness: filterState.filterReadiness.filter(x => x !== v) }) })),
    ...(filterState.filterRatingMin !== null ? [{ label: `Rating ≥ ${filterState.filterRatingMin}`, onRemove: () => update({ filterRatingMin: null }) }] : []),
    ...(filterState.search ? [{ label: `"${filterState.search}"`, onRemove: () => { update({ search: '' }); setDebouncedSearch(''); } }] : []),
  ];

  // Filter pill button style helper
  const pillStyle = (active: boolean): React.CSSProperties => ({
    padding: '8px 14px',
    backgroundColor: active ? 'var(--color-accent)' : '#F3F4F6',
    border: `1px solid ${active ? 'var(--color-accent)' : '#D1D5DB'}`,
    borderRadius: '999px',
    fontFamily: 'var(--font-label)',
    fontSize: '11px',
    fontWeight: 700,
    textTransform: 'uppercase' as const,
    letterSpacing: '0.05em',
    cursor: 'pointer',
    color: active ? '#0A0A0A' : 'var(--color-text)',
    minHeight: '44px',
    display: 'inline-flex',
    alignItems: 'center',
    gap: '4px',
  });

  if (wines.length === 0) {
    return (
      <div style={{ padding: '48px 20px', textAlign: 'center', color: 'var(--color-surface)' }}>
        <p style={{ fontFamily: 'var(--font-display)', fontWeight: 900, fontSize: '20px', marginBottom: '12px' }}>
          Your cellar is empty.
        </p>
        <a
          href="/wines/new"
          style={{
            display: 'inline-block',
            backgroundColor: 'var(--color-accent)',
            color: '#0A0A0A',
            fontFamily: 'var(--font-label)',
            fontSize: '12px',
            fontWeight: 700,
            textTransform: 'uppercase',
            letterSpacing: '0.08em',
            padding: '12px 24px',
            borderRadius: 'var(--radius-btn)',
            textDecoration: 'none',
          }}
        >
          Add Your First Wine →
        </a>
      </div>
    );
  }

  return (
    <div style={{ padding: '0 16px 32px' }}>
      {/* Search input */}
      <div style={{ marginBottom: '12px' }}>
        <label htmlFor="cellar-search" style={{ position: 'absolute', width: '1px', height: '1px', overflow: 'hidden', clip: 'rect(0,0,0,0)' }}>
          Search wines
        </label>
        <input
          id="cellar-search"
          type="search"
          placeholder="🔍 Search wines..."
          value={filterState.search}
          onChange={e => update({ search: e.target.value })}
          autoFocus
          style={{
            width: '100%',
            padding: '12px 16px',
            fontFamily: 'var(--font-body)',
            fontSize: '15px',
            border: '1px solid #D1D5DB',
            borderRadius: '4px',
            outline: 'none',
            backgroundColor: '#fff',
            color: 'var(--color-text)',
            boxSizing: 'border-box',
          }}
        />
      </div>

      {/* Filter pills row */}
      <div style={{ display: 'flex', gap: '8px', flexWrap: 'wrap', marginBottom: '12px' }}>
        {[
          { key: 'type', label: 'Type', options: allTypes, selected: filterState.filterTypes, field: 'filterTypes' as const },
          { key: 'region', label: 'Region', options: allRegions, selected: filterState.filterRegions, field: 'filterRegions' as const },
          { key: 'readiness', label: 'Readiness', options: READINESS_OPTIONS.map(s => READINESS_LABELS[s]), selected: filterState.filterReadiness.map(s => READINESS_LABELS[s]), field: 'filterReadiness' as const, readiness: true },
          { key: 'location', label: 'Location', options: allLocations, selected: filterState.filterLocations, field: 'filterLocations' as const },
          { key: 'producer', label: 'Producer', options: allProducers, selected: filterState.filterProducers, field: 'filterProducers' as const },
          { key: 'country', label: 'Country', options: allCountries, selected: filterState.filterCountries, field: 'filterCountries' as const },
          { key: 'decade', label: 'Decade', options: allVintageDecades, selected: filterState.filterVintages.map(String), field: 'filterVintages' as const },
          { key: 'grape', label: 'Grape', options: allGrapes, selected: filterState.filterGrapes, field: 'filterGrapes' as const },
        ].map(dim => (
          <button
            key={dim.key}
            onClick={() => setOpenPanel(openPanel === dim.key ? null : dim.key)}
            style={pillStyle(dim.selected.length > 0)}
            aria-expanded={openPanel === dim.key}
            aria-haspopup="dialog"
          >
            {dim.label} {dim.selected.length > 0 ? `(${dim.selected.length})` : '▾'}
          </button>
        ))}
      </div>

      {/* Filter panels (overlays) */}
      {openPanel === 'type' && (
        <FilterPanel
          title="Type"
          options={allTypes}
          selected={filterState.filterTypes}
          onToggle={v => update({ filterTypes: filterState.filterTypes.includes(v) ? filterState.filterTypes.filter(x => x !== v) : [...filterState.filterTypes, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterTypes: [] })}
        />
      )}
      {openPanel === 'region' && (
        <FilterPanel
          title="Region"
          options={allRegions}
          selected={filterState.filterRegions}
          onToggle={v => update({ filterRegions: filterState.filterRegions.includes(v) ? filterState.filterRegions.filter(x => x !== v) : [...filterState.filterRegions, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterRegions: [] })}
        />
      )}
      {openPanel === 'readiness' && (
        <FilterPanel
          title="Readiness"
          options={READINESS_OPTIONS.map(s => READINESS_LABELS[s])}
          selected={filterState.filterReadiness.map(s => READINESS_LABELS[s])}
          onToggle={label => {
            const status = READINESS_OPTIONS.find(s => READINESS_LABELS[s] === label)!;
            update({ filterReadiness: filterState.filterReadiness.includes(status) ? filterState.filterReadiness.filter(x => x !== status) : [...filterState.filterReadiness, status] });
          }}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterReadiness: [] })}
        />
      )}
      {openPanel === 'location' && (
        <FilterPanel
          title="Location"
          options={allLocations}
          selected={filterState.filterLocations}
          onToggle={v => update({ filterLocations: filterState.filterLocations.includes(v) ? filterState.filterLocations.filter(x => x !== v) : [...filterState.filterLocations, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterLocations: [] })}
        />
      )}
      {openPanel === 'producer' && (
        <FilterPanel
          title="Producer"
          options={allProducers}
          selected={filterState.filterProducers}
          onToggle={v => update({ filterProducers: filterState.filterProducers.includes(v) ? filterState.filterProducers.filter(x => x !== v) : [...filterState.filterProducers, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterProducers: [] })}
        />
      )}
      {openPanel === 'country' && (
        <FilterPanel
          title="Country"
          options={allCountries}
          selected={filterState.filterCountries}
          onToggle={v => update({ filterCountries: filterState.filterCountries.includes(v) ? filterState.filterCountries.filter(x => x !== v) : [...filterState.filterCountries, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterCountries: [] })}
        />
      )}
      {openPanel === 'decade' && (
        <FilterPanel
          title="Decade"
          options={allVintageDecades}
          selected={filterState.filterVintages.map(String)}
          onToggle={v => {
            const cur = filterState.filterVintages.map(String);
            update({ filterVintages: cur.includes(v) ? cur.filter(x => x !== v) : [...cur, v] });
          }}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterVintages: [] })}
        />
      )}
      {openPanel === 'grape' && (
        <FilterPanel
          title="Grape"
          options={allGrapes}
          selected={filterState.filterGrapes}
          onToggle={v => update({ filterGrapes: filterState.filterGrapes.includes(v) ? filterState.filterGrapes.filter(x => x !== v) : [...filterState.filterGrapes, v] })}
          onClose={() => setOpenPanel(null)}
          onClear={() => update({ filterGrapes: [] })}
        />
      )}

      {/* Active filter chips */}
      {chips.length > 0 && (
        <div style={{ marginBottom: '12px' }}>
          <FilterChips chips={chips} onClearAll={clearAll} />
        </div>
      )}

      {/* Result count + sort row */}
      <div
        style={{
          display: 'flex',
          justifyContent: 'space-between',
          alignItems: 'center',
          marginBottom: '16px',
          flexWrap: 'wrap',
          gap: '8px',
        }}
      >
        <span
          style={{
            fontFamily: 'var(--font-label)',
            fontSize: '11px',
            textTransform: 'uppercase',
            letterSpacing: '0.05em',
            color: 'var(--color-surface)',
            opacity: 0.8,
          }}
          aria-live="polite"
          aria-atomic="true"
        >
          Showing {sorted.length} of {wines.length} wines
        </span>

        <label style={{ display: 'flex', alignItems: 'center', gap: '8px' }}>
          <span
            style={{
              fontFamily: 'var(--font-label)',
              fontSize: '11px',
              textTransform: 'uppercase',
              letterSpacing: '0.05em',
              color: 'var(--color-surface)',
              opacity: 0.8,
            }}
          >
            Sort
          </span>
          <select
            value={filterState.sortBy}
            onChange={e => update({ sortBy: e.target.value as SortOption })}
            style={{
              fontFamily: 'var(--font-body)',
              fontSize: '13px',
              padding: '6px 10px',
              borderRadius: '4px',
              border: '1px solid #D1D5DB',
              backgroundColor: '#fff',
              color: 'var(--color-text)',
              cursor: 'pointer',
              minHeight: '44px',
            }}
            aria-label="Sort wines by"
          >
            <option value="drink_window">Drink Now first</option>
            <option value="newest">Newest added</option>
            <option value="oldest">Oldest added</option>
            <option value="vintage_asc">Vintage: oldest first</option>
            <option value="vintage_desc">Vintage: newest first</option>
            <option value="producer_az">Producer: A–Z</option>
            <option value="rating_desc">Rating: highest first</option>
          </select>
        </label>
      </div>

      {/* Wine cards list */}
      {sorted.length === 0 ? (
        <div style={{ padding: '32px 0', textAlign: 'center' }}>
          <p
            style={{
              fontFamily: 'var(--font-body)',
              fontSize: '15px',
              color: 'var(--color-surface)',
              marginBottom: '16px',
            }}
          >
            No wines match your filters.
          </p>
          <button
            onClick={clearAll}
            style={{
              backgroundColor: 'var(--color-accent)',
              border: 'none',
              borderRadius: 'var(--radius-btn)',
              fontFamily: 'var(--font-label)',
              fontSize: '12px',
              fontWeight: 700,
              textTransform: 'uppercase',
              letterSpacing: '0.08em',
              padding: '12px 24px',
              cursor: 'pointer',
              color: '#0A0A0A',
              minHeight: '44px',
            }}
          >
            Clear all filters
          </button>
        </div>
      ) : (
        <ul style={{ listStyle: 'none', padding: 0, margin: 0 }} aria-label="Wine collection">
          {sorted.map(wine => (
            <li key={wine.id}>
              <WineCard wine={wine} ratingSystem={ratingSystem} />
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

### D. `app/cellar/page.tsx`

Server Component. Fetches all wines once from the internal API and passes to CellarList. Also fetches rating system from settings.

```tsx
import { Suspense } from 'react';
import { CellarList } from '@/app/components/CellarList';
import type { WineWithMeta } from '@/app/components/WineCard';

async function fetchWines(): Promise<WineWithMeta[]> {
  try {
    // Internal API call — uses absolute URL on server
    const baseUrl = process.env.NEXT_PUBLIC_BASE_URL ?? 'http://localhost:3000';
    const res = await fetch(`${baseUrl}/api/wines`, {
      cache: 'no-store', // Always fresh — collection may change
    });
    if (!res.ok) return [];
    const data = await res.json();
    return data.wines ?? [];
  } catch {
    return [];
  }
}

async function fetchRatingSystem(): Promise<'5star' | '100pt'> {
  try {
    const baseUrl = process.env.NEXT_PUBLIC_BASE_URL ?? 'http://localhost:3000';
    const res = await fetch(`${baseUrl}/api/settings`, { cache: 'no-store' });
    if (!res.ok) return '5star';
    const data = await res.json();
    return data.settings?.rating_system ?? '5star';
  } catch {
    return '5star';
  }
}

export default async function CellarPage() {
  const [wines, ratingSystem] = await Promise.all([fetchWines(), fetchRatingSystem()]);

  return (
    <main
      style={{
        minHeight: '100vh',
        backgroundColor: 'var(--color-bg)',
        paddingTop: '16px',
      }}
    >
      {/* Page header */}
      <div
        style={{
          display: 'flex',
          justifyContent: 'space-between',
          alignItems: 'center',
          padding: '0 16px 16px',
        }}
      >
        <h1
          style={{
            margin: 0,
            fontFamily: 'var(--font-display)',
            fontWeight: 900,
            fontSize: '24px',
            color: 'var(--color-surface)',
            textTransform: 'uppercase',
            letterSpacing: '0.04em',
          }}
        >
          My Cellar
        </h1>
        <a
          href="/wines/new"
          style={{
            backgroundColor: 'var(--color-accent)',
            color: '#0A0A0A',
            fontFamily: 'var(--font-label)',
            fontSize: '12px',
            fontWeight: 700,
            textTransform: 'uppercase',
            letterSpacing: '0.08em',
            padding: '10px 16px',
            borderRadius: 'var(--radius-btn)',
            textDecoration: 'none',
            whiteSpace: 'nowrap',
            minHeight: '44px',
            display: 'inline-flex',
            alignItems: 'center',
          }}
        >
          + Add Wine
        </a>
      </div>

      {/* CellarList needs Suspense for useSearchParams */}
      <Suspense fallback={
        <div style={{ padding: '32px', textAlign: 'center', color: 'var(--color-surface)', opacity: 0.6 }}>
          Loading collection...
        </div>
      }>
        <CellarList wines={wines} ratingSystem={ratingSystem} />
      </Suspense>
    </main>
  );
}
```
  </action>
  <verify>
```bash
# CellarList Client Component exists with key markers
grep -n "'use client'" app/components/CellarList.tsx && echo "CellarList is client component OK"
grep -n 'wineapp_cellar_filter_state' app/components/CellarList.tsx && echo "sessionStorage key OK"
grep -n 'getReadinessBadge' app/components/CellarList.tsx && echo "CellarList uses readiness utility OK"
grep -n 'export function CellarList' app/components/CellarList.tsx && echo "CellarList export OK"

# Filter chips
grep -n 'export function FilterChips' app/components/FilterChips.tsx && echo "FilterChips export OK"

# Filter panel
grep -n 'export function FilterPanel' app/components/FilterPanel.tsx && echo "FilterPanel export OK"

# Cellar page is Server Component (no 'use client')
grep -n "'use client'" app/cellar/page.tsx && echo "WARNING: cellar page.tsx should be server component" || echo "cellar page.tsx is server component OK"
grep -n 'CellarList' app/cellar/page.tsx && echo "cellar page renders CellarList OK"
grep -n 'api/wines' app/cellar/page.tsx && echo "cellar page fetches from /api/wines OK"

# No X-Frame-Options in any page
grep -rn 'X-Frame-Options\|frame-ancestors' app/cellar/ app/components/ 2>/dev/null && echo "WARNING: frame-blocking header found" || echo "No frame-blocking headers in pages OK"

# WineCard and ReadinessBadge
grep -n 'export function WineCard' app/components/WineCard.tsx && echo "WineCard OK"
grep -n 'export function ReadinessBadge' app/components/ReadinessBadge.tsx && echo "ReadinessBadge OK"
```
  </verify>
  <done>
`app/cellar/page.tsx` is a Server Component that fetches all wines from `/api/wines` and rating system from `/api/settings`, then renders `<CellarList wines={wines} ratingSystem={ratingSystem} />` inside a `<Suspense>` boundary. `app/components/CellarList.tsx` is a Client Component implementing: debounced search (200ms), 8 filter dimensions with OR-within/AND-across logic, 7 sort options, sessionStorage persistence to key `wineapp_cellar_filter_state`, URL param pre-population from dashboard links, empty state, and "No wines match your filters" state. `app/components/FilterPanel.tsx` renders an overlay bottom-sheet panel with checkboxes for a single dimension. `app/components/FilterChips.tsx` renders dismissible chips for all active filters with a "Clear all" button. `app/components/WineCard.tsx` renders each wine with a `ReadinessBadge`, location (amber if unknown), latest rating, and a link to `/wines/[id]`. `app/components/ReadinessBadge.tsx` renders a colored pill for all 6 readiness states.
  </done>
</task>

</tasks>

<verification>
After both tasks complete, run the following checks:

```bash
# 1. All required files exist
for f in \
  app/cellar/page.tsx \
  app/components/CellarList.tsx \
  app/components/FilterPanel.tsx \
  app/components/FilterChips.tsx \
  app/components/WineCard.tsx \
  app/components/ReadinessBadge.tsx \
  app/globals.css; do
  test -f "$f" && echo "✓ $f" || echo "✗ MISSING: $f"
done

# 2. CellarList has required F3 implementation markers
grep -q 'wineapp_cellar_filter_state' app/components/CellarList.tsx && echo "✓ sessionStorage key present" || echo "✗ MISSING sessionStorage key"
grep -q 'getReadinessBadge' app/components/CellarList.tsx && echo "✓ readiness filter uses getReadinessBadge" || echo "✗ MISSING getReadinessBadge in CellarList"
grep -q 'debounce\|setTimeout' app/components/CellarList.tsx && echo "✓ debounce present" || echo "✗ MISSING debounce"
grep -q "'drink_window'\|'newest'\|'oldest'\|'vintage_asc'\|'vintage_desc'\|'producer_az'\|'rating_desc'" app/components/CellarList.tsx && echo "✓ sort options present" || echo "✗ MISSING sort options"

# 3. ReadinessBadge covers all status labels
for label in "Drink Now" "Approaching Peak" "Hold" "Past Window" "No Window Set" "Cellar Empty"; do
  grep -q "$label" app/components/ReadinessBadge.tsx app/components/CellarList.tsx 2>/dev/null && echo "✓ badge label: $label" || echo "? badge label not in ReadinessBadge (may be from getReadinessBadge): $label"
done

# 4. Cellar page is a Server Component (no 'use client')
grep -q "'use client'" app/cellar/page.tsx && echo "✗ WARNING: cellar page.tsx has 'use client' — should be Server Component" || echo "✓ cellar page.tsx is Server Component"

# 5. No frame-blocking headers anywhere
grep -rn 'X-Frame-Options\|frame-ancestors' app/ 2>/dev/null | grep -v node_modules && echo "✗ WARNING: frame-blocking header found" || echo "✓ No frame-blocking headers"

# 6. Integration contract: readiness utility exists from wave 2
grep -q 'getReadinessBadge' lib/utils/readiness.ts && echo "✓ Wave 2 readiness utility present" || echo "✗ Wave 2 readiness utility missing — run plan 02 first"

# 7. globals.css has TechSur tokens
grep -q 'color-accent.*#FBCA5C\|--color-accent' app/globals.css && echo "✓ gold accent token present" || echo "✗ MISSING color-accent token"
```
</verification>

<success_criteria>
Wave 3b (Cellar + Filter) is complete when:
- `/cellar` loads all wines server-side via `GET /api/wines` and renders wine cards
- `CellarList` Client Component: search debounces at 200ms, updates visible list client-side
- All 8 filter dimensions (type, producer, country, region, decade/vintage, grape, location, readiness) are functional with OR-within/AND-across logic
- Readiness filter uses `getReadinessBadge()` from `lib/utils/readiness.ts` (wave 2 utility) — not hardcoded
- Active filters appear as dismissible chips; clicking × removes that filter; "Clear all" resets everything
- 7 sort options work correctly; "Drink Now first" is default
- Filter + sort state persists to `sessionStorage` key `wineapp_cellar_filter_state` on every change
- Returning to `/cellar` restores filter state; malformed state resets silently to default
- URL params (`?readiness=drink-now`, `?type=Red`, etc.) are parsed on mount to support dashboard pre-filtered links
- Each `WineCard` shows: readiness badge (via `ReadinessBadge` component using `getReadinessBadge()`), wine name (Montserrat 900), producer, vintage·type·size·qty, location (amber if unknown), latest rating, drinking window years
- "Cellar Empty" badge shown on cards where quantity=0
- "Location Unknown" shown in amber when `storage_location_id=null`
- Empty collection state: "Your cellar is empty. Add your first wine →"
- Empty filter results state: "No wines match your filters." + "Clear all filters" button
- No `X-Frame-Options` or CSP `frame-ancestors` headers in any page or component
- All tap/click targets ≥ 44×44px (WCAG 2.1 AA)
- Works at 375px minimum viewport without horizontal scroll (NFR-1)
- TechSur brand tokens applied: Gold `#FBCA5C` accent, Bone `#FAFAF7` card surface, Black `#0A0A0A` background, Montserrat 900 display, Open Sans body, JetBrains Mono uppercase labels, 2px border-radius buttons
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/04-SUMMARY.md` with:
- Files created
- Key implementation decisions (e.g., how URL param pre-population works, sessionStorage error handling)
- Any deviations from the UX mockup spec
- Confirmation that readiness filter uses wave 2's `getReadinessBadge()` utility
</output>
