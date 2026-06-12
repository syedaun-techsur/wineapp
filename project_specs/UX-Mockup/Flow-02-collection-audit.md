---

## Flow-02: Weekly Collection Audit

**Trigger:** User opens app on desktop to review collection health  
**Journeys:** JRN-02.1  
**User Stories:** US-2.3, US-3.1, US-3.2, US-5.2, US-6.1, US-6.2, US-6.3  
**Personas:** Claire (PER-02)  
**Time target:** Under 10 minutes

```
[/] Dashboard
      │
      │  Summary stats row: Total bottles | Unique titles |
      │                     Drink Now | Approaching Peak | Location Unknown
      │
      │  ⚠ Location Unknown banner (if any): "3 wines have no location. [Fix →]"
      │
      ├──▶ Inspect Drink Now shelf
      │         │
      │         │  Sorted by drink_window_end ASC
      │         │  "See all Drink Now →" links to /cellar?filter=drink-now
      │         │
      │         └──▶ [/cellar] pre-filtered: readiness = Drink Now
      │
      ├──▶ Tap Drink Now count stat card ──▶ [/cellar] pre-filtered: readiness = Drink Now
      │
      ├──▶ Navigate to [/cellar]
      │         │
      │         │  Apply filter: Region = Burgundy
      │         │  Apply filter: Readiness = Drink Now
      │         │  → chips shown: [Burgundy ×] [Drink Now ×]
      │         │  → result count: "Showing 6 of 247 wines"
      │         │
      │         └──▶ Drill into individual wine ──▶ [/wines/[id]]
      │                                                   │
      │                                                   └──▶ Back ──▶ [/cellar] (filter restored)
      │
      └──▶ Fix Location Unknown wines
                │
                │  Tap warning banner ──▶ [/locations]
                │  OR filter /cellar by "Location Unknown" readiness status
                │
                └──▶ [/wines/[id]/edit] for each flagged wine
                          │
                          │  Location dropdown shows "Location Unknown" selected
                          │  User picks valid location; saves
                          │
                          └──▶ [/wines/[id]] — location now set
                                    │
                                    └──▶ [/] — warning banner clears when count = 0
```

**Steps:**

1. **Dashboard health check.** Claire reads the 5 stat cards instantly. Drink Now count matches her mental model (trust signal). Location Unknown count triggers action if > 0.

2. **Drink Now shelf inspection.** Shelf sorted by `drink_window_end` ascending — the 2018 Barolo expiring this year is first. "See all Drink Now →" link takes her to the pre-filtered cellar list.

3. **Combined region + readiness filter.** On `/cellar`, Claire applies Region = Burgundy + Readiness = Drink Now using the filter panel. Both filters apply simultaneously (AND logic). Result count updates immediately.

4. **Filter persistence.** When she taps into a wine detail and returns, the combined filter is restored from sessionStorage — no re-selecting.

5. **Resolve Location Unknown wines.** Banner → `/locations` (or `/cellar` filtered to Location Unknown). Each wine's edit form shows "Location Unknown" as current selection, forcing her to pick a valid location before saving.

**Exit Points:**
- `/` (warning banner gone, audit complete)
- `/wines/[id]` (spot-checking individual bottles)
- `/locations` (managing location definitions)
