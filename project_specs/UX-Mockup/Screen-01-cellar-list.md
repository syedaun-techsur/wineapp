---

## Screen-01: Cellar List `/cellar`

**Purpose:** Browse, search, and filter the full wine collection. All filtering is client-side. Filter state persists in sessionStorage.  
**User Stories:** US-3.1, US-3.2, US-3.3, US-5.1, US-5.2, US-0.2  
**Features:** F3, F5, F0

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  MY CELLAR                    [+ Add Wine]│
├─────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────┐ │
│ │ 🔍 Search wines...                      │ │  ← Auto-focused on load; debounced 200ms
│ └─────────────────────────────────────────┘ │
│                                             │
│ [Type ▾] [Region ▾] [Readiness ▾] [More ▾] │  ← Filter pill buttons; open dropdown panels
│                                             │
│ ─── Active filters: ─────────────────────  │
│ [Burgundy ×]  [Drink Now ×]  [Clear all]   │  ← Dismissible chips; "Clear all" resets all
│                                             │
│ Showing 6 of 247 wines  [Sort: Drink Now ▾]│  ← Result count + sort control
├─────────────────────────────────────────────┤
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ ● DRINK NOW                             │ │  ← Readiness badge (color-coded pill)
│ │                                         │ │
│ │ Gevrey-Chambertin                       │ │  ← Wine name (Montserrat 900)
│ │ Domaine Rossignol-Trapet               │ │  ← Producer (Open Sans)
│ │ 2016 · Red · 750ml · 2 bottles        │ │  ← Vintage, type, size, qty
│ │                                         │ │
│ │ 📍 Wine Fridge      ★★★★★ 94pt        │ │  ← Location + latest rating
│ │                                         │ │
│ │ Window: 2022–2028                       │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ ⬤ CELLAR EMPTY                          │ │  ← Qty=0 badge (grey); record still shown
│ │                                         │ │
│ │ Barolo Riserva                          │ │
│ │ Vietti                                  │ │
│ │ 2019 · Red · 750ml · 0 bottles         │ │
│ │                                         │ │
│ │ 📍 Location Unknown  ★★★★☆ 89pt       │ │  ← Location Unknown shown on card
│ └─────────────────────────────────────────┘ │
│                                             │
│  … more wine cards …                        │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Filter Panel (expanded, overlay on mobile)

```
┌─────────────────────────────────────────────┐
│ FILTER: READINESS                        [×]│
├─────────────────────────────────────────────┤
│  ☐ Drink Now                                │
│  ☐ Approaching Peak                         │
│  ☐ Hold                                     │
│  ☐ Past Window                              │
│  ☐ No Window Set                            │
│  ☐ Cellar Empty (qty = 0)                   │
├─────────────────────────────────────────────┤
│ [Apply]                        [Clear]       │
└─────────────────────────────────────────────┘
```

Additional filter panels exist for: Type, Producer, Country, Region, Vintage/Decade, Grape, Storage Location, Rating min.

---

### Sort Options Dropdown

```
┌─────────────────────────────────────────────┐
│ SORT BY                                  [×]│
├─────────────────────────────────────────────┤
│  ● Drinking window (Drink Now first)        │  ← Default
│  ○ Newest added                             │
│  ○ Oldest added                             │
│  ○ Vintage: newest first                    │
│  ○ Vintage: oldest first                    │
│  ○ Producer: A–Z                            │
│  ○ Rating: highest first                    │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Search input | Pinned top, always visible |
| Primary | Readiness badge | Top of each card, color-coded |
| Primary | Wine name + producer | Card header |
| Secondary | Storage location | Bottom of card, with 📍 icon |
| Secondary | Latest rating | Bottom of card, beside location |
| Secondary | Active filter chips | Below search, above count |
| Tertiary | Vintage, type, bottle size, qty | Card middle row |
| Tertiary | Drinking window years | Card bottom |

---

### Wine Card States

| State | Card Appearance |
|-------|----------------|
| **Normal** | White surface, readiness badge, full info |
| **Cellar Empty** | Normal but qty shows "0 bottles"; CELLAR EMPTY badge replaces readiness badge |
| **Location Unknown** | Shows "📍 Location Unknown" in amber text instead of location name |
| **Hover / focus** | Subtle elevation shadow; border accent gold `#FBCA5C` |
| **Tap / active** | Brief scale-down (0.98) before navigation |

---

### States (Page Level)

| State | Appearance | User Feedback |
|-------|------------|---------------|
| **Default** | All wines shown, no active filters | "Showing N of N wines" |
| **Filtered** | Chip badges visible, count reduced | "Showing X of N wines" |
| **Empty results** | No cards visible | "No wines match your filters." + [Clear all filters] |
| **Loading** | Skeleton cards (3–5 shown) | Shimmer animation |
| **Data fetch error** | Error banner above list | "Could not load your collection. Please refresh." |
| **Collection empty** | No wines exist at all | "Your cellar is empty. [Add your first wine →]" |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Search input | Text input | Debounced 200ms; matches name, producer, grape, notes |
| Filter buttons (Type, Region, etc.) | Pill buttons | Open filter panel overlay |
| Filter chip [×] | Dismiss button | Removes that single filter; list updates |
| [Clear all] | Text button | Resets all filters + search |
| Sort dropdown | Select | Changes sort order; persisted to sessionStorage |
| Wine card | Tappable | → `/wines/[id]` |
| [+ Add Wine] | Primary CTA | → `/wines/new` |
