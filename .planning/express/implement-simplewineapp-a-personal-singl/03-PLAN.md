---
phase: implement-simplewineapp-a-personal-singl
plan: 03
type: execute
wave: 3
depends_on: [1, 2]
files_modified:
  - app/layout.tsx
  - app/globals.css
  - app/components/Nav.tsx
  - app/components/ReadinessBadge.tsx
  - app/page.tsx
  - app/locations/page.tsx
autonomous: true

features:
  implements: ["F2", "F6"]
  depends_on: ["F0", "F1", "F2", "F4", "F5", "F6"]
  enables: ["F0", "F1", "F3", "F4", "F5"]

must_haves:
  truths:
    - "GET / returns 200 and renders dashboard with stat cards, Drink Now shelf, and breakdowns"
    - "GET /locations returns 200 and renders the storage locations manager (list, add, rename, delete)"
    - "All 4 nav links (Dashboard, My Cellar, Add Wine, Locations) point only to real, implemented routes"
    - "TechSur brand tokens applied: #0A0A0A background, #FAFAF7 surface, #FBCA5C accent ≤10%, Montserrat 900 display, Open Sans body, JetBrains Mono uppercase labels, 2px radius buttons"
    - "375px mobile viewport renders without horizontal scroll; tap targets ≥ 44×44px"
    - "No X-Frame-Options DENY or CSP frame-ancestors headers emitted"
    - "Empty collection shows onboarding prompt with 'Add Your First Wine →' CTA"
    - "Location Unknown warning banner shown when any wines have storage_location_id = NULL"
    - "Drink Now shelf is horizontally scrollable on mobile; each card shows wine name, producer, vintage, location"
    - "Locations page create/rename/delete all call correct API routes; duplicate name shows inline error"
  artifacts:
    - path: "app/layout.tsx"
      provides: "Root layout with TechSur CSS tokens, Google Fonts, Nav component, and no frame-blocking headers"
      min_lines: 40
    - path: "app/globals.css"
      provides: "CSS custom properties for all design tokens, badge colors, typography, and global resets"
      contains: "--color-bg"
    - path: "app/components/Nav.tsx"
      provides: "Responsive navigation — hamburger at 375px, sidebar at ≥1024px — with 4 nav links to real routes"
      exports: ["Nav"]
    - path: "app/components/ReadinessBadge.tsx"
      provides: "Reusable ReadinessBadge component consuming getReadinessBadge() result"
      exports: ["ReadinessBadge"]
    - path: "app/page.tsx"
      provides: "Dashboard Server Component: stats, Drink Now shelf, breakdowns, recent activity, empty state"
      exports: ["default"]
    - path: "app/locations/page.tsx"
      provides: "Storage Locations manager Client Component: list, add, rename, delete, onboarding empty state"
      exports: ["default"]
  key_links:
    - from: "app/page.tsx"
      to: "/api/dashboard"
      via: "fetch('/api/dashboard') in Server Component"
      pattern: "api/dashboard"
    - from: "app/locations/page.tsx"
      to: "/api/locations"
      via: "fetch on load + POST/PUT/DELETE on user action"
      pattern: "api/locations"
    - from: "app/components/ReadinessBadge.tsx"
      to: "lib/utils/readiness.ts"
      via: "import { getReadinessBadge } from '@/lib/utils/readiness'"
      pattern: "getReadinessBadge"
    - from: "app/layout.tsx"
      to: "app/components/Nav.tsx"
      via: "import Nav and render in layout body"
      pattern: "<Nav"

integration_contracts:
  requires:
    - from_plan: "01"
      artifact: "db/001_initial_schema.sql"
      exports: ["wines table", "storage_locations table", "bottle_events table", "tasting_notes table", "app_settings table"]
      verify: "grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS storage_locations' db/001_initial_schema.sql && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/dashboard/route.ts"
      exports: ["GET"]
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/dashboard/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/locations/route.ts"
      exports: ["GET", "POST"]
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/locations/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/locations/[id]/route.ts"
      exports: ["PUT", "DELETE"]
      verify: "grep -n 'export.*PUT\\|export.*DELETE' 'app/api/locations/[id]/route.ts' && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "lib/utils/readiness.ts"
      exports: ["getReadinessBadge", "ReadinessBadge", "ReadinessStatus"]
      verify: "grep -n 'getReadinessBadge' lib/utils/readiness.ts && echo CONTRACT_OK"
  provides:
    - artifact: "app/layout.tsx"
      exports: ["RootLayout (default export)"]
      shape: "Server Component wrapping all pages; includes <Nav />, Google Fonts link tags, CSS token variables, no X-Frame-Options"
      verify: "grep -n 'export default' app/layout.tsx && grep -n 'Nav' app/layout.tsx && echo CONTRACT_OK"
    - artifact: "app/globals.css"
      exports: ["CSS custom properties for all design tokens"]
      shape: "--color-bg: #0A0A0A; --color-surface: #FAFAF7; --color-accent: #FBCA5C; badge color tokens; font variables"
      verify: "grep -n 'color-bg\\|color-surface\\|color-accent' app/globals.css && echo CONTRACT_OK"
    - artifact: "app/components/Nav.tsx"
      exports: ["Nav"]
      shape: "Client Component; 4 links: / /cellar /wines/new /locations; hamburger at 375px, sidebar at >=1024px"
      verify: "grep -n 'export.*Nav\\|export default\\|export function Nav' app/components/Nav.tsx && echo CONTRACT_OK"
    - artifact: "app/components/ReadinessBadge.tsx"
      exports: ["ReadinessBadge"]
      shape: "React component accepting startYear/endYear props; renders color-coded pill badge using CSS token colorToken"
      verify: "grep -n 'export.*ReadinessBadge\\|export function ReadinessBadge\\|export default' app/components/ReadinessBadge.tsx && echo CONTRACT_OK"
    - artifact: "app/page.tsx"
      exports: ["default (DashboardPage Server Component)"]
      shape: "Fetches /api/dashboard; renders StatCards, DrinkNowShelf, BreakdownSection, RecentActivity; empty state when total_bottles=0"
      verify: "grep -n 'export default' app/page.tsx && grep -n 'api/dashboard' app/page.tsx && echo CONTRACT_OK"
    - artifact: "app/locations/page.tsx"
      exports: ["default (LocationsPage Client Component)"]
      shape: "Client Component; fetches /api/locations on mount; renders location list with wine counts; inline add/rename/delete UI"
      verify: "grep -n 'export default' app/locations/page.tsx && grep -n 'api/locations' app/locations/page.tsx && echo CONTRACT_OK"
---

<objective>
Build the foundation layout with TechSur brand tokens and two complete App Router pages: Dashboard (`/`, F6) and Storage Locations (`/locations`, F2).

Purpose: The layout establishes brand identity tokens, shared navigation, and Google Fonts for all subsequent pages. The Dashboard is the default landing page — the first thing every user sees. The Locations page completes F2 by enabling create/rename/delete of storage locations used by wine CRUD forms.

Output:
- `app/layout.tsx` — Root layout: TechSur CSS tokens, Google Fonts (Montserrat/Open Sans/JetBrains Mono), Nav component, no frame-blocking headers
- `app/globals.css` — CSS custom properties for all design tokens, badge colors, global resets, mobile-first base styles
- `app/components/Nav.tsx` — Responsive nav component (hamburger on mobile, sidebar on desktop) with 4 links to real routes
- `app/components/ReadinessBadge.tsx` — Reusable badge component for F5 readiness status
- `app/page.tsx` — Dashboard Server Component (F6): all stat cards, Drink Now shelf, type/region/decade breakdowns, recently added/consumed, highest rated, empty state
- `app/locations/page.tsx` — Storage Locations Client Component (F2): list with wine counts, inline add/rename/delete, empty state onboarding
</objective>

