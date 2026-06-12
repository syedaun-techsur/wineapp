---

## Screen-03: Add Wine `/wines/new`

**Purpose:** Multi-section form to create a new wine record with full structured metadata.  
**User Stories:** US-0.1, US-2.2, US-5.1  
**Features:** F0, F2, F5

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  ADD WINE                                 │
├─────────────────────────────────────────────┤
│                                             │
│  ── REQUIRED FIELDS ──────────────────────  │  ← Section label (JetBrains Mono)
│                                             │
│  Wine Name *                                │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Gevrey-Chambertin Premier Cru      ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Producer / Winery *                        │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Domaine Rossignol-Trapet           ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Vintage Year *                             │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. 2016  (1900–2027)                  ││
│  └─────────────────────────────────────────┘│
│  ! Vintage must be between 1900 and 2027    │  ← Inline error (shown on validation fail)
│                                             │
│  Wine Type *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Select type...                        ▾ ││  ← Dropdown: Red/White/Rosé/Sparkling/Dessert/Fortified
│  └─────────────────────────────────────────┘│
│                                             │
│  Bottle Size *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 750 ml                                ▾ ││  ← Dropdown; 750ml pre-selected (smart default)
│  └─────────────────────────────────────────┘│
│                                             │
│  Quantity *                                 │
│  ┌──────────┐                               │
│  │    1     │  (integer ≥ 0)                │
│  └──────────┘                               │
│                                             │
│  Storage Location *                         │
│  ┌─────────────────────────────────────────┐│
│  │ Select location...                    ▾ ││  ← Populated from DB
│  └─────────────────────────────────────────┘│
│  No locations yet? [Create one →]           │  ← Inline link to /locations (first-use hint)
│                                             │
│  ── DRINKING WINDOW ───────────────────────  │
│                                             │
│  Start Year           End Year              │
│  ┌──────────────┐     ┌──────────────┐      │
│  │ 2022         │     │ 2028         │      │
│  └──────────────┘     └──────────────┘      │
│  (Optional — enables readiness badge)       │
│  ! Start year must be ≤ end year            │  ← Inline error when start > end
│                                             │
│  ── WINE DETAILS ──────────────────────────  │  ← Optional section
│                                             │
│  Grape Varieties                            │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Pinot Noir                         ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Country                Region              │
│  ┌──────────────────┐  ┌──────────────────┐ │
│  │ France           │  │ Burgundy          │ │
│  └──────────────────┘  └──────────────────┘ │
│                                             │
│  ── PURCHASE INFO ─────────────────────────  │  ← Optional section
│                                             │
│  Purchase Date                              │
│  ┌─────────────────────────────────────────┐│
│  │ YYYY-MM-DD                              ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Source / Merchant                          │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Wine.com                           ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Price Paid ($)                             │
│  ┌──────────────┐                           │
│  │ 0.00         │                           │
│  └──────────────┘                           │
│                                             │
│  ── PERSONAL NOTES ────────────────────────  │  ← Optional section
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │                                         ││
│  │                                         ││
│  └─────────────────────────────────────────┘│
│  0 / 5000 characters                        │
│                                             │
├─────────────────────────────────────────────┤
│                [Cancel]  [Save Wine]         │  ← Save = gold accent; Cancel = secondary
└─────────────────────────────────────────────┘
```

---

### Field Groupings & Sections

| Section | Fields | Required? |
|---------|--------|-----------|
| REQUIRED FIELDS | Name, Producer, Vintage Year, Wine Type, Bottle Size, Quantity, Storage Location | All required |
| DRINKING WINDOW | Start Year, End Year | Optional; if provided, start ≤ end |
| WINE DETAILS | Grape Varieties, Country, Region | Optional |
| PURCHASE INFO | Purchase Date, Source, Price | All optional |
| PERSONAL NOTES | Free text | Optional |

---

### Validation Rules (displayed inline, no page reload)

| Field | Validation | Error Message |
|-------|-----------|---------------|
| Name | Required; 1–255 chars | "Wine name is required" |
| Producer | Required; 1–255 chars | "Producer is required" |
| Vintage Year | Required; integer 1900–current+1 | "Vintage must be between 1900 and [year]" |
| Wine Type | Required; one of enum | "Please select a wine type" |
| Bottle Size | Required; one of enum | "Please select a bottle size" |
| Quantity | Required; integer ≥ 0 | "Quantity must be 0 or more" |
| Storage Location | Required; valid location ID | "Please select a storage location" |
| Drink Window Start | Optional; if set: 1900–2200, ≤ end | "Start must be before or equal to end year" |
| Drink Window End | Optional; if set: 1900–2200, ≥ start | "End must be after or equal to start year" |

---

### States

| State | Appearance |
|-------|-----------|
| **Default (empty form)** | All fields empty; 750ml pre-selected; placeholder text visible |
| **Validation error** | Red border on offending field; inline error text below field; form stays in place |
| **Submitting** | [Save Wine] button shows spinner; disabled during request |
| **Success** | Redirect to `/wines/[new_id]` |
| **No locations exist** | Location dropdown empty + inline hint link to `/locations` |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| All text inputs | Input | Validate on blur + on submit |
| Wine Type | Dropdown | 6 options; no free text |
| Bottle Size | Dropdown | 6 standard sizes; 750ml default |
| Storage Location | Dropdown | Populated from DB; empty state shows hint |
| [Create one →] | Inline link | → `/locations` (opens in same tab) |
| Vintage Year | Number input | Min 1900, max current+1 |
| Drink Window Start/End | Number inputs | Validate pair relationship |
| [Cancel] | Secondary button | → `/cellar` (or back) |
| [Save Wine] | Primary CTA (gold) | Submit form; inline errors or redirect |
