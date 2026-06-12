---

## Screen-05: Tasting Note Form `/wines/[id]/tasting-notes/new`

**Purpose:** Structured per-wine tasting note form. Partial fills accepted. Occasion and Guest Feedback are above the fold so social users (Jordan) don't have to wade through sensory fields first.  
**User Stories:** US-4.1, US-4.3, US-1.3  
**Features:** F4, F1

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  ADD TASTING NOTE                         │
│    Gevrey-Chambertin Premier Cru · 2016     │  ← Wine name + vintage (context always visible)
├─────────────────────────────────────────────┤
│                                             │
│  ── WHEN & CONTEXT ────────────────────────  │  ← Above the fold section
│                                             │
│  Date Tasted *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 2026-06-12  (today)                     ││  ← Pre-filled to today; date picker
│  └─────────────────────────────────────────┘│
│  ! Date tasted is required                  │  ← Inline error if submitted without
│  ! Tasting date cannot be in the future     │  ← Inline error if future date
│                                             │
│  Occasion                                   │  ← ABOVE THE FOLD — for Jordan (PER-03)
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Marco's birthday dinner            ││
│  └─────────────────────────────────────────┘│
│  0 / 255 characters                         │
│                                             │
│  Guest Feedback                             │  ← ABOVE THE FOLD — for Jordan (PER-03)
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Marco loved it — earthy, structured││
│  │ reminded him of his Italian trip        ││
│  └─────────────────────────────────────────┘│
│  0 / 2000 characters                        │
│                                             │
│  Would Buy Again                            │
│  ○ Yes   ○ No   ○ Maybe                     │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── RATING ────────────────────────────────  │
│                                             │
│  Rating  (optional)                         │
│                                             │
│  [5-star scale:]                            │
│  ○ ★ ☆ ☆ ☆ ☆  ○ ★★ ☆ ☆ ☆  ○ ★★★ ☆ ☆      │  ← 5-star selector (when scale = 5star)
│  ○ ★★★★ ☆    ● ★★★★★                       │
│                                             │
│  [100-point scale:]                         │
│  ┌──────────────┐                           │
│  │ 91           │ / 100                     │  ← Numeric input with "/100" label (when scale = 100pt)
│  └──────────────┘                           │
│  Rating scale: 100-point  [Change →]        │  ← Shows current scale; links to settings on /locations
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── SENSORY NOTES ─────────────────────────  │  ← All optional; below fold on mobile
│                                             │
│  Appearance  (optional)                     │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Deep ruby, violet edge             ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Aroma / Nose  (optional)                   │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Dark cherry, graphite, violet      ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Flavor / Palate  (optional)                │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Rich, structured, silky tannins   ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Finish  (optional)                         │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Long, mineral, persistent          ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
├─────────────────────────────────────────────┤
│  [Cancel]                    [Save Note]     │  ← Save = gold; Cancel = secondary
└─────────────────────────────────────────────┘
```

---

### Field Order Rationale

The form places **When & Context** (Date, Occasion, Guest Feedback) **above the fold** because:

1. **Jordan (PER-03):** Social gift-giver needs Occasion + Guest Feedback without scrolling through four sensory evaluation fields. All sensory fields are optional.
2. **Claire (PER-02):** Prefers to set the date first, then proceed to sensory fields — this order also supports her workflow.
3. **Marcus (PER-01):** Can fill only the date (minimum required) and save; the form accepts partial fills with only `date_tasted`.

The **Rating** section is placed before sensory fields because it's a quick interaction (star tap or number) and reinforces the value of filling sensory notes.

---

### Rating Scale Rendering

| Setting | Input Rendered |
|---------|---------------|
| `5star` | 5 radio buttons styled as star icons; values 1–5 |
| `100pt` | Number input; min=1, max=100; label "/ 100" |

The current rating scale is always labeled near the input. A [Change →] link navigates to `/locations` where the rating scale setting is accessible (per F4-FR-11).

---

### Validation Rules

| Field | Validation | Error |
|-------|-----------|-------|
| Date Tasted | Required; not more than 1 day in future | "Date tasted is required" / "Tasting date cannot be in the future" |
| Rating (5star) | Optional; if provided: integer 1–5 | "Rating must be between 1 and 5" |
| Rating (100pt) | Optional; if provided: integer 1–100 | "Rating must be between 1 and 100" |
| Would Buy Again | Optional; one of yes/no/maybe | — (radio, no free text) |
| All text fields | Optional; max chars enforced | "Must be [N] characters or fewer" |

---

### States

| State | Appearance |
|-------|-----------|
| **Default (from nav)** | Date pre-filled to today; all other fields empty |
| **Triggered from F1 event (Consumed/Gifted)** | Same as default; date pre-filled; wine name context visible |
| **Validation error** | Inline error on date field; form stays; no page reload |
| **Submitting** | [Save Note] button disabled + spinner |
| **Success** | Redirect to `/wines/[id]`; note appears at top of history |
| **Notes are append-only** | No edit/delete controls appear on saved notes anywhere |
| **Scale = 5star** | Star selector shown; numeric input hidden |
| **Scale = 100pt** | Numeric input shown; star selector hidden |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Date Tasted | Date input | Required; max = today; pre-filled to today |
| Occasion | Text input | Optional; max 255 chars; character count shown |
| Guest Feedback | Textarea | Optional; max 2000 chars; character count shown |
| Would Buy Again | Radio group | 3 options: Yes / No / Maybe |
| Rating (5star) | Star radio group | Click to rate 1–5 |
| Rating (100pt) | Number input | 1–100; keyboard-friendly |
| [Change →] (scale) | Inline link | → `/locations` (rating scale settings) |
| Appearance/Aroma/Flavor/Finish | Textareas | Optional; each max 1000 chars |
| [Cancel] | Secondary button | → `/wines/[id]` (no note created) |
| [Save Note] | Primary CTA (gold) | Submit; validation or redirect |