<feature_dependencies>
Implements: F2: Storage Locations management page (/locations) with create/rename/delete and Location Unknown warning; F6: Collection Dashboard (/) with all summary stats, Drink Now shelf, breakdowns, recent activity, highest rated, empty state
Depends on: F0/F1/F2/F4/F5/F6 API routes from wave 2 (GET /api/dashboard, GET/POST/PUT/DELETE /api/locations); getReadinessBadge() utility from wave 2
Enables: F0 (WineForm needs Nav and layout); F1 (wine detail page needs ReadinessBadge and Nav); F3 (cellar list needs Nav, layout, and ReadinessBadge); F4 (tasting notes page needs Nav and layout); F5 (ReadinessBadge used on all wine cards and detail pages)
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
  <name>Task 1: Foundation layout, CSS tokens, Nav, and ReadinessBadge</name>
  <files>
    app/layout.tsx
    app/globals.css
    app/components/Nav.tsx
    app/components/ReadinessBadge.tsx
  </files>
  <action>
Create the root layout and all shared components. These files are consumed by every page in wave 3.

---

### A. `app/globals.css`

Full TechSur design system tokens. This file is imported in `app/layout.tsx` and applies globally.

```css
/* =========================================================
   SimpleWineApp — Global CSS / TechSur Brand Tokens
   ========================================================= */

/* Custom Properties */
:root {
  /* Background / surface */
  --color-bg:       #0A0A0A;   /* Page chrome, nav */
  --color-surface:  #FAFAF7;   /* Card / form surface (Bone) */
  --color-accent:   #FBCA5C;   /* Gold — CTAs, active states (≤10% of any view) */

  /* Text */
  --color-text:     #1A1A1A;   /* Body text on Bone surface */
  --color-text-inv: #FAFAF7;   /* Text on dark background */
  --color-text-muted: #6B7280; /* Muted / secondary text */

  /* Readiness badge colors */
  --badge-drink-now:    #22C55E;
  --badge-approaching:  #F59E0B;
  --badge-hold:         #3B82F6;
  --badge-past:         #EF4444;
  --badge-neutral:      #9CA3AF;
  --badge-empty:        #6B7280;

  /* Border / structure */
  --radius-btn:     2px;
  --radius-card:    4px;
  --border-color:   #E5E7EB;

  /* Typography */
  --font-display:   'Montserrat', sans-serif;
  --font-body:      'Open Sans', sans-serif;
  --font-label:     'JetBrains Mono', monospace;
}

/* Global reset */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html, body {
  min-height: 100%;
  background-color: var(--color-bg);
  color: var(--color-text-inv);
  font-family: var(--font-body);
  font-size: 16px;
  line-height: 1.5;
  -webkit-text-size-adjust: 100%;
}

/* Typography utilities */
.font-display {
  font-family: var(--font-display);
  font-weight: 900;
}
.font-label {
  font-family: var(--font-label);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 0.75rem;
}

/* Surface / card */
.surface {
  background-color: var(--color-surface);
  color: var(--color-text);
  border-radius: var(--radius-card);
}

/* Primary button — Gold accent, 2px radius, uppercase */
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.625rem 1.25rem;
  background-color: var(--color-accent);
  color: var(--color-bg);
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border-radius: var(--radius-btn);
  border: none;
  cursor: pointer;
  text-decoration: none;
  min-height: 44px; /* WCAG tap target */
  min-width: 44px;
  transition: opacity 0.15s;
}
.btn-primary:hover { opacity: 0.88; }
.btn-primary:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Secondary button */
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.625rem 1.25rem;
  background-color: transparent;
  color: var(--color-text-inv);
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border-radius: var(--radius-btn);
  border: 1px solid var(--color-text-inv);
  cursor: pointer;
  text-decoration: none;
  min-height: 44px;
  min-width: 44px;
  transition: background-color 0.15s;
}
.btn-secondary:hover { background-color: rgba(250, 250, 247, 0.08); }

/* Danger button */
.btn-danger {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.625rem 1.25rem;
  background-color: #EF4444;
  color: #fff;
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border-radius: var(--radius-btn);
  border: none;
  cursor: pointer;
  min-height: 44px;
  min-width: 44px;
  transition: opacity 0.15s;
}
.btn-danger:hover { opacity: 0.88; }

/* Inline text button */
.btn-text {
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-accent);
  font-family: var(--font-body);
  font-size: 0.875rem;
  padding: 0.25rem 0;
  text-decoration: underline;
  min-height: 44px;
}

/* Section label (JetBrains Mono, uppercase) */
.section-label {
  font-family: var(--font-label);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.7rem;
  color: var(--color-text-muted);
  margin-bottom: 0.75rem;
}

/* Warning / info banner */
.banner-warning {
  background-color: rgba(245, 158, 11, 0.15);
  border-left: 3px solid var(--badge-approaching);
  padding: 0.75rem 1rem;
  color: var(--color-text-inv);
  font-size: 0.875rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.banner-warning a {
  color: var(--color-accent);
  font-weight: 600;
  text-decoration: none;
}
.banner-warning a:hover { text-decoration: underline; }

/* Horizontal scroll container (Drink Now shelf) */
.scroll-x {
  display: flex;
  gap: 0.75rem;
  overflow-x: auto;
  padding-bottom: 0.5rem;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: thin;
  scrollbar-color: var(--color-accent) transparent;
}
.scroll-x::-webkit-scrollbar { height: 4px; }
.scroll-x::-webkit-scrollbar-thumb { background: var(--color-accent); border-radius: 2px; }

/* Stat card */
.stat-card {
  background-color: var(--color-surface);
  color: var(--color-text);
  border-radius: var(--radius-card);
  padding: 1rem;
  text-align: center;
  text-decoration: none;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
  min-width: 80px;
  transition: box-shadow 0.15s;
}
.stat-card:hover { box-shadow: 0 0 0 2px var(--color-accent); }
.stat-card .stat-number {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 1.75rem;
  line-height: 1;
  color: var(--color-text);
}
.stat-card .stat-label {
  font-family: var(--font-label);
  text-transform: uppercase;
  font-size: 0.6rem;
  letter-spacing: 0.08em;
  color: var(--color-text-muted);
}

/* Wine card (Drink Now shelf / general) */
.wine-card {
  background-color: var(--color-surface);
  color: var(--color-text);
  border-radius: var(--radius-card);
  padding: 0.875rem;
  text-decoration: none;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  transition: box-shadow 0.15s, transform 0.1s;
}
.wine-card:hover { box-shadow: 0 0 0 2px var(--color-accent); }
.wine-card:active { transform: scale(0.98); }
.wine-card .wine-name {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 0.95rem;
  color: var(--color-text);
}
.wine-card .wine-meta {
  font-size: 0.8rem;
  color: var(--color-text-muted);
}
.wine-card .wine-location {
  font-size: 0.8rem;
  color: var(--color-text);
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

/* Breakdown table row */
.breakdown-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 0;
  border-bottom: 1px solid var(--border-color);
  text-decoration: none;
  color: var(--color-text);
  font-size: 0.875rem;
  transition: background-color 0.1s;
}
.breakdown-row:hover { background-color: rgba(251, 202, 92, 0.06); }
.breakdown-row .breakdown-label { flex: 1; }
.breakdown-row .breakdown-count {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 0.875rem;
}

/* Recent activity row */
.activity-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.4rem 0;
  border-bottom: 1px solid var(--border-color);
  text-decoration: none;
  color: var(--color-text);
  font-size: 0.875rem;
}
.activity-row:hover { background-color: rgba(251, 202, 92, 0.06); }
.activity-row .activity-date {
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

/* Empty state */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  padding: 3rem 1rem;
  text-align: center;
}
.empty-state .empty-title {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 1.25rem;
  color: var(--color-text-inv);
}
.empty-state .empty-body {
  color: var(--color-text-muted);
  font-size: 0.875rem;
  max-width: 300px;
}

/* Form field */
.field-group {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
.field-label {
  font-family: var(--font-label);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--color-text-muted);
}
.field-input {
  background-color: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(250, 250, 247, 0.2);
  border-radius: 2px;
  color: var(--color-text-inv);
  font-family: var(--font-body);
  font-size: 0.9rem;
  padding: 0.5rem 0.75rem;
  min-height: 44px;
  outline: none;
  width: 100%;
}
.field-input:focus {
  border-color: var(--color-accent);
  box-shadow: 0 0 0 1px var(--color-accent);
}
.field-error {
  font-size: 0.75rem;
  color: var(--badge-past);
}

/* Location list item */
.location-item {
  background-color: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 0.875rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--color-text);
}
.location-item .location-name {
  flex: 1;
  font-weight: 600;
  font-size: 0.9rem;
}
.location-item .location-count {
  font-family: var(--font-label);
  font-size: 0.7rem;
  color: var(--color-text-muted);
}

/* Inline edit input (rename) */
.inline-input {
  background-color: #fff;
  border: 1px solid var(--color-accent);
  border-radius: 2px;
  color: var(--color-text);
  font-family: var(--font-body);
  font-size: 0.9rem;
  padding: 0.4rem 0.75rem;
  min-height: 40px;
  outline: none;
  flex: 1;
}
.inline-input:focus { box-shadow: 0 0 0 1px var(--color-accent); }

/* Nav sidebar (desktop ≥1024px) */
@media (min-width: 1024px) {
  .app-shell {
    display: grid;
    grid-template-columns: 220px 1fr;
    min-height: 100vh;
  }
  .nav-mobile { display: none; }
  .nav-sidebar { display: flex; }
  .main-content { padding: 2rem; }
}
@media (max-width: 1023px) {
  .nav-sidebar { display: none; }
  .nav-mobile { display: flex; }
  .main-content { padding: 1rem; }
}

/* Dialog / Modal overlay */
.dialog-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  padding: 1rem;
}
.dialog-box {
  background-color: var(--color-surface);
  color: var(--color-text);
  border-radius: var(--radius-card);
  padding: 1.5rem;
  width: 100%;
  max-width: 420px;
}
.dialog-title {
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 1rem;
  margin-bottom: 0.75rem;
}
.dialog-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  margin-top: 1.25rem;
}

/* Skip to main content (a11y) */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--color-accent);
  color: var(--color-bg);
  padding: 0.5rem 1rem;
  z-index: 200;
  font-weight: 700;
  text-decoration: none;
}
.skip-link:focus { top: 0; }
```

