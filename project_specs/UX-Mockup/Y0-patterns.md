---

## Interaction Patterns

### Pattern: Inline Validation

**When to use:** All form fields with validation constraints  
**Behavior:**
- Validate on blur (when field loses focus) — not on every keystroke
- Validate again on form submit
- Error message appears **below the field**, in red, as a short sentence
- Error clears when user corrects the value (on next blur or as they type after first submit attempt)
- No toast notifications for form validation errors — they must be co-located with the field

**Error message style:**
```
┌─────────────────────────────────────────────┐
│ Vintage Year *                              │
│ ┌─────────────────────────────────────────┐│
│ │ 1850                                    ││  ← Red border
│ └─────────────────────────────────────────┘│
│ ! Vintage must be between 1900 and 2027    │  ← Red text, small, below field
└─────────────────────────────────────────────┘
```

**Examples:** Add Wine form (all required fields), Edit Wine form, Tasting Note form (date_tasted), Add Location input

---

### Pattern: Confirmation Dialog

**When to use:** Any destructive or irreversible action  
**Behavior:**
- Modal overlay; blocks interaction with page behind it
- Header names the action ("DELETE WINE?" / "DELETE LOCATION?")
- Body explains consequences (cascade delete, Location Unknown flagging)
- Two buttons: [Cancel] (secondary, left) and [Confirm Action] (danger/primary, right)
- Clicking outside dialog or pressing Escape = Cancel
- Clicking Cancel closes dialog; no change
- Clicking Confirm executes action; shows loading state on button; redirects or updates list

**Used for:**
1. Delete Wine (→ cascade to events + notes → redirect to `/cellar`)
2. Delete Location (→ NULL wine locations → banner if affected > 0)

---

### Pattern: Dismissible Banner

**When to use:** System-level warnings and post-action feedback that are non-blocking  
**Behavior:**
- Full-width bar below nav header
- Has a [×] dismiss button on the right
- Amber background for warnings; green for success
- Persists until dismissed or until the condition resolves (e.g., Location Unknown count returns to 0 on next load)
- Never blocks form submission or navigation

**Types:**
1. **Location Unknown warning** (Amber) — on dashboard and cellar list when any wines have NULL location
2. **Post-deletion feedback** (Amber) — "N wines are now marked Location Unknown" on `/locations`
3. **Post-event feedback** — "Would you like to add a tasting note?" (see Post-Event Prompt pattern)

---

### Pattern: Post-Event Tasting Note Prompt

**When to use:** Immediately after a Consumed or Gifted bottle event is confirmed  
**NOT shown for:** Opened/Decanting events  
**Behavior:**
- Non-blocking inline banner appears below the quantity controls on wine detail page
- The user can scroll past it, interact with the page, or dismiss it without any consequence
- Two actions: [Add Note] → navigates to `/wines/[id]/tasting-notes/new`; [Skip] → dismisses banner
- Banner disappears on navigate-away regardless of choice

```
┌─────────────────────────────────────────────┐
│ 💬 Would you like to add a tasting note?    │
│    [Add Note →]              [Skip]          │
└─────────────────────────────────────────────┘
```

---

### Pattern: Quantity Controls (Increment / Decrement)

**When to use:** Wine detail page quantity management  
**Behavior:**
- [+] and [−] are large tap targets (≥ 44 × 44 px)
- [−] is visually disabled (grey, no pointer, aria-disabled) when quantity = 0
- [+] has no upper limit displayed but server soft-cap at 9999
- Tapping [+]: immediate PATCH request; quantity updates without page reload
- Tapping [−] when qty > 0: opens Decrement Modal (never directly decrements)
- After Decrement Modal confirms: quantity display updates without reload

**Quantity display:**
```
[−]    2 bottles    [+]
```
- Number is the `quantity` integer
- "bottle" / "bottles" singular/plural

---

### Pattern: Horizontal Scroll Shelf

**When to use:** Drink Now shelf on dashboard  
**Behavior:**
- Cards laid out in a horizontal row, overflow-x: scroll
- Touch/swipe to scroll on mobile; scrollbar on desktop
- Card width: ~240 px on 375 px viewport → ~1.5 cards visible (scroll affordance is visible)
- "See all →" link at section header for overflow discovery
- No pagination — all Drink Now wines are in the shelf; sorted by `drink_window_end` ASC

---

### Pattern: Filter Chip Row

**When to use:** Active filters display on `/cellar`  
**Behavior:**
- Each active filter value shows as a pill badge: `[Value ×]`
- Tapping [×] removes that single filter; list updates immediately
- [Clear all] button resets all filters + search input
- If no filters are active, the chip row is hidden (not shown as an empty row)
- Chip row scrolls horizontally if many chips active

```
[Burgundy ×]  [Drink Now ×]  [Red ×]  [Clear all]
```

---

### Pattern: Skeleton Loading States

**When to use:** Initial page load while server data is fetching  
**Behavior:**
- Bone-colored (`#FAFAF7`) blocks with animated shimmer replace content areas
- Stat cards: 4 skeleton rectangles in a row
- Wine cards: 3 skeleton card shapes stacked
- Shelf: 2 skeleton card shapes side by side
- No spinner overlay on entire page — skeletons communicate structure while loading
- Transition from skeleton → content is instant (no fade); server components hydrate fast

---

### Pattern: Toast Notification

**When to use:** Brief success confirmation after non-redirecting saves  
**Behavior:**
- Appears bottom-center of viewport (≥ 44 px tall, ≥ 200 px wide)
- Auto-dismisses after 3 seconds
- "Saved" or "[Action] successful" — never for errors (errors are inline)
- Does not block interaction

**Used for:**
- Rating scale change saved on `/locations`
- Quantity increment success
- Location rename saved

---

### Pattern: Empty States

Each section or page with potentially empty content has a designed empty state:

| Context | Empty State Copy | CTA |
|---------|-----------------|-----|
| Dashboard — no wines | "Your cellar is empty. Add your first wine to get started." | [Add Your First Wine →] → `/wines/new` |
| Dashboard — Drink Now shelf empty | "No wines in drinking window yet." | [Browse Cellar] → `/cellar` |
| Cellar — no wines match filters | "No wines match your filters." | [Clear all filters] |
| Cellar — collection empty | "Your cellar is empty." | [Add Your First Wine →] → `/wines/new` |
| Wine Detail — no tasting notes | "No tasting notes yet." | [Add Tasting Note →] → `/wines/[id]/tasting-notes/new` |
| Locations — no locations | "No storage locations yet. Create your first location." | Inline input |
