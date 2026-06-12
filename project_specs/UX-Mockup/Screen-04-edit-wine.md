---

## Screen-04: Edit Wine `/wines/[id]/edit`

**Purpose:** Pre-populated version of the Add Wine form. Same validation rules. Handles "Location Unknown" edge case.  
**User Stories:** US-0.3, US-2.2, US-2.3, US-5.1  
**Features:** F0, F2, F5

---

### Layout (375 px mobile)

The Edit Wine form is **identical in structure** to Screen-03 (Add Wine) with three differences:

1. All fields are **pre-populated** with existing values from the wine record
2. The page header reads "EDIT WINE" with the wine name shown as a subtitle
3. The Location dropdown has a special state for **Location Unknown** wines

```
┌─────────────────────────────────────────────┐
│ ←  EDIT WINE                                │
│    Gevrey-Chambertin Premier Cru            │  ← Wine name shown as context subtitle
├─────────────────────────────────────────────┤
│                                             │
│  ── REQUIRED FIELDS ──────────────────────  │
│                                             │
│  Wine Name *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Gevrey-Chambertin Premier Cru           ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Producer / Winery *                        │
│  ┌─────────────────────────────────────────┐│
│  │ Domaine Rossignol-Trapet                ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Vintage Year *                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2016                                    ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Wine Type *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Red                                   ▾ ││  ← Pre-selected
│  └─────────────────────────────────────────┘│
│                                             │
│  Bottle Size *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 750 ml                                ▾ ││  ← Pre-selected
│  └─────────────────────────────────────────┘│
│                                             │
│  Quantity *                                 │
│  ┌──────────┐                               │
│  │    2     │                               │
│  └──────────┘                               │
│  ! Quantity cannot be less than 0           │  ← Error if user sets < 0
│                                             │
│  Storage Location *                         │
│  ┌─────────────────────────────────────────┐│
│  │ ⚠ Location Unknown                    ▾ ││  ← SPECIAL STATE: Location Unknown selected
│  └─────────────────────────────────────────┘│
│  ⚠ This wine has no location.               │  ← Warning text (amber)
│    Please select a valid location.          │  ← Blocks save until resolved
│                                             │
│  … (rest of form identical to Add Wine) … │
│                                             │
├─────────────────────────────────────────────┤
│  [Cancel]                  [Save Changes]   │
└─────────────────────────────────────────────┘
```

---

### Location Unknown State (F02, US-2.3)

When `storage_location_id = NULL`, the location dropdown shows a special first option:

```
Storage Location *
┌─────────────────────────────────────────────┐
│ ⚠ Location Unknown                        ▾ │
└─────────────────────────────────────────────┘

Available locations:
  ─ ⚠ Location Unknown  ← currently selected (disabled option — cannot re-save as Unknown)
  ─ Basement Rack A
  ─ Kitchen Fridge
  ─ Wine Fridge
```

- "Location Unknown" appears as a **read-only indicator** in the dropdown, not a selectable value for saving
- Form cannot submit until user selects a real location
- Error message: "Please select a valid storage location" shown inline
- User must pick from the list of real locations before [Save Changes] is enabled

---

### Differences from Add Wine Form

| Aspect | Add Wine | Edit Wine |
|--------|---------|-----------|
| Header | "ADD WINE" | "EDIT WINE" + wine name subtitle |
| Fields | Empty | Pre-populated with existing values |
| Location dropdown | Empty or default | Pre-selected to current; Location Unknown state if NULL |
| Submit CTA | "Save Wine" | "Save Changes" |
| Cancel destination | `/cellar` | `/wines/[id]` |
| Success redirect | `/wines/[new_id]` | `/wines/[id]` |
| Quantity validation | ≥ 0 | ≥ 0 (cannot go below 0 even via edit form) |

---

### Validation Rules

All validation rules from Screen-03 (Add Wine) apply identically. Additional rule:

| Field | Edit-specific Validation |
|-------|--------------------------|
| Quantity | Cannot set to < 0 even in edit form; shows error "Quantity cannot be less than 0" |
| Storage Location | If current value is NULL ("Location Unknown"), user must select a real location before saving |

---

### States

| State | Appearance |
|-------|-----------|
| **Default** | All fields pre-populated; form ready to edit |
| **Location Unknown** | Location dropdown shows "⚠ Location Unknown"; warning text visible; save blocked |
| **Validation error** | Inline error on offending fields; same as Add Wine |
| **Submitting** | Save Changes button disabled + spinner |
| **Success** | Redirect to `/wines/[id]` |
| **404 (wine not found)** | "Wine not found." error page |

---

### Interactive Elements

All elements same as Add Wine (Screen-03) with these additions:

| Element | Type | Behavior |
|---------|------|----------|
| Wine name subtitle | Read-only text | Contextual identification of which wine is being edited |
| Location dropdown (Unknown) | Dropdown | "Location Unknown" shown as current; user must select valid option |
| [Cancel] | Secondary button | → `/wines/[id]` (not /cellar) |
| [Save Changes] | Primary CTA (gold) | Submit; inline errors or redirect to `/wines/[id]` |