---

### B. `app/layout.tsx`

Root layout — Server Component. Loads Google Fonts via `<link>` (no next/font to avoid config complexity), imports globals.css, renders Nav.

**CRITICAL:** Do NOT set `X-Frame-Options` header here or anywhere in the layout. Do NOT use `next/headers` to set frame-blocking headers.

```tsx
import type { Metadata } from 'next';
import './globals.css';
import { Nav } from './components/Nav';

export const metadata: Metadata = {
  title: 'SimpleWineApp',
  description: 'Personal wine cellar manager',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <head>
        {/* Google Fonts — Montserrat 900, Open Sans 400/600/700, JetBrains Mono 400 */}
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="anonymous" />
        <link
          href="https://fonts.googleapis.com/css2?family=Montserrat:wght@900&family=Open+Sans:wght@400;600;700&family=JetBrains+Mono:wght@400&display=swap"
          rel="stylesheet"
        />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
      </head>
      <body>
        <a href="#main-content" className="skip-link">Skip to main content</a>
        <div className="app-shell">
          <Nav />
          <main id="main-content" className="main-content">
            {children}
          </main>
        </div>
      </body>
    </html>
  );
}
```

---

### C. `app/components/Nav.tsx`

Client Component — handles hamburger state. 4 nav links pointing ONLY to real routes: `/`, `/cellar`, `/wines/new`, `/locations`.

```tsx
'use client';
import { useState } from 'react';
import Link from 'next/link';
import { usePathname } from 'next/navigation';

const NAV_LINKS = [
  { href: '/',           label: 'Dashboard' },
  { href: '/cellar',     label: 'My Cellar' },
  { href: '/wines/new',  label: 'Add Wine' },
  { href: '/locations',  label: 'Locations' },
];

export function Nav() {
  const [open, setOpen] = useState(false);
  const pathname = usePathname();

  return (
    <>
      {/* Mobile nav header */}
      <header
        className="nav-mobile"
        style={{
          background: 'var(--color-bg)',
          borderBottom: '1px solid rgba(250,250,247,0.1)',
          padding: '0 1rem',
          height: '56px',
          alignItems: 'center',
          justifyContent: 'space-between',
          position: 'sticky',
          top: 0,
          zIndex: 50,
        }}
      >
        <span
          style={{
            fontFamily: 'var(--font-display)',
            fontWeight: 900,
            fontSize: '1rem',
            color: 'var(--color-text-inv)',
            letterSpacing: '-0.01em',
          }}
        >
          SIMPLE WINE APP
        </span>
        <div style={{ display: 'flex', alignItems: 'center', gap: '0.75rem' }}>
          <Link href="/wines/new" className="btn-primary" style={{ padding: '0.375rem 0.75rem', fontSize: '0.75rem', minHeight: '36px' }}>
            + Add Wine
          </Link>
          <button
            aria-label={open ? 'Close navigation menu' : 'Open navigation menu'}
            aria-expanded={open}
            onClick={() => setOpen(!open)}
            style={{
              background: 'none',
              border: '1px solid rgba(250,250,247,0.3)',
              borderRadius: '2px',
              color: 'var(--color-text-inv)',
              cursor: 'pointer',
              padding: '0.375rem 0.625rem',
              fontSize: '1.25rem',
              minHeight: '44px',
              minWidth: '44px',
              display: 'flex',
              alignItems: 'center',
              justifyContent: 'center',
            }}
          >
            {open ? '✕' : '☰'}
          </button>
        </div>
      </header>

      {/* Mobile dropdown nav */}
      {open && (
        <nav
          aria-label="Main navigation"
          style={{
            background: 'var(--color-bg)',
            borderBottom: '1px solid rgba(250,250,247,0.1)',
            position: 'sticky',
            top: '56px',
            zIndex: 49,
          }}
        >
          <ul style={{ listStyle: 'none', padding: '0.5rem 0' }}>
            {NAV_LINKS.map(({ href, label }) => {
              const isActive = pathname === href;
              return (
                <li key={href}>
                  <Link
                    href={href}
                    onClick={() => setOpen(false)}
                    style={{
                      display: 'block',
                      padding: '0.875rem 1rem',
                      color: isActive ? 'var(--color-accent)' : 'var(--color-text-inv)',
                      textDecoration: 'none',
                      fontFamily: 'var(--font-body)',
                      fontWeight: isActive ? 700 : 400,
                      fontSize: '0.95rem',
                      borderLeft: isActive ? '3px solid var(--color-accent)' : '3px solid transparent',
                    }}
                    aria-current={isActive ? 'page' : undefined}
                  >
                    {label}
                  </Link>
                </li>
              );
            })}
          </ul>
        </nav>
      )}

      {/* Desktop sidebar */}
      <aside
        className="nav-sidebar"
        style={{
          background: 'var(--color-bg)',
          borderRight: '1px solid rgba(250,250,247,0.1)',
          flexDirection: 'column',
          padding: '1.5rem 0',
          position: 'sticky',
          top: 0,
          height: '100vh',
          overflowY: 'auto',
        }}
      >
        <div style={{ padding: '0 1.25rem 1.5rem' }}>
          <span
            style={{
              fontFamily: 'var(--font-display)',
              fontWeight: 900,
              fontSize: '0.95rem',
              color: 'var(--color-text-inv)',
              letterSpacing: '-0.01em',
            }}
          >
            SIMPLE WINE APP
          </span>
        </div>

        <nav aria-label="Main navigation" style={{ flex: 1 }}>
          <ul style={{ listStyle: 'none' }}>
            {NAV_LINKS.map(({ href, label }) => {
              const isActive = pathname === href;
              return (
                <li key={href}>
                  <Link
                    href={href}
                    style={{
                      display: 'block',
                      padding: '0.75rem 1.25rem',
                      color: isActive ? 'var(--color-accent)' : 'var(--color-text-inv)',
                      textDecoration: 'none',
                      fontFamily: 'var(--font-body)',
                      fontWeight: isActive ? 700 : 400,
                      fontSize: '0.9rem',
                      borderLeft: isActive ? '3px solid var(--color-accent)' : '3px solid transparent',
                      transition: 'background-color 0.1s',
                    }}
                    aria-current={isActive ? 'page' : undefined}
                  >
                    {label}
                  </Link>
                </li>
              );
            })}
          </ul>
        </nav>

        <div style={{ padding: '1.25rem', borderTop: '1px solid rgba(250,250,247,0.1)' }}>
          <Link href="/wines/new" className="btn-primary" style={{ width: '100%', fontSize: '0.8rem' }}>
            + Add Wine
          </Link>
        </div>
      </aside>
    </>
  );
}
```

---

