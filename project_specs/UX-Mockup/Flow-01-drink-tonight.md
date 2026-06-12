---

## Flow-01: What Should I Drink Tonight?

**Trigger:** User opens app, wants to pick a bottle to open for dinner  
**Journeys:** JRN-01.2  
**User Stories:** US-1.1, US-1.2, US-1.3, US-3.1, US-5.1, US-6.2  
**Personas:** Marcus (PER-01)  
**Time target:** Under 90 seconds from app open to bottle in hand + event logged

```
[/] Dashboard
      │
      │  Drink Now shelf visible above the fold
      │  Storage location shown ON the shelf card (no tap needed)
      │
      ├──▶ User spots bottle on shelf; storage location read ──▶ [Physical: retrieve bottle]
      │
      └──▶ OR: User needs to confirm — taps into [/cellar]
                │
                │  Search input auto-focused
                │  Types "Côtes" — debounced 200ms
                │  Result card shows: name + location + badge
                │
                └──▶ Taps wine card ──▶ [/wines/[id]] Wine Detail
                                              │
                                              │  (−) Decrement button tapped
                                              │
                                              ▼
                                      [Modal: Log Bottle Event]
                                              │
                                              │  Select event type:
                                              │    ○ Consumed   ← user selects
                                              │    ○ Gifted
                                              │    ○ Opened/Decanting
                                              │  Optional note textarea
                                              │  [Confirm]  [Cancel]
                                              │
                                              ├── Cancel ──▶ Modal closes; no change
                                              │
                                              └── Confirm
                                                      │
                                                      │  Quantity decrements (no reload)
                                                      │  Event logged to history
                                                      │
                                                      ▼
                                              [Post-Event Banner] (Consumed/Gifted only)
                                              "Would you like to add a tasting note?"
                                              [Add Note]  [Skip]
                                                      │
                                                      ├── Skip ──▶ Banner dismissed; stay on detail
                                                      │
                                                      └── Add Note ──▶ [/wines/[id]/tasting-notes/new]
```

**Steps:**

1. **Open dashboard.** Drink Now shelf is visible without scrolling on 375 px. Cards show wine name, vintage, producer, and **storage location** — key detail Marcus needs before walking to the rack.

2. **Spot the bottle.** Shelf sorted by `drink_window_end` ascending — soonest-expiring first. Marcus sees the Côtes du Rhône, reads "Basement Rack A" on the card.

3. **Optional cellar search.** If Marcus can't find it on the shelf, he taps "My Cellar" → search auto-focuses → types the wine name → card shows location inline.

4. **Log consumption.** From wine detail, tap (−). Modal opens — 3 choices for event type. Marcus selects "Consumed", optionally adds a note, taps Confirm. Quantity updates immediately (no page reload).

5. **Optional tasting note.** Non-blocking banner appears after Consumed or Gifted events. One tap to dismiss ("Skip"). Does not block the page.

**Decision Points:**
- If quantity = 0, the (−) button is disabled. No modal appears.
- Banner only appears for Consumed or Gifted — NOT for Opened/Decanting.

**Exit Points:**
- `/wines/[id]` (stayed on detail after Skip)
- `/wines/[id]/tasting-notes/new` (chose Add Note)
