---

## Responsive Considerations

### Breakpoints

| Breakpoint | Width | Name | Layout |
|-----------|-------|------|--------|
| Mobile | 375 px – 767 px | xs/sm | Single column; hamburger nav; bottom-sheet filter panels |
| Tablet | 768 px – 1023 px | md | Single column with wider content; sidebar filter on cellar |
| Desktop | ≥ 1024 px | lg+ | Persistent left sidebar nav; two-column sections on dashboard |

---

### Mobile (375 px — Primary Target)

**Navigation:**
- Hamburger icon top-left; tapping opens a slide-in drawer with full nav links
- Drawer: full-height, 280 px wide; darkened overlay on content behind
- Nav links: Dashboard, My Cellar, Add Wine, Locations
- Drawer closes on link tap or on overlay tap

**Dashboard:**
- Stat cards: horizontal scroll row (4 cards, ~140 px each; 2.5 visible)
- Drink Now shelf: horizontal scroll (card width 240 px, 1.5 visible)
- By Type / By Region: stacked vertically (not side-by-side)
- By Decade: full-width bar chart
- Recently Added / Consumed / Highest Rated: stacked vertical lists

**Cellar List:**
- Full-width single-column card stack
- Filter buttons: horizontal scroll row of pill buttons below search
- Filter panel: full-screen bottom sheet overlay (slides up); [Apply] and [Clear] at bottom of sheet
- Sort: dropdown below filter pills

**Wine Detail:**
- Single column; all sections stacked
- Quantity controls: centered; [−] and [+] are 60×60 px on mobile (larger than 44 px minimum)
- Tasting notes and bottle history: full-width cards, stacked

**Forms (Add Wine, Edit Wine, Tasting Note):**
- Single column; label above input (not inline)
- Section separators (JetBrains Mono label + rule line)
- Sticky [Save / Cancel] button row at bottom on mobile (fixed to viewport bottom when form is long)

**Storage Locations:**
- Single column list
- Add input + button stacked (button full-width below input on very narrow viewports)
- Rename inline input replaces the row text; Save/Cancel buttons in the row

---

### Tablet (768 px – 1023 px)

**Navigation:**
- Hamburger still used at this breakpoint; drawer same as mobile

**Dashboard:**
- Stat cards: all 4–5 visible in a row (wider viewport)
- By Type + By Region: side-by-side two columns (same as desktop)
- Recently Added + Recently Consumed: side-by-side two columns

**Cellar List:**
- Filter panel becomes a persistent sidebar (240 px) on the left; main list on the right
- Wine cards: still single-column but wider; can show more metadata per row inside card

**Forms:**
- Country + Region inputs: side-by-side (two columns) on tablet+
- Purchase Date + Source + Price: can be 2-column on tablet+

---

### Desktop (≥ 1024 px)

**Navigation:**
- Persistent left sidebar (220 px wide)
- Logo / app name at top of sidebar
- Nav links with icons: Dashboard, My Cellar, Add Wine, Locations
- [+ Add Wine] button at bottom of sidebar

**Dashboard:**
- Main content area: remaining width after 220 px sidebar
- Stat cards: all in one row, equal-width
- Drink Now shelf: wider cards, more cards visible before scrolling
- By Type + By Region: true two-column grid
- Recently Added + Recently Consumed: side-by-side
- Highest Rated: full-width table

**Cellar List:**
- Persistent left filter panel (240 px); wine cards fill remaining width
- Wine cards: can switch to grid layout (2 columns) at ≥ 1200 px

**Wine Detail:**
- Two-column layout: left column = wine metadata + quantity; right column = tasting notes + bottle history
- Modals and dialogs: centered with max-width 480 px; darkened overlay

**Forms:**
- Max-width 640 px; centered in content area
- Two-column field layout for short fields (Country + Region, Drink Window Start + End)
- Sticky save bar not needed on desktop (form visible in full)

---

### Touch Target Sizes

Per WCAG 2.1 and PRD NFR-2: **all interactive elements ≥ 44 × 44 px**.

| Element | Mobile size | Desktop size |
|---------|-----------|-------------|
| Quantity [+] / [−] | 60 × 60 px | 44 × 44 px |
| Filter chip [×] | 44 × 44 px (tap area) | 24 × 24 px (pointer) |
| [✎] Rename icon | 44 × 44 px | 32 × 32 px |
| [Delete] button | 44 × 44 px minimum | 44 × 44 px |
| Nav links | 48 px height | 40 px height |
| Wine card | Full width (tap target is card) | Full width or column |
| Drink Now shelf card | 200 × 140 px minimum | 240 × 160 px |
| Star rating buttons | 44 × 44 px each | 36 × 36 px each |

---

### No Horizontal Scroll Rule

Per PRD NFR-1: **No horizontal scrolling on any page at 375 px viewport width.**

Exceptions (intentional overflow):
- Stat cards row: horizontal scroll (overflow-x: auto; no scrollbar visible)
- Drink Now shelf: horizontal scroll (overflow-x: auto; no scrollbar visible on mobile)
- Active filter chip row: horizontal scroll if many chips

All other content wraps vertically. No fixed-width elements wider than 375 px.