### D. `app/components/ReadinessBadge.tsx`

Reusable badge. Accepts raw `startYear` / `endYear` props, computes badge on the fly using the shared utility.

```tsx
import { getReadinessBadge } from '@/lib/utils/readiness';

interface ReadinessBadgeProps {
  startYear: number | null;
  endYear: number | null;
  quantity?: number;
  style?: React.CSSProperties;
}

export function ReadinessBadge({ startYear, endYear, quantity, style }: ReadinessBadgeProps) {
  // Cellar Empty takes precedence over readiness window
  if (quantity !== undefined && quantity === 0) {
    return (
      <span
        style={{
          display: 'inline-flex',
          alignItems: 'center',
          gap: '0.3rem',
          background: 'var(--badge-empty)',
          color: '#fff',
          fontFamily: 'var(--font-label)',
          fontSize: '0.65rem',
          fontWeight: 700,
          textTransform: 'uppercase',
          letterSpacing: '0.08em',
          padding: '0.2rem 0.6rem',
          borderRadius: '999px',
          ...style,
        }}
      >
        ⬤ CELLAR EMPTY
      </span>
    );
  }

  const badge = getReadinessBadge(startYear, endYear);

  return (
    <span
      style={{
        display: 'inline-flex',
        alignItems: 'center',
        gap: '0.3rem',
        background: `var(${badge.colorToken})`,
        color: '#fff',
        fontFamily: 'var(--font-label)',
        fontSize: '0.65rem',
        fontWeight: 700,
        textTransform: 'uppercase',
        letterSpacing: '0.08em',
        padding: '0.2rem 0.6rem',
        borderRadius: '999px',
        ...style,
      }}
    >
      ● {badge.label}
    </span>
  );
}
```
  </action>
  <verify>
```bash
# Foundation files exist
test -f app/globals.css && echo "globals.css OK"
test -f app/layout.tsx && echo "layout.tsx OK"
test -f app/components/Nav.tsx && echo "Nav.tsx OK"
test -f app/components/ReadinessBadge.tsx && echo "ReadinessBadge.tsx OK"

# Token verification
grep -n 'color-bg.*#0A0A0A\|#0A0A0A' app/globals.css && echo "bg token OK"
grep -n 'color-surface.*#FAFAF7\|#FAFAF7' app/globals.css && echo "surface token OK"
grep -n 'color-accent.*#FBCA5C\|#FBCA5C' app/globals.css && echo "accent token OK"
grep -n 'badge-drink-now.*#22C55E\|#22C55E' app/globals.css && echo "drink-now badge OK"
grep -n 'badge-approaching.*#F59E0B\|#F59E0B' app/globals.css && echo "approaching badge OK"
grep -n 'badge-hold.*#3B82F6\|#3B82F6' app/globals.css && echo "hold badge OK"
grep -n 'badge-past.*#EF4444\|#EF4444' app/globals.css && echo "past badge OK"
grep -n 'radius-btn.*2px\|2px' app/globals.css && echo "2px radius OK"
grep -n 'Montserrat\|JetBrains Mono\|Open Sans' app/globals.css && echo "fonts OK"

# Layout: no frame-blocking headers
grep -n 'X-Frame-Options\|frame-ancestors' app/layout.tsx && echo "WARNING: frame-blocking header" || echo "No frame-blocking headers OK"

# Nav: 4 real links only — no dead links
grep -n '"/cellar"\|"/wines/new"\|"/locations"\|href="/"' app/components/Nav.tsx && echo "Nav links OK"
grep -n 'href="/wines"\|href="/settings"' app/components/Nav.tsx && echo "WARNING: dead links found" || echo "No dead nav links OK"

# ReadinessBadge imports getReadinessBadge
grep -n 'getReadinessBadge' app/components/ReadinessBadge.tsx && echo "ReadinessBadge imports utility OK"

# Nav exports
grep -n 'export function Nav\|export.*Nav' app/components/Nav.tsx && echo "Nav export OK"
grep -n 'export function ReadinessBadge\|export.*ReadinessBadge' app/components/ReadinessBadge.tsx && echo "ReadinessBadge export OK"
```
  </verify>
  <done>
`app/globals.css` exists with all required CSS custom property tokens: `--color-bg: #0A0A0A`, `--color-surface: #FAFAF7`, `--color-accent: #FBCA5C`, all badge colors, `--radius-btn: 2px`, Montserrat/Open Sans/JetBrains Mono referenced, `--font-label` uppercase label style. `app/layout.tsx` imports globals.css, loads Google Fonts, renders Nav component, and emits NO X-Frame-Options or CSP frame-ancestors headers. `app/components/Nav.tsx` exports `Nav` with 4 nav links pointing only to `/`, `/cellar`, `/wines/new`, and `/locations` — no dead links. `app/components/ReadinessBadge.tsx` exports `ReadinessBadge` importing `getReadinessBadge` from `@/lib/utils/readiness`.
  </done>
</task>

<feature_dependencies>
Implements: F5 (ReadinessBadge component used on all wine cards and detail pages), F6 (layout, Nav, and token system consumed by Dashboard)
Depends on: lib/utils/readiness.ts (getReadinessBadge) from wave 2
Enables: F0 (WineForm pages need Nav and layout); F2 (Locations page uses layout); F3 (CellarList uses ReadinessBadge and Nav); F4 (TastingNote form uses layout); F6 (Dashboard page consumes Nav and CSS tokens)
</feature_dependencies>

<task type="auto">
  <name>Task 2: Dashboard page (F6) and Storage Locations page (F2)</name>
  <files>
    app/page.tsx
    app/locations/page.tsx
  </files>
  <action>
Build the two primary pages covered by this plan. Dashboard is a Server Component fetching from `/api/dashboard`. Locations is a Client Component for full interactivity.

---

### A. `app/page.tsx` — Dashboard (F6)

Server Component. Fetches from `/api/dashboard` on every request (no cache). Renders all F6 sections. All stat cards and breakdown rows link to `/cellar` with pre-applied filter query params. Handles empty collection (0 wines) with onboarding empty state.

