---

## Screen-00: Dashboard `/`

**Purpose:** At-a-glance cellar command center. The default landing page. Loads server-side stats on every request.  
**User Stories:** US-6.1, US-6.2, US-6.3, US-2.3, US-5.1  
**Features:** F5, F6, F2

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  SIMPLE WINE APP              [+ Add Wine]│  ← Nav header; gold accent on Add Wine
├─────────────────────────────────────────────┤
│ ⚠ 3 wines have no storage location.         │  ← Location Unknown warning banner
│   [Fix now →] links to /locations           │    Amber bg; only shown when count > 0
├─────────────────────────────────────────────┤
│                                             │
│  MY CELLAR                                  │  ← JetBrains Mono, uppercase, label
│                                             │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  42  │ │  18  │ │  7   │ │  4   │       │  ← Stat cards row (horizontal scroll)
│  │TOTAL │ │UNIQUE│ │DRINK │ │APPR. │       │
│  │BTTLS │ │WINES │ │NOW   │ │PEAK  │       │
│  └──────┘ └──────┘ └──────┘ └──────┘       │
│  Each card links to /cellar with filter     │
│                                             │
├─────────────────────────────────────────────┤
│  DRINK NOW                    [See all →]   │  ← Section label + link to /cellar?readiness=drink-now
│                                             │
│  ← [Card] [Card] [Card] [Card] →            │  ← Horizontal scroll shelf
│                                             │
│  ┌─────────────────────┐                   │
│  │ ●●● DRINK NOW       │  ← badge          │
│  │ Côtes du Rhône      │  ← name           │
│  │ Chateau Beaumont    │  ← producer       │
│  │ 2020 · Red · 750ml  │  ← vintage+type   │
│  │ 📍 Basement Rack A  │  ← location (key!)│
│  │ Window: 2023–2027   │                   │
│  └─────────────────────┘                   │
│                                             │
├─────────────────────────────────────────────┤
│  BY TYPE             │  BY REGION           │
│  ─────────────────── │  ──────────────────  │
│  Red        28 ───── │  Burgundy    14 ──── │
│  White      10 ───   │  Bordeaux     8 ──── │
│  Rosé        2 ─     │  Rhône        6 ──── │
│  Sparkling   2 ─     │  Tuscany      4 ──   │
│                      │  [more...]           │
├─────────────────────────────────────────────┤
│  BY DECADE                                  │
│  ─────────────────────────────────────────  │
│  2020s  ██████████████  18                  │
│  2010s  ████████████    15                  │
│  2000s  ████            5                   │
│  1990s  ██              2                   │
│  Each bar links to /cellar?decade=XXXX0s    │
├─────────────────────────────────────────────┤
│  RECENTLY ADDED              RECENTLY CONSUMED│
│  ─────────────              ──────────────── │
│  Barolo 2019    2d ago       Gevrey 2016 · Consumed · 1d ago │
│  Chablis 2022   5d ago       Barolo 2019 · Gifted  · 2d ago  │
│  Rioja 2018     1w ago       …                               │
│  Each row links to /wines/[id]                               │
├─────────────────────────────────────────────┤
│  HIGHEST RATED                              │
│  ─────────────────────────────────────────  │
│  Gevrey-Chambertin 2016   ★★★★★  / 94pt    │
│  Barolo Riserva 2015      ★★★★☆  / 89pt    │
│  Each row links to /wines/[id]              │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Summary stat cards (total, drink now) | Top of content, above fold |
| Primary | Location Unknown warning banner | Pinned below nav, above stats |
| Secondary | Drink Now shelf | Below stats, horizontally scrollable |
| Secondary | By Type / By Region breakdowns | Below shelf, two-column |
| Tertiary | By Decade histogram | Below breakdowns |
| Tertiary | Recently Added / Consumed / Highest Rated | Bottom of page |

---

### States

| State | Appearance | User Feedback |
|-------|------------|---------------|
| **Default** | All sections populated with real data | — |
| **Loading** | Skeleton cards for stats + shelf | Bone-colored shimmer |
| **Empty collection** | Onboarding prompt replaces all sections | "Your cellar is empty. [Add your first wine →]" |
| **Location Unknown > 0** | Amber warning banner below nav | Banner with count + link to /locations |
| **Location Unknown = 0** | Banner hidden | — |
| **Drink Now shelf empty** | Shelf section shows: "No wines in drinking window yet." | Helper text with link to /cellar |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Stat card — Total Bottles | Linked card | → `/cellar` (no filter) |
| Stat card — Unique Wines | Linked card | → `/cellar` (no filter) |
| Stat card — Drink Now | Linked card | → `/cellar?readiness=drink-now` |
| Stat card — Approaching Peak | Linked card | → `/cellar?readiness=approaching` |
| Location Unknown banner [Fix now →] | Link | → `/locations` |
| Drink Now shelf card | Tappable card | → `/wines/[id]` |
| "See all →" (Drink Now) | Text link | → `/cellar?readiness=drink-now` |
| By Type row | Linked row | → `/cellar?type=[type]` |
| By Region row | Linked row | → `/cellar?region=[region]` |
| By Decade bar | Linked bar | → `/cellar?decade=[decade]` |
| Recently Added row | Linked row | → `/wines/[id]` |
| Recently Consumed row | Linked row | → `/wines/[id]` |
| Highest Rated row | Linked row | → `/wines/[id]` |
| [+ Add Wine] button (nav) | Primary CTA | → `/wines/new` |
| ☰ hamburger | Nav toggle | Expands side nav |

---

### Drink Now Shelf Card Detail

The Drink Now shelf card is the most information-dense card in the app. Storage location must be visible without tapping (JRN-01.2 critical requirement):

```
┌─────────────────────────────────┐
│ ● DRINK NOW          2023–2027  │  ← badge left, window right
│                                 │
│ Côtes du Rhône                  │  ← wine name (Montserrat 900)
│ Chateau Beaumont                │  ← producer (Open Sans)
│ 2020 · Red · 2 bottles         │  ← vintage, type, qty
│                                 │
│ 📍 Basement Rack A              │  ← LOCATION — first-class element
└─────────────────────────────────┘
```

Card width: ~240 px on mobile (1.5 cards visible = affordance to scroll). Tap target: entire card.
