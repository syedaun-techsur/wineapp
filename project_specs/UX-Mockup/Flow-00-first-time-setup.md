---

## Flow-00: First-Time Setup

**Trigger:** User opens the app for the first time — collection is empty  
**Journeys:** JRN-01.1  
**User Stories:** US-0.1, US-2.1, US-2.2, US-6.1  
**Personas:** Marcus (PER-01)

```
[/] Dashboard — Empty State
      │
      │  CTA: "Add Your First Wine →"
      │  OR  Nav: Locations
      │
      ├──▶ [/locations] Storage Locations
      │         │
      │         │  "Add Location" inline input
      │         │  User creates "Basement Rack A"
      │         │  User creates "Kitchen Fridge"
      │         │
      │         └──▶ Locations saved; nav to [/wines/new]
      │
      └──▶ [/wines/new] Add Wine Form
                │
                │  Required fields filled
                │  Location dropdown populated ✓
                │  Drinking window set (optional)
                │
                ├── Validation fails ──▶ Inline errors; stay on form
                │
                └── Submit success
                        │
                        ▼
                [/wines/[id]] Wine Detail
                        │
                        │  Readiness badge shown automatically
                        │
                        └──▶ [/cellar] or [/] to verify card & stats
```

**Steps:**

1. **Land on empty dashboard.** User sees onboarding empty state with a clear single CTA ("Add Your First Wine →") and a secondary hint about locations. No clutter — single action.

2. **Create locations first (optional pre-step).** If user navigates to `/locations` first, they create named locations. An inline "Need a location first?" link also appears on the `/wines/new` form pointing to `/locations`.

3. **Fill Add Wine form.** Required fields: name, producer, vintage, type, bottle size, quantity, storage location. Optional: grape, country/region, purchase info, drinking window, notes. Form includes smart defaults (750 ml bottle size pre-selected).

4. **Validation inline.** Required fields validate on blur and on submit. Error messages appear adjacent to offending fields — no toast, no page reload.

5. **Redirect to Wine Detail.** On success, user lands at `/wines/[id]` and sees their first wine with readiness badge auto-calculated.

6. **Return to dashboard.** Stats update: Total bottles = N, readiness badge visible on Drink Now shelf if in window.

**Key Risk:** If user hits Add Wine before creating any locations, the location dropdown is empty. **Mitigation:** Inline hint on the form: *"No locations yet. [Create one →]"* links to `/locations`.

**Exit Points:**
- `/wines/[id]` (success path)
- `/cellar` (browse existing wines)
- `/` (check dashboard stats)