```tsx
import Link from 'next/link';
import { ReadinessBadge } from './components/ReadinessBadge';

interface DashboardStats {
  totalBottles: number;
  uniqueWines: number;
  drinkNowCount: number;
  approachingPeakCount: number;
  locationUnknownCount: number;
}

interface WineRow {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: string;
  bottle_size_ml: number;
  quantity: number;
  storage_location_name: string | null;
  drink_window_start: number | null;
  drink_window_end: number | null;
  latest_rating: number | null;
}

interface BreakdownRow {
  type?: string;
  region?: string;
  decade?: string;
  count: number;
}

interface RecentConsumedRow {
  wine_name: string;
  occurred_at: string;
  event_type?: string;
}

interface DashboardData {
  stats: DashboardStats;
  drinkNowShelf: WineRow[];
  byType: BreakdownRow[];
  byRegion: BreakdownRow[];
  byDecade: BreakdownRow[];
  recentlyAdded: WineRow[];
  recentlyConsumed: RecentConsumedRow[];
  highestRated: WineRow[];
}

async function getDashboard(): Promise<DashboardData | null> {
  try {
    const baseUrl = process.env.NEXT_PUBLIC_BASE_URL ?? 'http://localhost:3000';
    const res = await fetch(`${baseUrl}/api/dashboard`, { cache: 'no-store' });
    if (!res.ok) return null;
    return res.json();
  } catch {
    return null;
  }
}

function formatRelativeDate(dateStr: string): string {
  const date = new Date(dateStr);
  const now = new Date();
  const diffMs = now.getTime() - date.getTime();
  const diffDays = Math.floor(diffMs / 86400000);
  if (diffDays === 0) return 'Today';
  if (diffDays === 1) return '1d ago';
  if (diffDays < 7) return `${diffDays}d ago`;
  const diffWeeks = Math.floor(diffDays / 7);
  if (diffWeeks === 1) return '1w ago';
  if (diffWeeks < 5) return `${diffWeeks}w ago`;
  const diffMonths = Math.floor(diffDays / 30);
  return `${diffMonths}mo ago`;
}

export default async function DashboardPage() {
  const data = await getDashboard();

  if (!data) {
    return (
      <div>
        <div className="empty-state">
          <p className="empty-title" style={{ color: 'var(--color-text-inv)' }}>Could not load dashboard</p>
          <p className="empty-body">Please refresh the page or check your database connection.</p>
        </div>
      </div>
    );
  }

  const { stats, drinkNowShelf, byType, byRegion, byDecade, recentlyAdded, recentlyConsumed, highestRated } = data;

  // Empty collection onboarding state
  if (stats.totalBottles === 0 && stats.uniqueWines === 0) {
    return (
      <div>
        <h1 className="font-display" style={{ fontSize: '1.5rem', marginBottom: '2rem' }}>My Cellar</h1>
        <div className="empty-state">
          <div style={{ fontSize: '3rem' }}>🍷</div>
          <p className="empty-title">Your cellar is empty</p>
          <p className="empty-body">Start building your collection. Add your first wine to get started.</p>
          <div style={{ display: 'flex', flexDirection: 'column', gap: '0.75rem', alignItems: 'center' }}>
            <Link href="/wines/new" className="btn-primary">Add Your First Wine →</Link>
            <Link href="/locations" style={{ color: 'var(--color-accent)', fontSize: '0.875rem', textDecoration: 'none' }}>
              Set up storage locations first →
            </Link>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', gap: '2rem' }}>

      {/* Location Unknown warning banner */}
      {stats.locationUnknownCount > 0 && (
        <div className="banner-warning" role="alert">
          <span>⚠</span>
          <span>
            {stats.locationUnknownCount} {stats.locationUnknownCount === 1 ? 'wine has' : 'wines have'} no storage location.{' '}
            <Link href="/locations">Fix now →</Link>
          </span>
        </div>
      )}

      {/* Stat cards */}
      <section aria-label="Collection summary">
        <p className="section-label">My Cellar</p>
        <div className="scroll-x" style={{ paddingBottom: '0.75rem' }}>
          <Link href="/cellar" className="stat-card">
            <span className="stat-number">{stats.totalBottles}</span>
            <span className="stat-label">Total Btls</span>
          </Link>
          <Link href="/cellar" className="stat-card">
            <span className="stat-number">{stats.uniqueWines}</span>
            <span className="stat-label">Unique Wines</span>
          </Link>
          <Link href="/cellar?readiness=drink_now" className="stat-card">
            <span className="stat-number" style={{ color: 'var(--badge-drink-now)' }}>
              {stats.drinkNowCount}
            </span>
            <span className="stat-label">Drink Now</span>
          </Link>
          <Link href="/cellar?readiness=approaching_peak" className="stat-card">
            <span className="stat-number" style={{ color: 'var(--badge-approaching)' }}>
              {stats.approachingPeakCount}
            </span>
            <span className="stat-label">Appr. Peak</span>
          </Link>
          {stats.locationUnknownCount > 0 && (
            <Link href="/locations" className="stat-card">
              <span className="stat-number" style={{ color: 'var(--badge-approaching)' }}>
                {stats.locationUnknownCount}
              </span>
              <span className="stat-label">Loc. Unknown</span>
            </Link>
          )}
        </div>
      </section>

      {/* Drink Now shelf */}
      <section aria-label="Drink Now shelf">
        <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', marginBottom: '0.75rem' }}>
          <p className="section-label" style={{ marginBottom: 0 }}>Drink Now</p>
          <Link href="/cellar?readiness=drink_now" style={{ color: 'var(--color-accent)', fontSize: '0.8rem', textDecoration: 'none' }}>
            See all →
          </Link>
        </div>

        {drinkNowShelf.length === 0 ? (
          <div style={{ padding: '1.5rem', background: 'rgba(250,250,247,0.05)', borderRadius: '4px', color: 'var(--color-text-muted)', fontSize: '0.875rem', textAlign: 'center' }}>
            No wines in drinking window yet.{' '}
            <Link href="/cellar" style={{ color: 'var(--color-accent)', textDecoration: 'none' }}>Browse your cellar →</Link>
          </div>
        ) : (
          <div className="scroll-x">
            {drinkNowShelf.map((wine) => (
              <Link
                key={wine.id}
                href={`/wines/${wine.id}`}
                className="wine-card"
                style={{ minWidth: '220px', maxWidth: '240px', flexShrink: 0 }}
              >
                <ReadinessBadge
                  startYear={wine.drink_window_start}
                  endYear={wine.drink_window_end}
                  quantity={wine.quantity}
                />
                <span className="wine-name">{wine.name}</span>
                <span className="wine-meta">{wine.producer}</span>
                <span className="wine-meta">
                  {wine.vintage_year} · {wine.wine_type} · {wine.quantity} {wine.quantity === 1 ? 'bottle' : 'bottles'}
                </span>
                {wine.drink_window_start && wine.drink_window_end && (
                  <span className="wine-meta">
                    Window: {wine.drink_window_start}–{wine.drink_window_end}
                  </span>
                )}
                <span className="wine-location">
                  <span>📍</span>
                  <span style={{ color: wine.storage_location_name ? 'var(--color-text)' : 'var(--badge-approaching)' }}>
                    {wine.storage_location_name ?? 'Location Unknown'}
                  </span>
                </span>
              </Link>
            ))}
          </div>
        )}
      </section>

      {/* By Type and By Region — two column on ≥640px */}
      <section aria-label="Collection breakdowns" style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))', gap: '1.5rem' }}>

        {/* By Type */}
        {byType.length > 0 && (
          <div className="surface" style={{ padding: '1rem' }}>
            <p className="section-label">By Type</p>
            <div>
              {byType.map((row) => (
                <Link
                  key={row.type}
                  href={`/cellar?type=${encodeURIComponent(row.type ?? '')}`}
                  className="breakdown-row"
                >
                  <span className="breakdown-label">{row.type}</span>
                  <span className="breakdown-count">{row.count}</span>
                </Link>
              ))}
            </div>
          </div>
        )}

        {/* By Region */}
        {byRegion.length > 0 && (
          <div className="surface" style={{ padding: '1rem' }}>
            <p className="section-label">By Region</p>
            <div>
              {byRegion.map((row) => (
                <Link
                  key={row.region}
                  href={`/cellar?region=${encodeURIComponent(row.region ?? '')}`}
                  className="breakdown-row"
                >
                  <span className="breakdown-label">{row.region}</span>
                  <span className="breakdown-count">{row.count}</span>
                </Link>
              ))}
            </div>
          </div>
        )}
      </section>

      {/* By Decade */}
      {byDecade.length > 0 && (
        <section aria-label="By decade" className="surface" style={{ padding: '1rem' }}>
          <p className="section-label">By Decade</p>
          {byDecade.map((row) => {
            const maxCount = Math.max(...byDecade.map((r) => r.count));
            const pct = maxCount > 0 ? Math.round((row.count / maxCount) * 100) : 0;
            return (
              <Link
                key={row.decade}
                href={`/cellar?decade=${encodeURIComponent(row.decade ?? '')}`}
                className="breakdown-row"
              >
                <span className="breakdown-label" style={{ minWidth: '56px' }}>{row.decade}</span>
                <span
                  style={{
                    flex: 1,
                    height: '8px',
                    background: 'var(--color-accent)',
                    borderRadius: '2px',
                    width: `${pct}%`,
                    maxWidth: `${pct}%`,
                    minWidth: row.count > 0 ? '4px' : 0,
                  }}
                />
                <span className="breakdown-count">{row.count}</span>
              </Link>
            );
          })}
        </section>
      )}

      {/* Recently Added + Recently Consumed side by side on ≥640px */}
      <section aria-label="Recent activity" style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(220px, 1fr))', gap: '1.5rem' }}>

        {recentlyAdded.length > 0 && (
          <div className="surface" style={{ padding: '1rem' }}>
            <p className="section-label">Recently Added</p>
            {recentlyAdded.map((wine) => (
              <Link key={wine.id} href={`/wines/${wine.id}`} className="activity-row">
                <span style={{ fontWeight: 600, fontSize: '0.875rem' }}>
                  {wine.name} {wine.vintage_year}
                </span>
                <span className="activity-date">{formatRelativeDate(wine as unknown as any)}</span>
              </Link>
            ))}
          </div>
        )}

        {recentlyConsumed.length > 0 && (
          <div className="surface" style={{ padding: '1rem' }}>
            <p className="section-label">Recently Consumed</p>
            {recentlyConsumed.map((row, i) => (
              <div key={i} className="activity-row" style={{ cursor: 'default' }}>
                <span style={{ fontSize: '0.875rem' }}>{row.wine_name}</span>
                <span className="activity-date">{formatRelativeDate(row.occurred_at)}</span>
              </div>
            ))}
          </div>
        )}
      </section>

      {/* Highest Rated */}
      {highestRated.length > 0 && (
        <section aria-label="Highest rated" className="surface" style={{ padding: '1rem' }}>
          <p className="section-label">Highest Rated</p>
          {highestRated.map((wine) => (
            <Link key={wine.id} href={`/wines/${wine.id}`} className="activity-row">
              <span style={{ flex: 1, fontWeight: 600, fontSize: '0.875rem' }}>
                {wine.name} {wine.vintage_year}
              </span>
              {wine.latest_rating && (
                <span style={{ fontFamily: 'var(--font-label)', fontSize: '0.75rem', color: 'var(--badge-approaching)' }}>
                  {wine.latest_rating}pt
                </span>
              )}
            </Link>
          ))}
        </section>
      )}

    </div>
  );
}
```

