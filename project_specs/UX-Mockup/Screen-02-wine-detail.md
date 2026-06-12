---

## Screen-02: Wine Detail `/wines/[id]`

**Purpose:** Full wine record view — all metadata, quantity controls, bottle event log, and tasting notes in one place.  
**User Stories:** US-0.2, US-0.4, US-1.1, US-1.2, US-1.3, US-4.2, US-5.1  
**Features:** F0, F1, F4, F5

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  WINE DETAIL             [Edit] [⋯ More] │  ← Back nav; Edit link → /wines/[id]/edit
├─────────────────────────────────────────────┤
│                                             │
│  ● DRINK NOW                                │  ← Readiness badge — prominent, full-width pill
│                                             │
│  Gevrey-Chambertin Premier Cru              │  ← Wine name (Montserrat 900, large)
│  Domaine Rossignol-Trapet                   │  ← Producer (Open Sans)
│  2016 · Red · Pinot Noir                   │  ← Vintage · Type · Grape
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │  QUANTITY                               ││  ← Quantity control section
│  │                                         ││
│  │   [−]    2 bottles    [+]              ││  ← Decrement (disabled at 0), count, Increment
│  │                                         ││    Tap targets ≥ 44×44px
│  └─────────────────────────────────────────┘│
│                                             │
├─────────────────────────────────────────────┤
│  DETAILS                                    │  ← Collapsible section (open by default)
│  ─────────────────────────────────────────  │
│  Location     📍 Wine Fridge                │
│  Bottle size  750 ml                        │
│  Country      France                        │
│  Region       Burgundy                      │
│  Drink window 2022 – 2028                   │
├─────────────────────────────────────────────┤
│  PURCHASE INFO                              │  ← Collapsible (collapsed if all empty)
│  ─────────────────────────────────────────  │
│  Date         2023-04-15                    │
│  Source       Wine.com                      │
│  Price        $89.00                        │
├─────────────────────────────────────────────┤
│  PERSONAL NOTES                             │  ← Collapsible (hidden if empty)
│  ─────────────────────────────────────────  │
│  "Excellent structure, needs time to open." │
├─────────────────────────────────────────────┤
│  TASTING NOTES                    [+ Add]   │  ← Section header + CTA → /wines/[id]/tasting-notes/new
│  ─────────────────────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2026-04-12               ★★★★★  94pt   ││  ← date + rating
│  │ Would buy again: Yes                    ││
│  │ Occasion: Tuesday dinner                ││
│  │ Aroma: Dark cherry, graphite, violet    ││  ← filled sensory fields only
│  │ Flavor: Rich, structured, long finish   ││
│  │ Guest feedback: —                       ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2025-11-20               ★★★★☆  88pt   ││
│  │ Would buy again: Maybe                  ││
│  │ Occasion: —                             ││
│  │ Aroma: Tight on opening                 ││
│  └─────────────────────────────────────────┘│
│                                             │
│  [Empty state if no notes:]                 │
│  No tasting notes yet. [Add Tasting Note →] │
│                                             │
├─────────────────────────────────────────────┤
│  BOTTLE HISTORY                             │  ← Append-only event log
│  ─────────────────────────────────────────  │
│  2026-04-12  Opened/Decanting               │
│              "Decanting for Tuesday dinner" │
│                                             │
│  2025-11-20  Consumed                       │
│              —                              │
│                                             │
├─────────────────────────────────────────────┤
│  ─────────────────────────────────────────  │
│  [Delete Wine]                              │  ← Destructive; triggers confirmation dialog
│                                             │
└─────────────────────────────────────────────┘
```

---

### Quantity Control States

| State | [−] Button | [+] Button | Badge |
|-------|-----------|-----------|-------|
| qty > 0 | Enabled (dark) | Enabled | Readiness badge |
| qty = 0 | Disabled (grey, not tappable) | Enabled | CELLAR EMPTY badge |
| qty = 0 + Location Unknown | Disabled | Enabled | Both badges stacked |

---

### Decrement Modal (Log Bottle Event)

```
┌─────────────────────────────────────────────┐
│ LOG BOTTLE EVENT                         [×]│
├─────────────────────────────────────────────┤
│  Select event type:                         │
│                                             │
│  ● Consumed                                 │
│    Opened and finished the bottle           │
│                                             │
│  ○ Gifted                                   │
│    Given to someone as a gift               │
│                                             │
│  ○ Opened/Decanting                         │
│    Opened but not fully consumed yet        │
│    (No tasting note prompt will appear)     │
│                                             │
│  Note (optional, max 1000 chars):           │
│  ┌─────────────────────────────────────────┐│
│  │                                         ││
│  └─────────────────────────────────────────┘│
│  0 / 1000                                   │
│                                             │
│  [Cancel]              [Confirm Event]      │
└─────────────────────────────────────────────┘
```

---

### Post-Event Banner (Consumed / Gifted only)

```
┌─────────────────────────────────────────────┐
│ 💬 Would you like to add a tasting note?    │
│    [Add Note →]              [Skip]          │
└─────────────────────────────────────────────┘
```

Banner is non-blocking — user can scroll and interact with page behind it. "Skip" dismisses. "Add Note" navigates to `/wines/[id]/tasting-notes/new`.

---

### Delete Confirmation Dialog

```
┌─────────────────────────────────────────────┐
│ DELETE WINE?                                │
├─────────────────────────────────────────────┤
│ Are you sure you want to delete             │
│ "Gevrey-Chambertin Premier Cru"?            │
│                                             │
│ All tasting notes and bottle events will    │
│ also be deleted. This cannot be undone.     │
│                                             │
│ [Cancel]                   [Delete Wine]    │  ← Delete is red/destructive style
└─────────────────────────────────────────────┘
```

After confirming: redirect to `/cellar`.

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Readiness badge | Below nav header, above wine name |
| Primary | Wine name + producer + vintage | Top content section |
| Primary | Quantity controls (−/count/+) | Prominent box, always visible |
| Secondary | Storage location, drink window | Details section (open) |
| Secondary | Tasting notes list | Mid-page, with [+ Add] CTA |
| Tertiary | Purchase info, personal notes | Collapsible sections |
| Tertiary | Bottle event history | Bottom of page |
| Destructive | Delete Wine | Very bottom, styled as danger |

---

### States (Wine Detail Page)

| State | Appearance |
|-------|-----------|
| **Default** | Full info, quantity > 0, badge shown |
| **Cellar Empty** | CELLAR EMPTY badge replaces readiness; (−) disabled |
| **Location Unknown** | "📍 Location Unknown" in amber in Details section; amber badge near name |
| **No tasting notes** | Empty state with [Add Tasting Note →] CTA |
| **404 (wine not found)** | Standard 404 page: "Wine not found." + [← Back to Cellar] |
| **Loading** | Skeleton layout for all sections |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| ← Back | Nav link | Browser back / → `/cellar` |
| [Edit] | Text link | → `/wines/[id]/edit` |
| [⋯ More] / kebab | Menu | Opens: Edit, Delete |
| [+] Increment | Button (44×44) | PATCH quantity +1; no modal; qty updates |
| [−] Decrement | Button (44×44; disabled at 0) | Opens Log Bottle Event modal |
| [+ Add] (Tasting Notes) | Button | → `/wines/[id]/tasting-notes/new` |
| [Delete Wine] | Danger button | Opens Delete confirmation dialog |
| Post-event banner [Add Note] | Button | → `/wines/[id]/tasting-notes/new` |
| Post-event banner [Skip] | Button | Dismisses banner |
