---

## Flow-03: Post-Opening Tasting Note

**Trigger:** Claire opens a bottle, decants it, and wants to log a structured note  
**Journeys:** JRN-02.2  
**User Stories:** US-1.2, US-1.3, US-4.1, US-4.2, US-4.3  
**Personas:** Claire (PER-02)  
**Time target:** Under 90 seconds for a complete note

```
[/cellar] Search "Gevrey"
      │
      └──▶ [/wines/[id]] Wine Detail
                │
                │  (−) Decrement button tapped
                │
                ▼
        [Modal: Log Bottle Event]
                │
                │  ● Consumed
                │  ● Gifted
                │  ● Opened/Decanting  ← Claire selects this
                │
                │  Optional note: "Decanting for Tuesday dinner"
                │  [Confirm]  [Cancel]
                │
                └── Confirm
                        │
                        │  NOTE: No tasting note prompt for Opened/Decanting
                        │  (US-1.3: prompt only for Consumed/Gifted)
                        │
                        ▼
                [/wines/[id]] — quantity decremented
                        │
                        │  Claire manually taps "Add Tasting Note" CTA
                        │  (on wine detail, in tasting notes section)
                        │
                        └──▶ [/wines/[id]/tasting-notes/new]
                                    │
                                    │  Header: "2016 Gevrey-Chambertin"
                                    │
                                    │  Date tasted (required): [today auto-filled]
                                    │  Appearance: [text]
                                    │  Aroma: [text]
                                    │  Flavor: [text]
                                    │  Finish: [text]
                                    │  Rating: [91] / 100  ← 100pt scale shown
                                    │  Would buy again: ○ Yes  ○ No  ● Maybe
                                    │  Occasion: "Tuesday dinner"
                                    │  Guest feedback: (empty)
                                    │
                                    │  [Save Note]  [Cancel]
                                    │
                                    ├── Validation fails ──▶ Inline error (date required)
                                    │
                                    └── Save success
                                                │
                                                ▼
                                    [/wines/[id]] — note appears at top of list
                                                │
                                                │  Rating "91/100" shown on detail + card
                                                │  Toast: "Note saved" (brief)
```

**Steps:**

1. **Find the wine.** Search "Gevrey" in `/cellar`. One tap to detail page.

2. **Log Opened/Decanting.** Use (−) decrement modal; select "Opened/Decanting". No post-event tasting note prompt (per US-1.3 — prompt is Consumed/Gifted only).

3. **Manually trigger tasting note.** Claire taps "Add Tasting Note" in the tasting notes section on the wine detail page. This takes her to `/wines/[id]/tasting-notes/new`.

4. **Fill the form.** All four sensory fields visible without scrolling on tablet. Date auto-filled to today. Rating input labeled clearly ("91 / 100" or "★★★★☆") based on configured scale. Occasion and Guest Feedback fields accessible in same scroll group.

5. **Save and verify.** Redirect to `/wines/[id]`. Note appears at top of tasting history. Rating visible on wine card in cellar list.

**Scale display rule:** Rating input shows "out of 5" stars or "out of 100" numeric input depending on `app_settings.rating_system`. The scale label is always visible adjacent to the input field.

**Exit Points:**
- `/wines/[id]` (note saved — success)
- `/wines/[id]` (Cancel tapped — no note created)