Fix the `recentlyAdded` date rendering (the `wine as unknown as any` cast above is wrong — use a proper field). Use `wine.created_at` for the date:

Replace the recently added section with:
```tsx
{recentlyAdded.map((wine) => (
  <Link key={wine.id} href={`/wines/${wine.id}`} className="activity-row">
    <span style={{ fontWeight: 600, fontSize: '0.875rem' }}>
      {wine.name} {wine.vintage_year}
    </span>
    <span className="activity-date">{formatRelativeDate((wine as any).created_at)}</span>
  </Link>
))}
```

The WineRow interface must include `created_at: string`. Add it:
```tsx
interface WineRow {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: string;
  bottle_size_ml: number;
  quantity: number;
  storage_location_name: string | null;
  drink_window_start: number | null;
  drink_window_end: number | null;
  latest_rating: number | null;
  created_at: string;
}
```

And use `wine.created_at` directly:
```tsx
<span className="activity-date">{formatRelativeDate(wine.created_at)}</span>
```

Write the final `app/page.tsx` with this correction applied (no `as unknown as any` casts).

---

### B. `app/locations/page.tsx` — Storage Locations Manager (F2)

Client Component — all state managed in the browser. Fetches locations from `/api/locations` on mount. Supports:
- Listing locations with wine counts
- Add new location (inline form, POST /api/locations, inline error for duplicate)
- Rename existing location (inline edit, PUT /api/locations/[id], inline error for duplicate)
- Delete location (confirmation dialog, DELETE /api/locations/[id], post-delete banner showing affected wine count)
- Empty state onboarding
- Rating system toggle (GET /api/settings, PUT /api/settings/rating-system) — per US-4.3 the setting is accessible from /locations

