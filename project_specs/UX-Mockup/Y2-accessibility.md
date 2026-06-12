---

## Accessibility Notes

**Standard:** WCAG 2.1 AA  
**Reference:** PRD NFR-2 — all interactive elements keyboard-navigable; tap targets ≥ 44 × 44 px

---

### Color Contrast

All text and UI elements must meet WCAG AA contrast ratios (4.5:1 for normal text, 3:1 for large text / UI components).

| Foreground | Background | Ratio | Usage | Passes AA? |
|-----------|-----------|-------|-------|-----------|
| `#1A1A1A` | `#FAFAF7` (Bone) | 18.8:1 | Body text on surface | ✓ AAA |
| `#FAFAF7` | `#0A0A0A` (Black) | 18.8:1 | Text on dark nav | ✓ AAA |
| `#0A0A0A` | `#FBCA5C` (Gold) | 9.4:1 | CTA button text on gold | ✓ AAA |
| `#FFFFFF` | `#22C55E` (Drink Now green) | 2.7:1 | White text on green badge | ⚠ Fails — use `#1A3A1A` on badge |
| `#FFFFFF` | `#3B82F6` (Hold blue) | 3.0:1 | White text on blue badge | ⚠ Borderline — use `#0A1A3A` dark text |
| `#FFFFFF` | `#EF4444` (Past Window red) | 3.6:1 | White text on red badge | ✓ AA for large text |
| `#1A1A1A` | `#F59E0B` (Approaching amber) | 4.2:1 | Dark text on amber | ✓ AA (large text) |
| `#1A1A1A` | `#9CA3AF` (No Window grey) | 4.0:1 | Dark text on grey | ✓ AA (large text) |

**Recommendation for badges:** Use dark text (`#1A1A1A`) on all colored badge backgrounds except deep dark colors. Badge text in JetBrains Mono uppercase at ≥ 11px qualifies as "large text" (bold + ≥ 14px) for 3:1 threshold.

**Error text:** Red errors must use `#B91C1C` (dark red) on white/bone background — not the badge red `#EF4444` which doesn't pass on light backgrounds.

---

### Keyboard Navigation

All interactive elements must be reachable and operable via keyboard:

| Element | Keyboard Behavior |
|---------|------------------|
| Nav links | Tab to focus; Enter to navigate |
| Hamburger menu | Tab to focus; Enter/Space to open; Escape to close |
| Wine cards (list) | Tab to focus card; Enter to navigate to detail |
| [+] / [−] quantity buttons | Tab to focus; Enter/Space to activate; [−] disabled state: not tabbable when qty=0 |
| Modal (decrement, delete, confirmation) | Focus trapped inside modal on open; Escape to close (= Cancel); Tab cycles within modal |
| Filter panel (mobile overlay) | Focus trapped; Escape to close |
| Dropdown selects | Native `<select>` for all dropdowns (Wine Type, Bottle Size, Location, Sort) |
| Star rating | Radio buttons; arrow keys to move between stars |
| Filter chips [×] | Tab to each chip's dismiss button; Enter/Space to dismiss |
| [Clear all filters] | Tab to focus; Enter to activate |
| Rename inline input | Tab to [✎] to focus; Enter to activate edit mode; Tab within row; Enter to save; Escape to cancel |
| Date input | Native `<input type="date">` for browser-native calendar |

---

### ARIA Labels & Roles

| Element | ARIA Attribute |
|---------|---------------|
| Hamburger button | `aria-label="Open navigation menu"` / `aria-expanded` |
| [−] Decrement (disabled) | `aria-disabled="true"` `aria-label="Decrease quantity (disabled — no bottles remaining)"` |
| [+] Increment | `aria-label="Increase quantity"` |
| Filter chips [×] | `aria-label="Remove [filter value] filter"` |
| [Clear all filters] | `aria-label="Clear all active filters"` |
| Readiness badge | `role="status"` `aria-label="Readiness: Drink Now"` (screen reader gets the label, not just color) |
| Delete confirmation dialog | `role="dialog"` `aria-modal="true"` `aria-labelledby="dialog-title"` |
| Decrement modal | `role="dialog"` `aria-modal="true"` `aria-labelledby="modal-title"` |
| Post-event banner | `role="status"` `aria-live="polite"` |
| Location Unknown badge | `aria-label="Location Unknown — please assign a storage location"` |
| Cellar Empty badge | `aria-label="Cellar empty — no bottles remaining"` |
| Tasting note section (append-only) | Notes: no edit/delete buttons present; no ARIA needed beyond section label |
| Form error messages | `aria-describedby` on input linking to error `<p>` with `role="alert"` |
| Toast notifications | `role="status"` `aria-live="polite"` |
| Loading skeleton areas | `aria-busy="true"` `aria-label="Loading..."` |

---

### Screen Reader Considerations

1. **Readiness badges:** Color alone is not sufficient. Each badge must have a text label ("DRINK NOW", "HOLD", etc.) that is readable by screen readers. The color is supplementary. The `aria-label` on the badge container communicates the full readiness status.

2. **Wine cards in cellar list:** Each card should be a `<article>` or `<li>` with an implicit or explicit label combining wine name + vintage for screen reader announcement. Avoid announcing quantity and all metadata as a flat string — use visually hidden grouping labels.

3. **Quantity update (no page reload):** When quantity changes after increment/decrement, an `aria-live="polite"` region must announce the new quantity: "Quantity updated: 3 bottles."

4. **Modal focus management:** When a modal opens, focus moves to the first interactive element within the modal (the event type radio group or the Cancel button). When modal closes (Cancel or after Confirm), focus returns to the element that triggered it (the [−] button).

5. **Form field associations:** Every `<input>` and `<textarea>` must have an associated `<label>` via `for`/`id` pairing. No placeholder-only labeling.

6. **Horizontal scroll shelves (Drink Now):** Must be keyboard-accessible. The shelf container should have `tabindex="0"` with arrow-key scroll support, or each card must be individually tabbable.

7. **Filter state changes:** When filters update the wine list, the result count region must announce the change: `aria-live="polite"` on the "Showing N of M wines" element.

---

### Focus Indicators

- All focusable elements must have a visible focus ring
- Focus ring: `2px solid #FBCA5C` (Gold accent) on dark backgrounds; `2px solid #0A0A0A` on light backgrounds
- No `outline: none` unless replaced with a custom indicator that meets 3:1 contrast ratio
- Focus ring must be visible against both the background color and the element's own color

---

### Motion & Animation

- `prefers-reduced-motion`: When set, disable shimmer/skeleton animations; disable card hover scale transitions; keep only instant state changes
- No auto-advancing carousels or time-limited UI (the post-event banner does not auto-dismiss — it requires user interaction)
- Toast notifications auto-dismiss after 3 seconds but are non-critical; screen readers read them via `aria-live="polite"`

---

### Form Accessibility Checklist

Per screen:

- [ ] All inputs have associated `<label>` elements (not placeholder-only)
- [ ] Required fields marked with `*` AND `aria-required="true"`
- [ ] Error messages linked via `aria-describedby`; error region uses `role="alert"`
- [ ] Character count (e.g., "0 / 1000") is readable: `aria-live="polite"` on count element
- [ ] Dropdown `<select>` elements use native browser control (keyboard accessible by default)
- [ ] Radio groups wrapped in `<fieldset>` + `<legend>` (Would Buy Again, Rating scale, Event type)
- [ ] Date input: native `<input type="date">` with explicit `<label>`
- [ ] Submit button text is descriptive ("Save Wine", "Save Changes", "Save Note") — not just "Submit"
