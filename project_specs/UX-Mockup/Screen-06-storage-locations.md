---

## Screen-06: Storage Locations `/locations`

**Purpose:** Create, rename, and delete named storage locations. Also hosts the rating scale setting.  
**User Stories:** US-2.1, US-2.2, US-2.3, US-4.3  
**Features:** F2, F4

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  STORAGE LOCATIONS                        │
├─────────────────────────────────────────────┤
│                                             │
│  ── ADD LOCATION ──────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────┐[+]│
│  │ New location name...                │   │  ← Inline input; [+] or Enter to create
│  └─────────────────────────────────────┘   │
│  ! A location with that name already exists │  ← Inline error (duplicate)
│  ! Location name is required                │  ← Inline error (empty)
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── MY LOCATIONS ──────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Basement Rack A              14 wines   ││  ← Location name + wine count
│  │                          [✎] [Delete]   ││  ← Rename icon + Delete button
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Kitchen Fridge                3 wines   ││
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Wine Fridge                   8 wines   ││
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Off-site Storage               0 wines  ││  ← 0 wines — can still be deleted
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── SETTINGS ──────────────────────────────  │
│                                             │
│  Rating Scale                               │
│  ● 5-star (1–5 ★)                           │
│  ○ 100-point (1–100)                        │
│                                             │
│  Changes take effect immediately for new    │
│  tasting notes. Existing ratings are not    │
│  converted.                                 │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Inline Rename State

When user taps the [✎] rename icon, the location row switches to edit mode:

```
┌─────────────────────────────────────────────┐
│ ┌─────────────────────────────┐  14 wines   │
│ │ Basement Rack A             │             │  ← Editable input; pre-filled
│ └─────────────────────────────┘             │
│                         [✓ Save] [✗ Cancel] │
└─────────────────────────────────────────────┘
```

- Press Enter or [✓ Save] to confirm rename
- [✗ Cancel] reverts to read-only display
- Duplicate name check fires on save; inline error appears if duplicate

---

### Delete Confirmation Dialog

```
┌─────────────────────────────────────────────┐
│ DELETE LOCATION?                            │
├─────────────────────────────────────────────┤
│ Delete "Basement Rack A"?                   │
│                                             │
│ Wines assigned to this location will be     │
│ marked as Location Unknown.                 │
│                                             │
│ [Cancel]              [Delete Location]     │  ← Delete styled as danger
└─────────────────────────────────────────────┘
```

After deletion:
- Location removed from list
- If `affected_wines > 0`: banner appears: **"14 wines are now marked Location Unknown."**
- Dashboard warning banner will appear on next load of `/`

---

### Post-Deletion Banner

```
┌─────────────────────────────────────────────┐
│ ⚠ 14 wines are now marked Location Unknown. │
│   [View in cellar →] links to /cellar       │
│                              [×] dismiss    │
└─────────────────────────────────────────────┘
```

---

### Empty State (No Locations)

When the user has no storage locations yet:

```
┌─────────────────────────────────────────────┐
│                                             │
│            🏚                               │
│                                             │
│    No storage locations yet.                │
│                                             │
│    Create your first location to start      │
│    organizing your cellar.                  │
│                                             │
│    ┌─────────────────────────────────┐[+]  │
│    │ Name your first location...     │     │
│    └─────────────────────────────────┘     │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Add Location input | Top of content — immediate action |
| Primary | Location list with wine counts | Main body |
| Secondary | Rename / Delete controls | Inline with each location row |
| Tertiary | Rating Scale setting | Bottom section |

---

### States

| State | Appearance |
|-------|-----------|
| **Default** | Location list with wine counts; Add input at top |
| **No locations** | Onboarding empty state (see above) |
| **Rename in progress** | Row switches to editable input; Save/Cancel buttons |
| **Duplicate name error** | Inline error below input: "A location with that name already exists" |
| **Delete confirming** | Confirmation dialog (modal overlay) |
| **Post-delete (wines affected)** | Yellow banner: "N wines are now marked Location Unknown." |
| **Post-delete (no wines)** | Location removed; no banner |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| New location name input | Text input | Enter to create; [+] button to submit |
| [+] Create button | Submit | POST /api/locations; inline error or add to list |
| [✎] Rename icon | Button (44×44) | Switches row to edit mode |
| [✓ Save] (rename) | Button | PUT /api/locations/[id]; inline error or update |
| [✗ Cancel] (rename) | Button | Reverts row to read-only |
| [Delete] | Danger button (44×44) | Opens delete confirmation dialog |
| [Delete Location] (dialog) | Confirm button | DELETE /api/locations/[id]; updates list + banner |
| [Cancel] (dialog) | Secondary button | Closes dialog; no change |
| Rating Scale radio (5-star) | Radio | PUT /api/settings/rating-system; immediate effect |
| Rating Scale radio (100-point) | Radio | PUT /api/settings/rating-system; immediate effect |
| [View in cellar →] (post-delete banner) | Link | → `/cellar` |
| [×] (post-delete banner) | Dismiss | Hides banner |