```tsx
'use client';
import { useState, useEffect, useRef } from 'react';
import Link from 'next/link';

interface StorageLocation {
  id: string;
  name: string;
  wine_count: number;
}

interface AppSettings {
  rating_system: '5star' | '100pt';
}

export default function LocationsPage() {
  const [locations, setLocations] = useState<StorageLocation[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  // Add new location state
  const [addName, setAddName] = useState('');
  const [addError, setAddError] = useState('');
  const [addLoading, setAddLoading] = useState(false);

  // Rename state
  const [renamingId, setRenamingId] = useState<string | null>(null);
  const [renameName, setRenameName] = useState('');
  const [renameError, setRenameError] = useState('');
  const [renameLoading, setRenameLoading] = useState(false);

  // Delete state
  const [deletingId, setDeletingId] = useState<string | null>(null);
  const [deleteLoading, setDeleteLoading] = useState(false);
  const [affectedBanner, setAffectedBanner] = useState<number | null>(null);

  // Rating system setting
  const [ratingSystem, setRatingSystem] = useState<'5star' | '100pt'>('5star');
  const [ratingLoading, setRatingLoading] = useState(false);

  const renameInputRef = useRef<HTMLInputElement>(null);

  // Load locations and settings on mount
  useEffect(() => {
    async function load() {
      try {
        const [locsRes, settingsRes] = await Promise.all([
          fetch('/api/locations'),
          fetch('/api/settings'),
        ]);
        if (locsRes.ok) {
          const data = await locsRes.json();
          setLocations(data.locations ?? []);
        } else {
          setError('Could not load locations. Please refresh.');
        }
        if (settingsRes.ok) {
          const data = await settingsRes.json();
          setRatingSystem(data.settings?.rating_system ?? '5star');
        }
      } catch {
        setError('Network error. Please refresh.');
      } finally {
        setLoading(false);
      }
    }
    load();
  }, []);

  // Focus rename input when entering rename mode
  useEffect(() => {
    if (renamingId && renameInputRef.current) {
      renameInputRef.current.focus();
    }
  }, [renamingId]);

  async function handleAdd(e: React.FormEvent) {
    e.preventDefault();
    const name = addName.trim();
    if (!name) { setAddError('Location name is required'); return; }
    setAddLoading(true);
    setAddError('');
    try {
      const res = await fetch('/api/locations', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name }),
      });
      const data = await res.json();
      if (res.status === 409) {
        setAddError('A location with that name already exists');
      } else if (res.ok || res.status === 201) {
        setLocations((prev) => [...prev, { ...data, wine_count: data.wine_count ?? 0 }].sort((a, b) => a.name.localeCompare(b.name)));
        setAddName('');
      } else {
        setAddError(data?.errors?.name ?? data?.error?.message ?? 'Failed to create location');
      }
    } catch {
      setAddError('Network error. Please try again.');
    } finally {
      setAddLoading(false);
    }
  }

  function startRename(loc: StorageLocation) {
    setRenamingId(loc.id);
    setRenameName(loc.name);
    setRenameError('');
  }

  function cancelRename() {
    setRenamingId(null);
    setRenameName('');
    setRenameError('');
  }

  async function handleRename(e: React.FormEvent, id: string) {
    e.preventDefault();
    const name = renameName.trim();
    if (!name) { setRenameError('Name is required'); return; }
    setRenameLoading(true);
    setRenameError('');
    try {
      const res = await fetch(`/api/locations/${id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name }),
      });
      const data = await res.json();
      if (res.status === 409) {
        setRenameError('A location with that name already exists');
      } else if (res.ok) {
        setLocations((prev) =>
          prev.map((l) => l.id === id ? { ...l, name: data.name } : l).sort((a, b) => a.name.localeCompare(b.name))
        );
        setRenamingId(null);
      } else {
        setRenameError(data?.errors?.name ?? data?.error?.message ?? 'Failed to rename');
      }
    } catch {
      setRenameError('Network error. Please try again.');
    } finally {
      setRenameLoading(false);
    }
  }

  async function handleDelete(id: string) {
    setDeleteLoading(true);
    try {
      const res = await fetch(`/api/locations/${id}`, { method: 'DELETE' });
      const data = await res.json();
      if (res.ok) {
        setLocations((prev) => prev.filter((l) => l.id !== id));
        setDeletingId(null);
        if (data.affected_wines > 0) {
          setAffectedBanner(data.affected_wines);
          setTimeout(() => setAffectedBanner(null), 6000);
        }
      }
    } catch {
      // silently fail; user can retry
    } finally {
      setDeleteLoading(false);
    }
  }

  async function handleRatingToggle() {
    const next = ratingSystem === '5star' ? '100pt' : '5star';
    setRatingLoading(true);
    try {
      const res = await fetch('/api/settings/rating-system', {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ value: next }),
      });
      if (res.ok) {
        setRatingSystem(next);
      }
    } catch {
      // silent fail
    } finally {
      setRatingLoading(false);
    }
  }

  const deletingLocation = locations.find((l) => l.id === deletingId);

  if (loading) {
    return (
      <div style={{ padding: '2rem', color: 'var(--color-text-inv)' }}>
        <p>Loading locations…</p>
      </div>
    );
  }

  return (
    <div style={{ display: 'flex', flexDirection: 'column', gap: '1.5rem', maxWidth: '600px' }}>
      <h1
        className="font-display"
        style={{ fontSize: '1.5rem', color: 'var(--color-text-inv)', marginBottom: 0 }}
      >
        Storage Locations
      </h1>

      {error && (
        <div className="banner-warning" role="alert">{error}</div>
      )}

      {/* Affected wines banner (post-delete) */}
      {affectedBanner !== null && (
        <div className="banner-warning" role="status">
          ⚠ {affectedBanner} {affectedBanner === 1 ? 'wine is' : 'wines are'} now marked{' '}
          <strong>Location Unknown</strong>.{' '}
          <Link href="/cellar">View affected wines →</Link>
        </div>
      )}

      {/* Add new location form */}
      <section>
        <p className="section-label">Add Location</p>
        <form onSubmit={handleAdd} style={{ display: 'flex', gap: '0.5rem', alignItems: 'flex-start', flexWrap: 'wrap' }}>
          <div className="field-group" style={{ flex: 1, minWidth: '160px' }}>
            <input
              type="text"
              className="field-input"
              placeholder="e.g. Basement Rack A"
              value={addName}
              onChange={(e) => setAddName(e.target.value)}
              maxLength={100}
              aria-label="New location name"
              aria-describedby={addError ? 'add-name-error' : undefined}
              aria-invalid={!!addError}
            />
            {addError && (
              <p className="field-error" id="add-name-error" role="alert">{addError}</p>
            )}
          </div>
          <button
            type="submit"
            className="btn-primary"
            disabled={addLoading}
            style={{ whiteSpace: 'nowrap' }}
          >
            {addLoading ? 'Adding…' : '+ Add'}
          </button>
        </form>
      </section>

      {/* Locations list */}
      <section aria-label="Storage locations list">
        {locations.length === 0 ? (
          <div className="empty-state">
            <div style={{ fontSize: '2rem' }}>📦</div>
            <p className="empty-title">No locations yet</p>
            <p className="empty-body">
              Create your first storage location above — like "Basement Rack A" or "Kitchen Fridge".
              Every wine you add will need a location assigned.
            </p>
          </div>
        ) : (
          <ul style={{ listStyle: 'none', display: 'flex', flexDirection: 'column', gap: '0.5rem' }} aria-label="Locations">
            {locations.map((loc) => (
              <li key={loc.id}>
                {renamingId === loc.id ? (
                  /* Inline rename form */
                  <div className="location-item">
                    <form
                      onSubmit={(e) => handleRename(e, loc.id)}
                      style={{ display: 'flex', gap: '0.5rem', flex: 1, alignItems: 'flex-start', flexWrap: 'wrap' }}
                    >
                      <div style={{ flex: 1, display: 'flex', flexDirection: 'column', gap: '0.25rem' }}>
                        <input
                          ref={renameInputRef}
                          type="text"
                          className="inline-input"
                          value={renameName}
                          onChange={(e) => setRenameName(e.target.value)}
                          maxLength={100}
                          aria-label={`Rename ${loc.name}`}
                          aria-describedby={renameError ? `rename-error-${loc.id}` : undefined}
                          aria-invalid={!!renameError}
                        />
                        {renameError && (
                          <p className="field-error" id={`rename-error-${loc.id}`} role="alert">{renameError}</p>
                        )}
                      </div>
                      <button type="submit" className="btn-primary" disabled={renameLoading}
                        style={{ padding: '0.375rem 0.75rem', fontSize: '0.8rem', minHeight: '40px' }}>
                        {renameLoading ? '…' : 'Save'}
                      </button>
                      <button type="button" className="btn-secondary" onClick={cancelRename}
                        style={{ padding: '0.375rem 0.75rem', fontSize: '0.8rem', minHeight: '40px', color: 'var(--color-text)' }}>
                        Cancel
                      </button>
                    </form>
                  </div>
                ) : (
                  <div className="location-item">
                    <span className="location-name">{loc.name}</span>
                    <span className="location-count">
                      {loc.wine_count} {loc.wine_count === 1 ? 'wine' : 'wines'}
                    </span>
                    <button
                      onClick={() => startRename(loc)}
                      className="btn-text"
                      style={{ fontSize: '0.8rem', minHeight: '36px', color: 'var(--color-text-muted)' }}
                      aria-label={`Rename ${loc.name}`}
                    >
                      Rename
                    </button>
                    <button
                      onClick={() => { setDeletingId(loc.id); }}
                      className="btn-text"
                      style={{ fontSize: '0.8rem', minHeight: '36px', color: 'var(--badge-past)' }}
                      aria-label={`Delete ${loc.name}`}
                    >
                      Delete
                    </button>
                  </div>
                )}
              </li>
            ))}
          </ul>
        )}
      </section>

      {/* Rating system toggle (US-4.3 — accessible from /locations) */}
      <section className="surface" style={{ padding: '1rem' }}>
        <p className="section-label" style={{ marginBottom: '0.5rem' }}>Rating Scale</p>
        <p style={{ fontSize: '0.875rem', color: 'var(--color-text-muted)', marginBottom: '0.75rem' }}>
          Current: {ratingSystem === '5star' ? '5-Star (★★★★★)' : '100-Point (1–100)'}
        </p>
        <button
          onClick={handleRatingToggle}
          className="btn-secondary"
          disabled={ratingLoading}
          style={{ fontSize: '0.8rem', color: 'var(--color-text)', borderColor: 'var(--border-color)' }}
        >
          {ratingLoading ? 'Saving…' : `Switch to ${ratingSystem === '5star' ? '100-Point' : '5-Star'}`}
        </button>
      </section>

      {/* Delete confirmation dialog */}
      {deletingId && deletingLocation && (
        <div className="dialog-overlay" role="dialog" aria-modal="true" aria-labelledby="delete-dialog-title">
          <div className="dialog-box">
            <h2 className="dialog-title" id="delete-dialog-title">
              Delete "{deletingLocation.name}"?
            </h2>
            <p style={{ fontSize: '0.875rem', color: 'var(--color-text-muted)', lineHeight: 1.5 }}>
              {deletingLocation.wine_count > 0
                ? `${deletingLocation.wine_count} ${deletingLocation.wine_count === 1 ? 'wine' : 'wines'} assigned to this location will be marked as Location Unknown.`
                : 'This location has no wines assigned.'}
              {' '}This cannot be undone.
            </p>
            <div className="dialog-actions">
              <button
                onClick={() => setDeletingId(null)}
                className="btn-secondary"
                style={{ color: 'var(--color-text)', borderColor: 'var(--border-color)' }}
                disabled={deleteLoading}
              >
                Cancel
              </button>
              <button
                onClick={() => handleDelete(deletingId)}
                className="btn-danger"
                disabled={deleteLoading}
              >
                {deleteLoading ? 'Deleting…' : 'Delete Location'}
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```
  </action>
  <verify>
```bash
# Both page files exist
test -f app/page.tsx && echo "app/page.tsx OK"
test -f app/locations/page.tsx && echo "app/locations/page.tsx OK"

# Dashboard: fetches from /api/dashboard
grep -n 'api/dashboard' app/page.tsx && echo "dashboard fetch OK"

# Dashboard: default export
grep -n 'export default' app/page.tsx && echo "dashboard default export OK"

# Dashboard: stat cards present (total bottles, drink now, etc.)
grep -n 'totalBottles\|drinkNowCount\|approachingPeakCount\|uniqueWines' app/page.tsx && echo "stat cards fields OK"

# Dashboard: drink now shelf with horizontal scroll
grep -n 'scroll-x\|drinkNowShelf' app/page.tsx && echo "drink now shelf OK"

# Dashboard: empty state onboarding
grep -n 'Add Your First Wine\|empty-state\|cellar is empty' app/page.tsx && echo "empty state OK"

# Dashboard: location unknown warning banner
grep -n 'locationUnknownCount\|Location Unknown\|banner-warning' app/page.tsx && echo "location unknown banner OK"

# Dashboard: breakdowns (type, region, decade)
grep -n 'byType\|byRegion\|byDecade' app/page.tsx && echo "breakdowns OK"

# Dashboard: recently added and recently consumed sections
grep -n 'recentlyAdded\|recentlyConsumed' app/page.tsx && echo "recent activity OK"

# Dashboard: highest rated section
grep -n 'highestRated' app/page.tsx && echo "highest rated OK"

# Dashboard: links to /cellar with filter params
grep -n '/cellar?readiness\|/cellar?type\|/cellar?region' app/page.tsx && echo "cellar filter links OK"

# Dashboard: no X-Frame-Options
grep -n 'X-Frame-Options\|frame-ancestors' app/page.tsx && echo "WARNING: frame header" || echo "No frame-blocking OK"

# Locations: client component directive
grep -n "'use client'" app/locations/page.tsx && echo "locations is client component OK"

# Locations: fetches /api/locations
grep -n 'api/locations' app/locations/page.tsx && echo "locations fetch OK"

# Locations: POST to create, PUT to rename, DELETE to remove
grep -n "method: 'POST'" app/locations/page.tsx && echo "locations POST OK"
grep -n "method: 'PUT'" app/locations/page.tsx && echo "locations PUT OK"
grep -n "method: 'DELETE'" app/locations/page.tsx && echo "locations DELETE OK"

# Locations: duplicate name inline error
grep -n 'already exists\|409' app/locations/page.tsx && echo "duplicate name error OK"

# Locations: delete confirmation dialog
grep -n 'dialog-overlay\|dialog\|Delete Location\|Cancel' app/locations/page.tsx && echo "delete dialog OK"

# Locations: affected wines banner post-delete
grep -n 'affectedBanner\|Location Unknown\|wines are now' app/locations/page.tsx && echo "affected banner OK"

# Locations: empty state onboarding
grep -n 'No locations yet\|first storage location\|empty-state' app/locations/page.tsx && echo "locations empty state OK"

# Locations: rating system toggle
grep -n 'rating_system\|ratingSystem\|api/settings' app/locations/page.tsx && echo "rating system toggle OK"

# Locations: default export
grep -n 'export default' app/locations/page.tsx && echo "locations default export OK"

# ReadinessBadge imported in dashboard
grep -n 'ReadinessBadge' app/page.tsx && echo "ReadinessBadge used in dashboard OK"
```
  </verify>
  <done>
`app/page.tsx` exists as a Server Component (no `'use client'`) that fetches `/api/dashboard` with `cache: 'no-store'`, renders all F6 sections (5 stat cards, Drink Now shelf with horizontal scroll, By Type/Region/Decade breakdowns, Recently Added/Consumed, Highest Rated), shows Location Unknown warning banner when `locationUnknownCount > 0`, shows empty-state onboarding with "Add Your First Wine →" CTA when `totalBottles === 0 && uniqueWines === 0`, and uses `ReadinessBadge` on each shelf card. All stat and breakdown links point to `/cellar?{filter}` — no dead links. No X-Frame-Options header.

`app/locations/page.tsx` exists as a Client Component with `'use client'` directive. Fetches `GET /api/locations` on mount. Supports create (POST), rename (PUT), delete (DELETE with confirmation dialog) against `/api/locations` and `/api/locations/[id]`. Inline error "A location with that name already exists" on 409 response. Post-delete banner shows count of affected wines. Empty state onboarding when no locations exist. Rating system toggle via `PUT /api/settings/rating-system`. Aria labels on all interactive elements (WCAG 2.1 AA). Confirmation dialog with Cancel and Delete Location buttons.
  </done>
</task>

<feature_dependencies>
Implements: F2: Storage Locations management page at /locations — US-2.1 (create/rename/delete with inline errors and confirmation dialogs), US-2.3 (Location Unknown affected wines banner after delete); F6: Collection Dashboard at / — US-6.1 (5 stat cards, server-side), US-6.2 (Drink Now shelf sorted by drink_window_end ASC), US-6.3 (By Type/Region/Decade breakdowns, Recently Added/Consumed, Highest Rated)
Depends on: GET /api/dashboard from plan 02; GET/POST/PUT/DELETE /api/locations from plan 02; GET/PUT /api/settings from plan 02; getReadinessBadge() from plan 02
Enables: F0 (WineForm pages need layout, Nav, and ReadinessBadge from this plan); F3 (CellarList uses ReadinessBadge and links from this dashboard)
</feature_dependencies>

</tasks>

<verification>
After both tasks complete, verify the full wave 3a deliverable:

```bash
# All 6 files exist
for f in app/layout.tsx app/globals.css app/components/Nav.tsx app/components/ReadinessBadge.tsx app/page.tsx app/locations/page.tsx; do
  test -f "$f" && echo "✓ $f" || echo "✗ MISSING: $f"
done

# Brand tokens present
for token in color-bg color-surface color-accent badge-drink-now badge-approaching badge-hold badge-past font-display font-label radius-btn; do
  grep -q "$token" app/globals.css && echo "✓ token: $token" || echo "✗ MISSING token: $token"
done

# Nav has 4 links to real routes only
for route in '"/\"' '"/cellar"' '"/wines/new"' '"/locations"'; do
  grep -q "$route" app/components/Nav.tsx && echo "✓ nav link: $route" || echo "✗ MISSING nav link: $route"
done

# No frame-blocking headers anywhere in these files
for f in app/layout.tsx app/page.tsx app/locations/page.tsx; do
  grep -q 'X-Frame-Options\|frame-ancestors' "$f" && echo "✗ WARNING: frame header in $f" || echo "✓ no frame header: $f"
done

# Dashboard fetches /api/dashboard
grep -q 'api/dashboard' app/page.tsx && echo "✓ dashboard fetches /api/dashboard" || echo "✗ MISSING api/dashboard fetch"

# Dashboard empty state has Add Your First Wine
grep -q 'Add Your First Wine' app/page.tsx && echo "✓ empty state CTA present" || echo "✗ MISSING empty state CTA"

# Locations page is client component
grep -q "'use client'" app/locations/page.tsx && echo "✓ locations is 'use client'" || echo "✗ locations missing 'use client'"

# Locations has all three HTTP methods
grep -q "method: 'POST'" app/locations/page.tsx && echo "✓ locations POST (create)" || echo "✗ MISSING locations POST"
grep -q "method: 'PUT'" app/locations/page.tsx && echo "✓ locations PUT (rename)" || echo "✗ MISSING locations PUT"
grep -q "method: 'DELETE'" app/locations/page.tsx && echo "✓ locations DELETE (remove)" || echo "✗ MISSING locations DELETE"

# Integration contract: prior wave providers exist
grep -q 'export async function GET' app/api/dashboard/route.ts && echo "✓ /api/dashboard GET exists" || echo "✗ wave 2 dependency missing"
grep -q 'getReadinessBadge' lib/utils/readiness.ts && echo "✓ getReadinessBadge exists" || echo "✗ wave 2 readiness utility missing"
```
</verification>

<success_criteria>
Wave 3a is complete when:
- `app/globals.css` defines all CSS custom properties from the UX-Mockup design system table: `--color-bg: #0A0A0A`, `--color-surface: #FAFAF7`, `--color-accent: #FBCA5C`, all 6 badge color tokens, `--radius-btn: 2px`, `--font-display` (Montserrat 900), `--font-body` (Open Sans), `--font-label` (JetBrains Mono)
- `app/layout.tsx` imports globals.css, loads Google Fonts, renders `<Nav />`, and emits NO `X-Frame-Options` or `Content-Security-Policy: frame-ancestors` headers
- `app/components/Nav.tsx` has exactly 4 nav links pointing to `/`, `/cellar`, `/wines/new`, and `/locations` — no links to `/wines`, `/settings`, or any other unimplemented route
- `app/components/ReadinessBadge.tsx` imports and uses `getReadinessBadge` from `@/lib/utils/readiness`
- `app/page.tsx` is a Server Component (no `'use client'`), fetches `/api/dashboard`, renders empty state with "Add Your First Wine →" CTA when collection is empty, renders all F6 sections when data present, shows Location Unknown warning banner when count > 0, uses `ReadinessBadge` on Drink Now shelf cards
- `app/locations/page.tsx` is a Client Component (`'use client'`), implements create/rename/delete against `/api/locations` and `/api/locations/[id]`, shows inline "A location with that name already exists" error on 409, shows affected wines count banner after deletion, shows empty-state onboarding when no locations exist, and includes rating system toggle via `/api/settings/rating-system`
- No dead nav links — every href in Nav resolves to an actual App Router page
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/03-SUMMARY.md` with:
- Files created/modified (6 files)
- Key decisions (Google Fonts via link tag vs next/font, Client vs Server Component choice for each page)
- TechSur token values verified
- Confirmation that nav links only point to real routes
- Any deviations from UX-Mockup spec (should be none)
</output>
