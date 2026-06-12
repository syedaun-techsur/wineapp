# UX Mockup — SimpleWineApp (wineapp)

**Project:** SimpleWineApp  
**Generated:** 2026-06-12  
**Based on:** UserStories-wineapp.md, PRD-wineapp.md, FRD-wineapp.md, JOURNEYS-wineapp.md  
**Routes covered:** `/` · `/cellar` · `/wines/new` · `/wines/[id]` · `/wines/[id]/edit` · `/wines/[id]/tasting-notes/new` · `/locations`

---

## UX Approach

SimpleWineApp is a **mobile-first, single-user personal tool** — no login, no multi-tenant overhead. The UX philosophy is:

1. **Speed over depth.** The most frequent interactions (glance at shelf, log a consumed bottle, search by name) must complete in ≤ 3 taps from the landing page.
2. **Progressive disclosure.** Forms present required fields first; optional metadata (purchase info, notes) follows. Empty optional sections are collapsed by default on detail views.
3. **Persistent context.** Navigation away from a filtered list restores the filter state (sessionStorage). The wine name/vintage is always visible in form headers so the user knows what they're editing.
4. **Readiness as the primary signal.** Readiness badges appear on every wine card, always current, never requiring manual recalculation. This is the app's core value differentiator.
5. **Non-destructive safety rails.** Deleting a location doesn't destroy wine records; quantity can't go below 0; all bottle events and tasting notes are append-only. Confirmations are required for destructive actions.

---

## Design System Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--color-bg` | `#0A0A0A` | Page background (nav, chrome) |
| `--color-surface` | `#FAFAF7` | Card / form surface (Bone) |
| `--color-accent` | `#FBCA5C` | Gold accent — CTAs, active states (≤ 10% of any view) |
| `--color-text` | `#1A1A1A` | Body text on Bone |
| `--color-text-inv` | `#FAFAF7` | Text on dark bg |
| `--badge-drink-now` | `#22C55E` | Drink Now badge |
| `--badge-approaching` | `#F59E0B` | Approaching Peak badge |
| `--badge-hold` | `#3B82F6` | Hold badge |
| `--badge-past` | `#EF4444` | Past Window badge |
| `--badge-neutral` | `#9CA3AF` | No Window Set badge |
| `--badge-empty` | `#6B7280` | Cellar Empty badge |
| `--font-display` | Montserrat 900 | Page titles, stat numbers |
| `--font-body` | Open Sans | All body copy, form labels |
| `--font-label` | JetBrains Mono, uppercase | Section labels, chip text |
| `--radius-btn` | 2px | All button border-radius |

---

## Navigation Structure

All navigation links resolve only to implemented routes. No dead links.

```
┌─────────────────────────────────┐
│  NAV (persistent, top or side)  │
│  ● Dashboard        /           │
│  ● My Cellar        /cellar     │
│  ● Add Wine         /wines/new  │
│  ● Locations        /locations  │
└─────────────────────────────────┘
```

**Mobile nav:** Collapsible hamburger on 375 px. Bottom tab bar considered but hamburger chosen to maximize content area — wine cards need full width.

**Desktop nav (≥ 1024 px):** Persistent left sidebar, 220 px wide.

---

## Readiness Badge Reference

Used on every wine card, detail page, and dashboard shelf:

| Label | Color | Hex | Condition |
|-------|-------|-----|-----------|
| DRINK NOW | Green | `#22C55E` | start ≤ current year ≤ end |
| APPROACHING PEAK | Amber | `#F59E0B` | current year = start − 1 |
| HOLD | Blue | `#3B82F6` | current year < start (not start−1) |
| PAST WINDOW | Red | `#EF4444` | current year > end |
| NO WINDOW SET | Grey | `#9CA3AF` | no start/end |
| CELLAR EMPTY | Dark Grey | `#6B7280` | quantity = 0 |
| LOCATION UNKNOWN | Amber | `#F59E0B` | storage_location_id = NULL |

---

## Screen & Flow Index

| ID | Name | Route | User Stories |
|----|------|-------|-------------|
| Screen-00 | Dashboard | `/` | US-6.1, US-6.2, US-6.3, US-2.3 |
| Screen-01 | Cellar List | `/cellar` | US-3.1, US-3.2, US-3.3, US-5.1, US-5.2 |
| Screen-02 | Wine Detail | `/wines/[id]` | US-0.2, US-0.4, US-1.1, US-1.2, US-1.3, US-4.2, US-5.1 |
| Screen-03 | Add Wine | `/wines/new` | US-0.1, US-2.2, US-5.1 |
| Screen-04 | Edit Wine | `/wines/[id]/edit` | US-0.3, US-2.2, US-2.3, US-5.1 |
| Screen-05 | Tasting Note Form | `/wines/[id]/tasting-notes/new` | US-4.1, US-4.3 |
| Screen-06 | Storage Locations | `/locations` | US-2.1, US-2.2, US-2.3 |

| ID | Flow | Journeys |
|----|------|---------|
| Flow-00 | First-Time Setup | JRN-01.1 |
| Flow-01 | What Should I Drink Tonight | JRN-01.2 |
| Flow-02 | Collection Audit (Weekly Review) | JRN-02.1 |
| Flow-03 | Post-Opening Tasting Note | JRN-02.2 |
| Flow-04 | Gift Bottle Event | JRN-03.1 |
