---
phase: implement-simplewineapp-a-personal-singl
plan: 05
type: execute
wave: 3
depends_on: [1, 2]
files_modified:
  - app/wines/[id]/page.tsx
  - app/wines/[id]/edit/page.tsx
  - app/wines/new/page.tsx
  - app/wines/[id]/tasting-notes/new/page.tsx
  - components/WineDetailClient.tsx
  - components/WineForm.tsx
  - components/TastingNoteForm.tsx
  - components/ReadinessBadge.tsx
  - components/QuantityControls.tsx
  - components/DecrementModal.tsx
  - components/TastingNotePrompt.tsx
autonomous: true

features:
  implements: ["F0", "F1", "F4", "F5"]
  depends_on: ["F0", "F1", "F2", "F4", "F5"]
  enables: []

must_haves:
  truths:
    - "Wine detail page at /wines/[id] shows readiness badge, wine name/producer/vintage, quantity controls (−/count/+), details section, tasting notes list, bottle event log"
    - "Decrement (−) button opens Log Bottle Event modal with Consumed/Gifted/Opened/Decanting choices and optional note"
    - "After Consumed or Gifted event, a non-blocking tasting note prompt banner appears with Add Note and Skip"
    - "Cellar Empty badge shown and − button disabled when quantity = 0"
    - "Add wine form at /wines/new has all required F0 fields with inline validation; location dropdown populated from API; 'No locations yet?' hint links to /locations"
    - "Edit wine form at /wines/[id]/edit is pre-populated; Location Unknown state shown when storage_location_id = NULL"
    - "Tasting note form at /wines/[id]/tasting-notes/new shows wine header context; Occasion and Guest Feedback are above the fold; rating input switches between 5-star selector and 100-pt numeric based on app_settings"
    - "All forms redirect to /wines/[id] on success; validation errors shown inline without page reload"
    - "TechSur brand applied: Gold #FBCA5C accent CTAs, Black #0A0A0A bg, Bone #FAFAF7 surfaces, Montserrat 900 display, Open Sans body, JetBrains Mono uppercase labels, 2px-radius uppercase buttons"
  artifacts:
    - path: "app/wines/[id]/page.tsx"
      provides: "Server Component: fetches wine detail + tasting notes + bottle events; renders WineDetailClient"
      contains: "WineDetailClient"
    - path: "app/wines/new/page.tsx"
      provides: "Server Component: fetches locations for dropdown; renders WineForm in add mode"
      contains: "WineForm"
    - path: "app/wines/[id]/edit/page.tsx"
      provides: "Server Component: fetches wine + locations; renders WineForm in edit mode with pre-populated values"
      contains: "WineForm"
    - path: "app/wines/[id]/tasting-notes/new/page.tsx"
      provides: "Server Component: fetches wine + app_settings rating scale; renders TastingNoteForm"
      contains: "TastingNoteForm"
    - path: "components/WineDetailClient.tsx"
      provides: "Client Component: all interactive wine detail behavior (qty controls, modal, prompt, delete)"
      exports: ["WineDetailClient"]
    - path: "components/WineForm.tsx"
      provides: "Client Component: add/edit wine form with inline validation"
      exports: ["WineForm"]
    - path: "components/TastingNoteForm.tsx"
      provides: "Client Component: tasting note form with rating selector/input"
      exports: ["TastingNoteForm"]
    - path: "components/ReadinessBadge.tsx"
      provides: "Presentational component: color-coded readiness badge"
      exports: ["ReadinessBadge"]
    - path: "components/QuantityControls.tsx"
      provides: "Client component: +/- buttons calling PATCH/POST APIs"
      exports: ["QuantityControls"]
    - path: "components/DecrementModal.tsx"
      provides: "Client component: modal for logging bottle events"
      exports: ["DecrementModal"]
    - path: "components/TastingNotePrompt.tsx"
      provides: "Client component: post-event non-blocking banner"
      exports: ["TastingNotePrompt"]
  key_links:
    - from: "components/QuantityControls.tsx"
      to: "PATCH /api/wines/[id]/quantity"
      via: "fetch on increment click"
      pattern: "api/wines.*quantity"
    - from: "components/DecrementModal.tsx"
      to: "POST /api/wines/[id]/bottle-events"
      via: "fetch on Confirm click"
      pattern: "api/wines.*bottle-events"
    - from: "components/TastingNoteForm.tsx"
      to: "POST /api/wines/[id]/tasting-notes"
      via: "fetch on Save Note"
      pattern: "api/wines.*tasting-notes"
    - from: "components/WineForm.tsx"
      to: "POST /api/wines or PUT /api/wines/[id]"
      via: "fetch on Save Wine / Save Changes"
      pattern: "api/wines"
    - from: "app/wines/[id]/page.tsx"
      to: "lib/utils/readiness.ts"
      via: "import getReadinessBadge for server-side badge computation"
      pattern: "getReadinessBadge"

integration_contracts:
  requires:
    - from_plan: "01"
      artifact: "db/001_initial_schema.sql"
      exports: ["wines table", "tasting_notes table", "bottle_events table", "app_settings table", "storage_locations table"]
      verify: "grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS tasting_notes' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS bottle_events' db/001_initial_schema.sql && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "lib/utils/readiness.ts"
      exports: ["getReadinessBadge", "ReadinessBadge", "ReadinessStatus"]
      verify: "grep -n 'getReadinessBadge' lib/utils/readiness.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/wines/[id]/route.ts"
      exports: ["GET", "PUT", "DELETE"]
      verify: "grep -n 'export.*GET\\|export.*PUT\\|export.*DELETE' app/api/wines/[id]/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/wines/[id]/bottle-events/route.ts"
      exports: ["GET", "POST"]
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/wines/[id]/bottle-events/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/wines/[id]/tasting-notes/route.ts"
      exports: ["GET", "POST"]
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/wines/[id]/tasting-notes/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/wines/[id]/quantity/route.ts"
      exports: ["PATCH"]
      verify: "grep -n 'export.*PATCH\\|export async function PATCH' app/api/wines/[id]/quantity/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/locations/route.ts"
      exports: ["GET"]
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/locations/route.ts && echo CONTRACT_OK"
    - from_plan: "02"
      artifact: "app/api/settings/route.ts"
      exports: ["GET"]
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/settings/route.ts && echo CONTRACT_OK"
  provides:
    - artifact: "app/wines/[id]/page.tsx"
      exports: ["default page component (Server Component)"]
      shape: "Fetches wine detail from /api/wines/[id], app_settings, renders WineDetailClient. 404 via notFound() if wine missing."
      verify: "grep -n 'WineDetailClient\\|notFound' app/wines/[id]/page.tsx && echo CONTRACT_OK"
    - artifact: "app/wines/new/page.tsx"
      exports: ["default page component (Server Component)"]
      shape: "Fetches locations list from /api/locations; renders WineForm mode='add'"
      verify: "grep -n 'WineForm' app/wines/new/page.tsx && echo CONTRACT_OK"
    - artifact: "app/wines/[id]/edit/page.tsx"
      exports: ["default page component (Server Component)"]
      shape: "Fetches wine + locations; renders WineForm mode='edit' with initialData"
      verify: "grep -n 'WineForm' app/wines/[id]/edit/page.tsx && echo CONTRACT_OK"
    - artifact: "app/wines/[id]/tasting-notes/new/page.tsx"
      exports: ["default page component (Server Component)"]
      shape: "Fetches wine + app_settings rating_system; renders TastingNoteForm"
      verify: "grep -n 'TastingNoteForm' app/wines/[id]/tasting-notes/new/page.tsx && echo CONTRACT_OK"
    - artifact: "components/ReadinessBadge.tsx"
      exports: ["ReadinessBadge"]
      shape: "Props: { status: ReadinessStatus; label: string; quantity?: number }. Renders color-coded pill with label. CELLAR EMPTY badge when quantity=0."
      verify: "grep -n 'ReadinessBadge' components/ReadinessBadge.tsx && echo CONTRACT_OK"
---

<objective>
Build the four wine-detail and form pages (Wine Detail, Add Wine, Edit Wine, Tasting Note Form) and all their client sub-components.

Purpose: These pages implement the primary user interactions — viewing a wine, logging bottle events, adding/editing wine metadata, and recording tasting notes. They consume Wave 2 API routes and the shared readiness utility. No navigation dead-ends: every form has a working cancel path and every success redirects to a real route.

Output:
- `app/wines/[id]/page.tsx` — Server Component: wine detail page
- `app/wines/new/page.tsx` — Server Component: add wine form page
- `app/wines/[id]/edit/page.tsx` — Server Component: edit wine form page
- `app/wines/[id]/tasting-notes/new/page.tsx` — Server Component: tasting note form page
- `components/WineDetailClient.tsx` — Client Component: all wine detail interactions
- `components/WineForm.tsx` — Client Component: add/edit wine form
- `components/TastingNoteForm.tsx` — Client Component: tasting note form
- `components/ReadinessBadge.tsx` — presentational badge component
- `components/QuantityControls.tsx` — +/- quantity buttons
- `components/DecrementModal.tsx` — bottle event modal
- `components/TastingNotePrompt.tsx` — post-event banner
</objective>

<feature_dependencies>
Implements: F0 (Wine detail view, Add Wine form, Edit Wine form — all 15 fields, inline validation, redirect on success), F1 (QuantityControls increment/decrement, DecrementModal event type + note, TastingNotePrompt post-event banner, Cellar Empty badge + disabled − button), F4 (TastingNoteForm with date/occasion/guest feedback above fold, rating selector switches 5-star vs 100-pt per app_settings, would-buy-again checkbox), F5 (ReadinessBadge component on wine detail, readiness computed via getReadinessBadge() from lib/utils/readiness.ts)
Depends on: F0/F1/F2/F4/F5/F6 schema (wave 1), all API endpoints (wave 2), getReadinessBadge utility (wave 2)
Enables: Wave 4 integration — these pages are the 4 routes that must return HTTP 200 in smoke tests
</feature_dependencies>

<execution_context>
@.planning/express/implement-simplewineapp-a-personal-singl/WAVE-SCHEDULE.md
@.planning/express/implement-simplewineapp-a-personal-singl/02-PLAN.md
</execution_context>

<context>
@.planning/PROJECT.md
@project_specs/UX-Mockup-wineapp.md
@project_specs/UserStories-wineapp.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: Wine Detail page + all interactive client sub-components (F0, F1, F5)</name>
  <files>
    app/wines/[id]/page.tsx
    components/ReadinessBadge.tsx
    components/QuantityControls.tsx
    components/DecrementModal.tsx
    components/TastingNotePrompt.tsx
    components/WineDetailClient.tsx
  </files>
  <action>
Build the Wine Detail page (`/wines/[id]`) and every client sub-component it needs.

---

## Design tokens (inline CSS variables or Tailwind — must be consistent across all files)

```
--color-bg: #0A0A0A
--color-surface: #FAFAF7
--color-accent: #FBCA5C
--color-text: #1A1A1A
--color-text-inv: #FAFAF7
--badge-drink-now: #22C55E
--badge-approaching: #F59E0B
--badge-hold: #3B82F6
--badge-past: #EF4444
--badge-neutral: #9CA3AF
--badge-empty: #6B7280
```

Fonts: load via next/font or `<link>` in layout — Montserrat 900 (display titles), Open Sans (body/labels), JetBrains Mono (uppercase section labels).

Buttons: `border-radius: 2px`, uppercase text, min tap target 44×44px.

---

## `components/ReadinessBadge.tsx`

```tsx
'use client';

import type { ReadinessBadge as BadgeData } from '@/lib/utils/readiness';

interface ReadinessBadgeProps {
  badge: BadgeData;
  quantity?: number;
  className?: string;
}

const colorMap: Record<string, string> = {
  '--badge-drink-now': '#22C55E',
  '--badge-approaching': '#F59E0B',
  '--badge-hold': '#3B82F6',
  '--badge-past': '#EF4444',
  '--badge-neutral': '#9CA3AF',
  '--badge-empty': '#6B7280',
};

export function ReadinessBadge({ badge, quantity, className = '' }: ReadinessBadgeProps) {
  // Override to Cellar Empty when quantity === 0
  const isCellarEmpty = quantity === 0;
  const label = isCellarEmpty ? 'CELLAR EMPTY' : badge.label.toUpperCase();
  const bg = isCellarEmpty ? colorMap['--badge-empty'] : colorMap[badge.colorToken] ?? '#9CA3AF';

  return (
    <span
      className={className}
      style={{
        display: 'inline-flex',
        alignItems: 'center',
        gap: '6px',
        padding: '4px 12px',
        borderRadius: '2px',
        backgroundColor: bg,
        color: '#fff',
        fontFamily: '"JetBrains Mono", monospace',
        fontSize: '11px',
        fontWeight: 700,
        letterSpacing: '0.08em',
        textTransform: 'uppercase',
        whiteSpace: 'nowrap',
      }}
    >
      <span style={{ width: 8, height: 8, borderRadius: '50%', backgroundColor: 'rgba(255,255,255,0.7)', display: 'inline-block' }} />
      {label}
    </span>
  );
}
```

---

## `components/QuantityControls.tsx`

Client Component. Calls PATCH /api/wines/[id]/quantity for increment. Calls onDecrement callback (opens DecrementModal) for decrement. Displays current quantity optimistically.

```tsx
'use client';

import { useState } from 'react';

interface QuantityControlsProps {
  wineId: string;
  initialQuantity: number;
  onDecrementClick: () => void;
  onQuantityChange: (newQty: number) => void;
}

export function QuantityControls({ wineId, initialQuantity, onDecrementClick, onQuantityChange }: QuantityControlsProps) {
  const [quantity, setQuantity] = useState(initialQuantity);
  const [loading, setLoading] = useState(false);

  const handleIncrement = async () => {
    setLoading(true);
    try {
      const res = await fetch(`/api/wines/${wineId}/quantity`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ action: 'increment' }),
      });
      if (res.ok) {
        const data = await res.json();
        setQuantity(data.quantity);
        onQuantityChange(data.quantity);
      }
    } finally {
      setLoading(false);
    }
  };

  const btnStyle: React.CSSProperties = {
    minWidth: 44,
    minHeight: 44,
    borderRadius: '2px',
    border: '2px solid #1A1A1A',
    backgroundColor: '#FAFAF7',
    color: '#1A1A1A',
    fontSize: '20px',
    fontWeight: 700,
    cursor: 'pointer',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    fontFamily: 'inherit',
  };

  const disabledStyle: React.CSSProperties = {
    ...btnStyle,
    opacity: 0.35,
    cursor: 'not-allowed',
    border: '2px solid #9CA3AF',
    color: '#9CA3AF',
  };

  return (
    <div style={{
      border: '1px solid #e5e5e5',
      borderRadius: '2px',
      padding: '16px',
      backgroundColor: '#FAFAF7',
      display: 'flex',
      alignItems: 'center',
      gap: '20px',
    }}>
      <span style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '11px', fontWeight: 700, letterSpacing: '0.08em', textTransform: 'uppercase', color: '#6B7280' }}>
        QUANTITY
      </span>
      <div style={{ display: 'flex', alignItems: 'center', gap: '16px', marginLeft: 'auto' }}>
        <button
          style={quantity === 0 ? disabledStyle : btnStyle}
          disabled={quantity === 0 || loading}
          onClick={onDecrementClick}
          aria-label="Decrease quantity"
          title={quantity === 0 ? 'Cellar is empty' : 'Decrease quantity'}
        >
          −
        </button>
        <span style={{ fontFamily: 'Montserrat, sans-serif', fontWeight: 900, fontSize: '20px', minWidth: '60px', textAlign: 'center' }}>
          {quantity} {quantity === 1 ? 'bottle' : 'bottles'}
        </span>
        <button
          style={{ ...btnStyle, backgroundColor: '#FBCA5C', border: '2px solid #FBCA5C' }}
          disabled={loading}
          onClick={handleIncrement}
          aria-label="Increase quantity"
        >
          +
        </button>
      </div>
    </div>
  );
}
```

---

## `components/DecrementModal.tsx`

Modal for logging a bottle event. Calls POST /api/wines/[id]/bottle-events. On success, calls onSuccess(newQty, eventType).

```tsx
'use client';

import { useState } from 'react';

type EventType = 'consumed' | 'gifted' | 'opened';

interface DecrementModalProps {
  wineId: string;
  onClose: () => void;
  onSuccess: (newQuantity: number, eventType: EventType) => void;
}

const EVENT_OPTIONS: { value: EventType; label: string; description: string }[] = [
  { value: 'consumed', label: 'Consumed', description: 'Opened and finished the bottle' },
  { value: 'gifted', label: 'Gifted', description: 'Given to someone as a gift' },
  { value: 'opened', label: 'Opened / Decanting', description: 'Opened but not fully consumed yet (no tasting note prompt)' },
];

export function DecrementModal({ wineId, onClose, onSuccess }: DecrementModalProps) {
  const [selectedType, setSelectedType] = useState<EventType>('consumed');
  const [note, setNote] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleConfirm = async () => {
    setLoading(true);
    setError(null);
    try {
      const res = await fetch(`/api/wines/${wineId}/bottle-events`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          event_type: selectedType,
          note: note.trim() || null,
        }),
      });
      const data = await res.json();
      if (!res.ok) {
        if (res.status === 409) {
          setError('Cannot decrement: cellar is already empty.');
        } else {
          setError(data?.error?.message ?? 'An error occurred. Please try again.');
        }
        return;
      }
      onSuccess(data.quantity, selectedType);
    } finally {
      setLoading(false);
    }
  };

  // Overlay + modal
  const overlayStyle: React.CSSProperties = {
    position: 'fixed', inset: 0, backgroundColor: 'rgba(0,0,0,0.6)',
    display: 'flex', alignItems: 'center', justifyContent: 'center',
    zIndex: 50, padding: '16px',
  };

  const modalStyle: React.CSSProperties = {
    backgroundColor: '#FAFAF7', borderRadius: '2px', width: '100%', maxWidth: '480px',
    boxShadow: '0 20px 60px rgba(0,0,0,0.4)', overflow: 'hidden',
  };

  const headerStyle: React.CSSProperties = {
    backgroundColor: '#0A0A0A', color: '#FAFAF7', padding: '16px 20px',
    display: 'flex', alignItems: 'center', justifyContent: 'space-between',
    fontFamily: '"JetBrains Mono", monospace', fontSize: '12px', fontWeight: 700,
    letterSpacing: '0.08em', textTransform: 'uppercase',
  };

  return (
    <div style={overlayStyle} role="dialog" aria-modal="true" aria-labelledby="decrement-modal-title">
      <div style={modalStyle}>
        <div style={headerStyle}>
          <span id="decrement-modal-title">LOG BOTTLE EVENT</span>
          <button onClick={onClose} aria-label="Close" style={{ background: 'none', border: 'none', color: '#FAFAF7', fontSize: '20px', cursor: 'pointer', padding: 0 }}>×</button>
        </div>
        <div style={{ padding: '20px' }}>
          <p style={{ margin: '0 0 16px', fontFamily: '"Open Sans", sans-serif', color: '#1A1A1A', fontWeight: 600 }}>
            Select event type:
          </p>
          {EVENT_OPTIONS.map(opt => (
            <label key={opt.value} style={{ display: 'block', marginBottom: '14px', cursor: 'pointer' }}>
              <div style={{ display: 'flex', alignItems: 'flex-start', gap: '12px' }}>
                <input
                  type="radio"
                  name="event_type"
                  value={opt.value}
                  checked={selectedType === opt.value}
                  onChange={() => setSelectedType(opt.value)}
                  style={{ marginTop: '3px', accentColor: '#FBCA5C', width: 18, height: 18 }}
                />
                <div>
                  <span style={{ fontFamily: '"Open Sans", sans-serif', fontWeight: 700, color: '#1A1A1A' }}>{opt.label}</span>
                  <p style={{ margin: '2px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#6B7280' }}>{opt.description}</p>
                </div>
              </div>
            </label>
          ))}

          <div style={{ marginTop: '20px' }}>
            <label style={{ display: 'block', marginBottom: '6px', fontFamily: '"JetBrains Mono", monospace', fontSize: '11px', fontWeight: 700, letterSpacing: '0.08em', textTransform: 'uppercase', color: '#6B7280' }}>
              Note (optional, max 1000 chars)
            </label>
            <textarea
              value={note}
              onChange={e => setNote(e.target.value)}
              maxLength={1000}
              rows={3}
              style={{ width: '100%', borderRadius: '2px', border: '1px solid #d1d5db', padding: '8px 12px', fontFamily: '"Open Sans", sans-serif', fontSize: '14px', resize: 'vertical', boxSizing: 'border-box' }}
            />
            <p style={{ margin: '4px 0 0', textAlign: 'right', fontSize: '12px', color: '#9CA3AF', fontFamily: '"Open Sans", sans-serif' }}>
              {note.length} / 1000
            </p>
          </div>

          {error && (
            <p style={{ margin: '12px 0 0', color: '#EF4444', fontFamily: '"Open Sans", sans-serif', fontSize: '14px' }}>{error}</p>
          )}

          <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '12px', marginTop: '24px' }}>
            <button
              onClick={onClose}
              style={{ padding: '10px 20px', borderRadius: '2px', border: '1px solid #d1d5db', backgroundColor: '#FAFAF7', color: '#1A1A1A', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, textTransform: 'uppercase', cursor: 'pointer', fontSize: '13px' }}
            >
              Cancel
            </button>
            <button
              onClick={handleConfirm}
              disabled={loading}
              style={{ padding: '10px 24px', borderRadius: '2px', border: 'none', backgroundColor: '#FBCA5C', color: '#0A0A0A', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, textTransform: 'uppercase', cursor: loading ? 'not-allowed' : 'pointer', fontSize: '13px', opacity: loading ? 0.7 : 1 }}
            >
              {loading ? 'Confirming…' : 'Confirm Event'}
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

---

## `components/TastingNotePrompt.tsx`

Non-blocking banner after Consumed or Gifted events. US-1.3.

```tsx
'use client';

interface TastingNotePromptProps {
  wineId: string;
  onSkip: () => void;
}

export function TastingNotePrompt({ wineId, onSkip }: TastingNotePromptProps) {
  return (
    <div
      role="alert"
      style={{
        backgroundColor: '#FEF3C7',
        border: '1px solid #F59E0B',
        borderRadius: '2px',
        padding: '14px 18px',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'space-between',
        flexWrap: 'wrap',
        gap: '12px',
        margin: '16px 0',
      }}
    >
      <span style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#92400E' }}>
        💬 Would you like to add a tasting note?
      </span>
      <div style={{ display: 'flex', gap: '10px' }}>
        <a
          href={`/wines/${wineId}/tasting-notes/new`}
          style={{ padding: '8px 18px', borderRadius: '2px', backgroundColor: '#FBCA5C', color: '#0A0A0A', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, textTransform: 'uppercase', fontSize: '12px', textDecoration: 'none', display: 'inline-flex', alignItems: 'center', minHeight: '44px' }}
        >
          Add Note →
        </a>
        <button
          onClick={onSkip}
          style={{ padding: '8px 18px', borderRadius: '2px', border: '1px solid #d1d5db', backgroundColor: 'transparent', color: '#92400E', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, textTransform: 'uppercase', fontSize: '12px', cursor: 'pointer', minHeight: '44px' }}
        >
          Skip
        </button>
      </div>
    </div>
  );
}
```

---

## `components/WineDetailClient.tsx`

Master Client Component that owns all interactive state on the wine detail page. Props come from Server Component. Renders: readiness badge, wine header, quantity controls, decrement modal, post-event prompt, details sections, tasting notes list, bottle event log, delete button.

```tsx
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { ReadinessBadge } from './ReadinessBadge';
import { QuantityControls } from './QuantityControls';
import { DecrementModal } from './DecrementModal';
import { TastingNotePrompt } from './TastingNotePrompt';
import type { ReadinessBadge as BadgeData } from '@/lib/utils/readiness';

interface BottleEvent {
  id: string;
  event_type: string;
  note: string | null;
  occurred_at: string;
}

interface TastingNote {
  id: string;
  date_tasted: string;
  rating: number | null;
  would_buy_again: string | null;
  occasion: string | null;
  guest_feedback: string | null;
  appearance: string | null;
  aroma: string | null;
  flavor: string | null;
  finish: string | null;
}

interface Wine {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: string;
  grape_varieties: string | null;
  country: string | null;
  region: string | null;
  bottle_size_ml: number;
  quantity: number;
  storage_location_name: string | null;
  storage_location_id: string | null;
  purchase_date: string | null;
  purchase_source: string | null;
  purchase_price: string | null;
  drink_window_start: number | null;
  drink_window_end: number | null;
  notes: string | null;
  latest_rating: number | null;
}

interface WineDetailClientProps {
  wine: Wine;
  tastingNotes: TastingNote[];
  bottleEvents: BottleEvent[];
  badge: BadgeData;
  ratingSystem: '5star' | '100pt';
}

function formatDate(dateStr: string): string {
  return new Date(dateStr).toISOString().split('T')[0];
}

function formatBottleSize(ml: number): string {
  if (ml === 750) return '750 ml';
  if (ml === 375) return '375 ml';
  if (ml === 1000) return '1 L';
  if (ml === 1500) return '1.5 L';
  if (ml === 3000) return '3 L';
  if (ml === 6000) return '6 L';
  return `${ml} ml`;
}

function RatingDisplay({ rating, ratingSystem }: { rating: number | null; ratingSystem: '5star' | '100pt' }) {
  if (rating === null) return null;
  if (ratingSystem === '5star') {
    const stars = '★'.repeat(rating) + '☆'.repeat(5 - rating);
    return <span style={{ color: '#FBCA5C', fontSize: '16px' }}>{stars}</span>;
  }
  return <span style={{ fontFamily: '"Open Sans", sans-serif', fontWeight: 700, color: '#1A1A1A' }}>{rating}/100</span>;
}

const sectionLabelStyle: React.CSSProperties = {
  fontFamily: '"JetBrains Mono", monospace',
  fontSize: '11px',
  fontWeight: 700,
  letterSpacing: '0.08em',
  textTransform: 'uppercase',
  color: '#6B7280',
  marginBottom: '12px',
  paddingBottom: '8px',
  borderBottom: '1px solid #e5e5e5',
};

const surfaceCardStyle: React.CSSProperties = {
  backgroundColor: '#FAFAF7',
  borderRadius: '2px',
  border: '1px solid #e5e5e5',
  padding: '16px',
  marginBottom: '16px',
};

export function WineDetailClient({ wine, tastingNotes, bottleEvents, badge, ratingSystem }: WineDetailClientProps) {
  const router = useRouter();
  const [quantity, setQuantity] = useState(wine.quantity);
  const [showDecrementModal, setShowDecrementModal] = useState(false);
  const [showTastingPrompt, setShowTastingPrompt] = useState(false);
  const [showDeleteConfirm, setShowDeleteConfirm] = useState(false);
  const [deleting, setDeleting] = useState(false);

  const handleDecrementSuccess = (newQty: number, eventType: 'consumed' | 'gifted' | 'opened') => {
    setQuantity(newQty);
    setShowDecrementModal(false);
    if (eventType === 'consumed' || eventType === 'gifted') {
      setShowTastingPrompt(true);
    }
  };

  const handleDelete = async () => {
    setDeleting(true);
    try {
      const res = await fetch(`/api/wines/${wine.id}`, { method: 'DELETE' });
      if (res.ok) {
        router.push('/cellar');
      }
    } finally {
      setDeleting(false);
    }
  };

  return (
    <div style={{ minHeight: '100vh', backgroundColor: '#0A0A0A' }}>
      {/* Nav Header */}
      <nav style={{ backgroundColor: '#0A0A0A', borderBottom: '1px solid #222', padding: '0 16px', display: 'flex', alignItems: 'center', justifyContent: 'space-between', height: '56px', position: 'sticky', top: 0, zIndex: 40 }}>
        <a href="/cellar" style={{ color: '#FAFAF7', textDecoration: 'none', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, display: 'flex', alignItems: 'center', gap: '6px', fontSize: '14px' }}>
          ← Cellar
        </a>
        <a href={`/wines/${wine.id}/edit`} style={{ color: '#FBCA5C', textDecoration: 'none', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, fontSize: '14px', textTransform: 'uppercase', padding: '8px 16px', borderRadius: '2px', border: '1px solid #FBCA5C', minHeight: '44px', display: 'flex', alignItems: 'center' }}>
          Edit
        </a>
      </nav>

      {/* Page Content */}
      <main style={{ maxWidth: '600px', margin: '0 auto', padding: '16px', backgroundColor: '#FAFAF7', minHeight: 'calc(100vh - 56px)' }}>
        {/* Readiness Badge */}
        <div style={{ marginBottom: '12px' }}>
          <ReadinessBadge badge={badge} quantity={quantity} />
        </div>

        {/* Wine Header */}
        <h1 style={{ fontFamily: 'Montserrat, sans-serif', fontWeight: 900, fontSize: 'clamp(22px, 5vw, 30px)', color: '#0A0A0A', margin: '0 0 4px' }}>
          {wine.name}
        </h1>
        <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '16px', color: '#4B5563', margin: '0 0 4px' }}>{wine.producer}</p>
        <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#6B7280', margin: '0 0 20px' }}>
          {wine.vintage_year} · {wine.wine_type}{wine.grape_varieties ? ` · ${wine.grape_varieties}` : ''}
        </p>

        {/* Tasting Note Prompt */}
        {showTastingPrompt && (
          <TastingNotePrompt wineId={wine.id} onSkip={() => setShowTastingPrompt(false)} />
        )}

        {/* Quantity Controls */}
        <div style={{ marginBottom: '20px' }}>
          <QuantityControls
            wineId={wine.id}
            initialQuantity={quantity}
            onDecrementClick={() => setShowDecrementModal(true)}
            onQuantityChange={setQuantity}
          />
        </div>

        {/* Details Section */}
        <div style={surfaceCardStyle}>
          <div style={sectionLabelStyle}>Details</div>
          <dl style={{ margin: 0, display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '8px 16px' }}>
            {[
              ['Location', wine.storage_location_name
                ? `📍 ${wine.storage_location_name}`
                : <span style={{ color: '#F59E0B' }}>📍 Location Unknown</span>],
              ['Bottle Size', formatBottleSize(wine.bottle_size_ml)],
              wine.country ? ['Country', wine.country] : null,
              wine.region ? ['Region', wine.region] : null,
              (wine.drink_window_start || wine.drink_window_end) ? ['Drink Window', `${wine.drink_window_start ?? '?'} – ${wine.drink_window_end ?? '?'}`] : null,
            ].filter(Boolean).map(([label, value], i) => (
              <div key={i} style={{ gridColumn: String(label) === 'Location' || String(label) === 'Drink Window' ? 'span 2' : undefined }}>
                <dt style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '10px', fontWeight: 700, textTransform: 'uppercase', color: '#9CA3AF', marginBottom: '2px' }}>{label}</dt>
                <dd style={{ margin: 0, fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#1A1A1A' }}>{value as React.ReactNode}</dd>
              </div>
            ))}
          </dl>
        </div>

        {/* Purchase Info (collapsed if all empty) */}
        {(wine.purchase_date || wine.purchase_source || wine.purchase_price) && (
          <div style={surfaceCardStyle}>
            <div style={sectionLabelStyle}>Purchase Info</div>
            <dl style={{ margin: 0, display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '8px 16px' }}>
              {wine.purchase_date && (
                <div><dt style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '10px', fontWeight: 700, textTransform: 'uppercase', color: '#9CA3AF', marginBottom: '2px' }}>Date</dt><dd style={{ margin: 0, fontFamily: '"Open Sans", sans-serif', fontSize: '14px' }}>{wine.purchase_date}</dd></div>
              )}
              {wine.purchase_source && (
                <div><dt style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '10px', fontWeight: 700, textTransform: 'uppercase', color: '#9CA3AF', marginBottom: '2px' }}>Source</dt><dd style={{ margin: 0, fontFamily: '"Open Sans", sans-serif', fontSize: '14px' }}>{wine.purchase_source}</dd></div>
              )}
              {wine.purchase_price && (
                <div><dt style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '10px', fontWeight: 700, textTransform: 'uppercase', color: '#9CA3AF', marginBottom: '2px' }}>Price</dt><dd style={{ margin: 0, fontFamily: '"Open Sans", sans-serif', fontSize: '14px' }}>${wine.purchase_price}</dd></div>
              )}
            </dl>
          </div>
        )}

        {/* Personal Notes */}
        {wine.notes && (
          <div style={surfaceCardStyle}>
            <div style={sectionLabelStyle}>Personal Notes</div>
            <p style={{ margin: 0, fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#1A1A1A', whiteSpace: 'pre-wrap' }}>{wine.notes}</p>
          </div>
        )}

        {/* Tasting Notes */}
        <div style={surfaceCardStyle}>
          <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', marginBottom: '12px', paddingBottom: '8px', borderBottom: '1px solid #e5e5e5' }}>
            <span style={{ fontFamily: '"JetBrains Mono", monospace', fontSize: '11px', fontWeight: 700, letterSpacing: '0.08em', textTransform: 'uppercase', color: '#6B7280' }}>Tasting Notes</span>
            <a href={`/wines/${wine.id}/tasting-notes/new`} style={{ padding: '6px 14px', borderRadius: '2px', backgroundColor: '#FBCA5C', color: '#0A0A0A', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, fontSize: '12px', textTransform: 'uppercase', textDecoration: 'none', display: 'inline-flex', alignItems: 'center', minHeight: '36px' }}>
              + Add
            </a>
          </div>
          {tastingNotes.length === 0 ? (
            <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#9CA3AF', textAlign: 'center', padding: '16px 0' }}>
              No tasting notes yet.{' '}
              <a href={`/wines/${wine.id}/tasting-notes/new`} style={{ color: '#FBCA5C', textDecoration: 'underline' }}>Add Tasting Note →</a>
            </p>
          ) : (
            tastingNotes.map(note => (
              <div key={note.id} style={{ borderBottom: '1px solid #f0f0f0', paddingBottom: '14px', marginBottom: '14px' }}>
                <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center', marginBottom: '6px' }}>
                  <span style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#6B7280' }}>{note.date_tasted}</span>
                  <RatingDisplay rating={note.rating} ratingSystem={ratingSystem} />
                </div>
                {note.would_buy_again && <p style={{ margin: '0 0 4px', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563' }}>Would buy again: <strong>{note.would_buy_again}</strong></p>}
                {note.occasion && <p style={{ margin: '0 0 4px', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563' }}>Occasion: {note.occasion}</p>}
                {note.aroma && <p style={{ margin: '0 0 4px', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563' }}>Aroma: {note.aroma}</p>}
                {note.flavor && <p style={{ margin: '0 0 4px', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563' }}>Flavor: {note.flavor}</p>}
                {note.finish && <p style={{ margin: '0', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563' }}>Finish: {note.finish}</p>}
                {note.guest_feedback && <p style={{ margin: '4px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#4B5563', fontStyle: 'italic' }}>Guest feedback: {note.guest_feedback}</p>}
              </div>
            ))
          )}
        </div>

        {/* Bottle History */}
        <div style={surfaceCardStyle}>
          <div style={sectionLabelStyle}>Bottle History</div>
          {bottleEvents.length === 0 ? (
            <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#9CA3AF' }}>No bottle events recorded.</p>
          ) : (
            bottleEvents.map(ev => (
              <div key={ev.id} style={{ borderBottom: '1px solid #f0f0f0', paddingBottom: '10px', marginBottom: '10px', display: 'flex', gap: '12px' }}>
                <span style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#6B7280', minWidth: '90px' }}>{formatDate(ev.occurred_at)}</span>
                <div>
                  <span style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '13px', fontWeight: 700, color: '#1A1A1A', textTransform: 'capitalize' }}>{ev.event_type === 'opened' ? 'Opened/Decanting' : ev.event_type}</span>
                  {ev.note && <p style={{ margin: '2px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#6B7280' }}>{ev.note}</p>}
                </div>
              </div>
            ))
          )}
        </div>

        {/* Delete Section */}
        <div style={{ marginTop: '24px', paddingTop: '16px', borderTop: '1px solid #e5e5e5' }}>
          {!showDeleteConfirm ? (
            <button
              onClick={() => setShowDeleteConfirm(true)}
              style={{ padding: '10px 20px', borderRadius: '2px', border: '2px solid #EF4444', backgroundColor: 'transparent', color: '#EF4444', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, textTransform: 'uppercase', fontSize: '13px', cursor: 'pointer', minHeight: '44px' }}
            >
              Delete Wine
            </button>
          ) : (
            <div style={{ backgroundColor: '#FEF2F2', border: '1px solid #EF4444', borderRadius: '2px', padding: '16px' }}>
              <p style={{ fontFamily: '"Open Sans", sans-serif', fontWeight: 700, color: '#1A1A1A', margin: '0 0 8px' }}>DELETE WINE?</p>
              <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '14px', color: '#4B5563', margin: '0 0 16px' }}>
                Are you sure you want to delete &ldquo;{wine.name}&rdquo;? All tasting notes and bottle events will also be deleted. This cannot be undone.
              </p>
              <div style={{ display: 'flex', gap: '12px' }}>
                <button onClick={() => setShowDeleteConfirm(false)} style={{ padding: '10px 20px', borderRadius: '2px', border: '1px solid #d1d5db', backgroundColor: '#FAFAF7', color: '#1A1A1A', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, textTransform: 'uppercase', cursor: 'pointer', fontSize: '13px' }}>
                  Cancel
                </button>
                <button onClick={handleDelete} disabled={deleting} style={{ padding: '10px 20px', borderRadius: '2px', border: 'none', backgroundColor: '#EF4444', color: '#fff', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, textTransform: 'uppercase', cursor: deleting ? 'not-allowed' : 'pointer', fontSize: '13px', opacity: deleting ? 0.7 : 1 }}>
                  {deleting ? 'Deleting…' : 'Delete Wine'}
                </button>
              </div>
            </div>
          )}
        </div>
      </main>

      {/* Decrement Modal */}
      {showDecrementModal && (
        <DecrementModal
          wineId={wine.id}
          onClose={() => setShowDecrementModal(false)}
          onSuccess={handleDecrementSuccess}
        />
      )}
    </div>
  );
}
```

---

## `app/wines/[id]/page.tsx`

Server Component. Fetches wine, redirects to 404 if missing. Passes computed badge + data to WineDetailClient.

```tsx
import { notFound } from 'next/navigation';
import { getWineById } from '@/lib/db/queries/wines';
import { getSettings } from '@/lib/db/queries/settings';
import { getReadinessBadge } from '@/lib/utils/readiness';
import { WineDetailClient } from '@/components/WineDetailClient';

export default async function WineDetailPage({ params }: { params: { id: string } }) {
  const [detail, settings] = await Promise.all([
    getWineById(params.id),
    getSettings(),
  ]);

  if (!detail) {
    notFound();
  }

  const badge = getReadinessBadge(
    detail.wine.drink_window_start,
    detail.wine.drink_window_end
  );

  const ratingSystem = (settings.rating_system as '5star' | '100pt') ?? '5star';

  return (
    <WineDetailClient
      wine={detail.wine}
      tastingNotes={detail.tasting_notes}
      bottleEvents={detail.bottle_events}
      badge={badge}
      ratingSystem={ratingSystem}
    />
  );
}
```
  </action>
  <verify>
```bash
# Page files exist
test -f app/wines/[id]/page.tsx && echo "wine detail page OK"
test -f components/WineDetailClient.tsx && echo "WineDetailClient OK"
test -f components/ReadinessBadge.tsx && echo "ReadinessBadge OK"
test -f components/QuantityControls.tsx && echo "QuantityControls OK"
test -f components/DecrementModal.tsx && echo "DecrementModal OK"
test -f components/TastingNotePrompt.tsx && echo "TastingNotePrompt OK"

# Key behavioral checks
grep -n "notFound" app/wines/[id]/page.tsx && echo "notFound check OK"
grep -n "getReadinessBadge" app/wines/[id]/page.tsx && echo "readiness badge computed OK"
grep -n "bottle-events" components/DecrementModal.tsx && echo "bottle-events API call OK"
grep -n "QUANTITY_ZERO\|409" components/DecrementModal.tsx && echo "409 guard OK"
grep -n "consumed.*gifted\|gifted.*consumed" components/WineDetailClient.tsx && echo "tasting prompt trigger OK"
grep -n "quantity === 0\|quantity == 0" components/QuantityControls.tsx && echo "disabled at 0 OK"
grep -n "CELLAR EMPTY" components/ReadinessBadge.tsx && echo "cellar empty badge OK"
grep -n "tasting-notes/new" components/WineDetailClient.tsx && echo "add tasting note link OK"
grep -n "TastingNotePrompt" components/WineDetailClient.tsx && echo "TastingNotePrompt wired OK"
grep -n "DELETE.*api/wines" components/WineDetailClient.tsx && echo "delete API call OK"
grep -n "router.push.*cellar" components/WineDetailClient.tsx && echo "redirect after delete OK"
```
  </verify>
  <done>
`app/wines/[id]/page.tsx` is a Server Component that fetches wine detail, calls `notFound()` for missing wines, computes readiness badge via `getReadinessBadge()`, and renders `WineDetailClient`. `WineDetailClient` renders the full detail layout: prominent readiness badge, wine name/producer/vintage header, quantity controls (− opens DecrementModal, + calls PATCH increment), bottle event log (reverse-chronological), tasting notes list (reverse-chronological with rating display), and delete confirmation. `DecrementModal` calls POST /api/wines/[id]/bottle-events, handles 409. After Consumed or Gifted, `TastingNotePrompt` banner appears. Cellar Empty badge shown and − disabled when quantity=0. All elements follow TechSur brand tokens.
  </done>
</task>

<task type="auto">
  <name>Task 2: Add/Edit Wine forms + Tasting Note form (F0, F4)</name>
  <files>
    components/WineForm.tsx
    app/wines/new/page.tsx
    app/wines/[id]/edit/page.tsx
    components/TastingNoteForm.tsx
    app/wines/[id]/tasting-notes/new/page.tsx
  </files>
  <action>
Build the WineForm (shared add/edit), TastingNoteForm, and their Server Component page wrappers.

---

## `components/WineForm.tsx`

Client Component. Handles both add (`mode='add'`) and edit (`mode='edit'`) with pre-populated values. Validates inline. On success, calls router.push to the appropriate route. Locations dropdown populated from props.

```tsx
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

interface StorageLocation {
  id: string;
  name: string;
}

interface WineFormProps {
  mode: 'add' | 'edit';
  wineId?: string;
  locations: StorageLocation[];
  initialData?: {
    name: string;
    producer: string;
    vintage_year: number;
    wine_type: string;
    grape_varieties: string;
    country: string;
    region: string;
    bottle_size_ml: number;
    quantity: number;
    storage_location_id: string | null;
    purchase_date: string;
    purchase_source: string;
    purchase_price: string;
    drink_window_start: string;
    drink_window_end: string;
    notes: string;
  };
}

const WINE_TYPES = ['Red', 'White', 'Rosé', 'Sparkling', 'Dessert', 'Fortified'];
const BOTTLE_SIZES = [
  { label: '375 ml', value: 375 },
  { label: '750 ml', value: 750 },
  { label: '1 L', value: 1000 },
  { label: '1.5 L', value: 1500 },
  { label: '3 L', value: 3000 },
  { label: '6 L', value: 6000 },
];

const inputStyle: React.CSSProperties = {
  width: '100%',
  padding: '10px 12px',
  borderRadius: '2px',
  border: '1px solid #d1d5db',
  fontFamily: '"Open Sans", sans-serif',
  fontSize: '15px',
  color: '#1A1A1A',
  backgroundColor: '#fff',
  boxSizing: 'border-box',
};

const errorInputStyle: React.CSSProperties = {
  ...inputStyle,
  border: '1px solid #EF4444',
};

const labelStyle: React.CSSProperties = {
  display: 'block',
  fontFamily: '"Open Sans", sans-serif',
  fontWeight: 600,
  fontSize: '14px',
  color: '#1A1A1A',
  marginBottom: '6px',
};

const errorTextStyle: React.CSSProperties = {
  fontFamily: '"Open Sans", sans-serif',
  fontSize: '13px',
  color: '#EF4444',
  marginTop: '4px',
};

const sectionLabelStyle: React.CSSProperties = {
  fontFamily: '"JetBrains Mono", monospace',
  fontSize: '11px',
  fontWeight: 700,
  letterSpacing: '0.08em',
  textTransform: 'uppercase',
  color: '#6B7280',
  borderBottom: '1px solid #e5e5e5',
  paddingBottom: '8px',
  marginBottom: '20px',
  marginTop: '24px',
};

export function WineForm({ mode, wineId, locations, initialData }: WineFormProps) {
  const router = useRouter();
  const currentYear = new Date().getFullYear();

  const [fields, setFields] = useState({
    name: initialData?.name ?? '',
    producer: initialData?.producer ?? '',
    vintage_year: initialData?.vintage_year?.toString() ?? '',
    wine_type: initialData?.wine_type ?? '',
    grape_varieties: initialData?.grape_varieties ?? '',
    country: initialData?.country ?? '',
    region: initialData?.region ?? '',
    bottle_size_ml: initialData?.bottle_size_ml?.toString() ?? '750',
    quantity: initialData?.quantity?.toString() ?? '1',
    storage_location_id: initialData?.storage_location_id ?? '',
    purchase_date: initialData?.purchase_date ?? '',
    purchase_source: initialData?.purchase_source ?? '',
    purchase_price: initialData?.purchase_price ?? '',
    drink_window_start: initialData?.drink_window_start ?? '',
    drink_window_end: initialData?.drink_window_end ?? '',
    notes: initialData?.notes ?? '',
  });

  const isLocationUnknown = mode === 'edit' && initialData?.storage_location_id === null;
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [submitting, setSubmitting] = useState(false);

  const set = (key: string) => (e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement>) => {
    setFields(f => ({ ...f, [key]: e.target.value }));
    if (errors[key]) setErrors(er => { const n = { ...er }; delete n[key]; return n; });
  };

  const validate = (): Record<string, string> => {
    const errs: Record<string, string> = {};
    if (!fields.name.trim()) errs.name = 'Wine name is required';
    if (!fields.producer.trim()) errs.producer = 'Producer is required';
    const v = parseInt(fields.vintage_year, 10);
    if (isNaN(v) || v < 1900 || v > currentYear + 1) errs.vintage_year = `Vintage must be between 1900 and ${currentYear + 1}`;
    if (!WINE_TYPES.includes(fields.wine_type)) errs.wine_type = 'Please select a wine type';
    if (!BOTTLE_SIZES.find(s => s.value.toString() === fields.bottle_size_ml)) errs.bottle_size_ml = 'Please select a bottle size';
    const q = parseInt(fields.quantity, 10);
    if (isNaN(q) || q < 0) errs.quantity = 'Quantity must be 0 or more';
    if (!fields.storage_location_id || fields.storage_location_id === '') errs.storage_location_id = 'Please select a storage location';
    if (isLocationUnknown && fields.storage_location_id === '') errs.storage_location_id = 'Please select a valid storage location';
    const dws = fields.drink_window_start ? parseInt(fields.drink_window_start, 10) : null;
    const dwe = fields.drink_window_end ? parseInt(fields.drink_window_end, 10) : null;
    if (dws !== null && (isNaN(dws) || dws < 1900 || dws > 2200)) errs.drink_window_start = 'Drinking window start must be between 1900 and 2200';
    if (dwe !== null && (isNaN(dwe) || dwe < 1900 || dwe > 2200)) errs.drink_window_end = 'Drinking window end must be between 1900 and 2200';
    if (dws !== null && dwe !== null && dws > dwe) errs.drink_window_start = 'Start year must be ≤ end year';
    return errs;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length > 0) { setErrors(errs); return; }
    setSubmitting(true);

    const payload: Record<string, unknown> = {
      name: fields.name.trim(),
      producer: fields.producer.trim(),
      vintage_year: parseInt(fields.vintage_year, 10),
      wine_type: fields.wine_type,
      grape_varieties: fields.grape_varieties.trim() || null,
      country: fields.country.trim() || null,
      region: fields.region.trim() || null,
      bottle_size_ml: parseInt(fields.bottle_size_ml, 10),
      quantity: parseInt(fields.quantity, 10),
      storage_location_id: fields.storage_location_id || null,
      purchase_date: fields.purchase_date || null,
      purchase_source: fields.purchase_source.trim() || null,
      purchase_price: fields.purchase_price ? parseFloat(fields.purchase_price) : null,
      drink_window_start: fields.drink_window_start ? parseInt(fields.drink_window_start, 10) : null,
      drink_window_end: fields.drink_window_end ? parseInt(fields.drink_window_end, 10) : null,
      notes: fields.notes.trim() || null,
    };

    try {
      let res: Response;
      if (mode === 'add') {
        res = await fetch('/api/wines', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
      } else {
        res = await fetch(`/api/wines/${wineId}`, { method: 'PUT', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
      }

      const data = await res.json();
      if (!res.ok) {
        if (data.errors) setErrors(data.errors);
        else setErrors({ _form: data?.error?.message ?? 'An error occurred. Please try again.' });
        return;
      }

      // Redirect on success
      if (mode === 'add') {
        router.push(`/wines/${data.id}`);
      } else {
        router.push(`/wines/${wineId}`);
      }
    } catch {
      setErrors({ _form: 'Network error. Please try again.' });
    } finally {
      setSubmitting(false);
    }
  };

  const hasLocations = locations.length > 0;

  return (
    <div style={{ minHeight: '100vh', backgroundColor: '#0A0A0A' }}>
      {/* Nav */}
      <nav style={{ backgroundColor: '#0A0A0A', borderBottom: '1px solid #222', padding: '0 16px', display: 'flex', alignItems: 'center', height: '56px', position: 'sticky', top: 0, zIndex: 40 }}>
        <a href={mode === 'add' ? '/cellar' : `/wines/${wineId}`} style={{ color: '#FAFAF7', textDecoration: 'none', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, fontSize: '14px' }}>
          ← {mode === 'add' ? 'Cancel' : 'Back'}
        </a>
      </nav>

      <main style={{ maxWidth: '600px', margin: '0 auto', padding: '16px', backgroundColor: '#FAFAF7', minHeight: 'calc(100vh - 56px)' }}>
        <h1 style={{ fontFamily: '"JetBrains Mono", monospace', fontWeight: 700, fontSize: '14px', letterSpacing: '0.1em', textTransform: 'uppercase', color: '#6B7280', margin: '0 0 4px' }}>
          {mode === 'add' ? 'Add Wine' : 'Edit Wine'}
        </h1>
        {mode === 'edit' && initialData && (
          <p style={{ fontFamily: 'Montserrat, sans-serif', fontWeight: 900, fontSize: '18px', color: '#0A0A0A', margin: '0 0 20px' }}>
            {initialData.name}
          </p>
        )}

        <form onSubmit={handleSubmit} noValidate>
          {/* Required Fields */}
          <div style={sectionLabelStyle}>Required Fields</div>

          {/* Name */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="name">Wine Name <span style={{ color: '#EF4444' }}>*</span></label>
            <input id="name" type="text" value={fields.name} onChange={set('name')} placeholder="e.g. Gevrey-Chambertin Premier Cru" style={errors.name ? errorInputStyle : inputStyle} />
            {errors.name && <p style={errorTextStyle}>! {errors.name}</p>}
          </div>

          {/* Producer */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="producer">Producer / Winery <span style={{ color: '#EF4444' }}>*</span></label>
            <input id="producer" type="text" value={fields.producer} onChange={set('producer')} placeholder="e.g. Domaine Rossignol-Trapet" style={errors.producer ? errorInputStyle : inputStyle} />
            {errors.producer && <p style={errorTextStyle}>! {errors.producer}</p>}
          </div>

          {/* Vintage */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="vintage_year">Vintage Year <span style={{ color: '#EF4444' }}>*</span></label>
            <input id="vintage_year" type="number" value={fields.vintage_year} onChange={set('vintage_year')} placeholder={`e.g. 2016 (1900–${currentYear + 1})`} min={1900} max={currentYear + 1} style={errors.vintage_year ? errorInputStyle : inputStyle} />
            {errors.vintage_year && <p style={errorTextStyle}>! {errors.vintage_year}</p>}
          </div>

          {/* Wine Type */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="wine_type">Wine Type <span style={{ color: '#EF4444' }}>*</span></label>
            <select id="wine_type" value={fields.wine_type} onChange={set('wine_type')} style={errors.wine_type ? errorInputStyle : inputStyle}>
              <option value="">Select type…</option>
              {WINE_TYPES.map(t => <option key={t} value={t}>{t}</option>)}
            </select>
            {errors.wine_type && <p style={errorTextStyle}>! {errors.wine_type}</p>}
          </div>

          {/* Bottle Size */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="bottle_size_ml">Bottle Size <span style={{ color: '#EF4444' }}>*</span></label>
            <select id="bottle_size_ml" value={fields.bottle_size_ml} onChange={set('bottle_size_ml')} style={inputStyle}>
              {BOTTLE_SIZES.map(s => <option key={s.value} value={s.value}>{s.label}</option>)}
            </select>
          </div>

          {/* Quantity */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="quantity">Quantity <span style={{ color: '#EF4444' }}>*</span></label>
            <input id="quantity" type="number" value={fields.quantity} onChange={set('quantity')} min={0} style={errors.quantity ? errorInputStyle : inputStyle} />
            {errors.quantity && <p style={errorTextStyle}>! {errors.quantity}</p>}
          </div>

          {/* Storage Location */}
          <div style={{ marginBottom: '8px' }}>
            <label style={labelStyle} htmlFor="storage_location_id">Storage Location <span style={{ color: '#EF4444' }}>*</span></label>
            <select id="storage_location_id" value={fields.storage_location_id} onChange={set('storage_location_id')} style={errors.storage_location_id ? errorInputStyle : inputStyle} disabled={!hasLocations}>
              {isLocationUnknown && <option value="">⚠ Location Unknown</option>}
              {!isLocationUnknown && <option value="">Select location…</option>}
              {locations.map(l => <option key={l.id} value={l.id}>{l.name}</option>)}
            </select>
            {isLocationUnknown && !fields.storage_location_id && (
              <p style={{ margin: '4px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#F59E0B' }}>
                ⚠ This wine has no location. Please select a valid location.
              </p>
            )}
            {!hasLocations && (
              <p style={{ margin: '4px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#6B7280' }}>
                No locations yet?{' '}
                <a href="/locations" style={{ color: '#FBCA5C', textDecoration: 'underline' }}>Create one →</a>
              </p>
            )}
            {errors.storage_location_id && <p style={errorTextStyle}>! {errors.storage_location_id}</p>}
          </div>

          {/* Drinking Window */}
          <div style={sectionLabelStyle}>Drinking Window</div>
          <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '12px', marginBottom: '8px' }}>
            <div>
              <label style={labelStyle} htmlFor="drink_window_start">Start Year</label>
              <input id="drink_window_start" type="number" value={fields.drink_window_start} onChange={set('drink_window_start')} placeholder="e.g. 2022" min={1900} max={2200} style={errors.drink_window_start ? errorInputStyle : inputStyle} />
            </div>
            <div>
              <label style={labelStyle} htmlFor="drink_window_end">End Year</label>
              <input id="drink_window_end" type="number" value={fields.drink_window_end} onChange={set('drink_window_end')} placeholder="e.g. 2028" min={1900} max={2200} style={errors.drink_window_end ? errorInputStyle : inputStyle} />
            </div>
          </div>
          {errors.drink_window_start && <p style={errorTextStyle}>! {errors.drink_window_start}</p>}
          <p style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '13px', color: '#9CA3AF', margin: '0 0 16px' }}>Optional — enables readiness badge</p>

          {/* Wine Details */}
          <div style={sectionLabelStyle}>Wine Details</div>
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="grape_varieties">Grape Varieties</label>
            <input id="grape_varieties" type="text" value={fields.grape_varieties} onChange={set('grape_varieties')} placeholder="e.g. Pinot Noir" style={inputStyle} />
          </div>
          <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '12px', marginBottom: '16px' }}>
            <div>
              <label style={labelStyle} htmlFor="country">Country</label>
              <input id="country" type="text" value={fields.country} onChange={set('country')} placeholder="e.g. France" style={inputStyle} />
            </div>
            <div>
              <label style={labelStyle} htmlFor="region">Region</label>
              <input id="region" type="text" value={fields.region} onChange={set('region')} placeholder="e.g. Burgundy" style={inputStyle} />
            </div>
          </div>

          {/* Purchase Info */}
          <div style={sectionLabelStyle}>Purchase Info</div>
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="purchase_date">Purchase Date</label>
            <input id="purchase_date" type="date" value={fields.purchase_date} onChange={set('purchase_date')} style={inputStyle} />
          </div>
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="purchase_source">Source / Merchant</label>
            <input id="purchase_source" type="text" value={fields.purchase_source} onChange={set('purchase_source')} placeholder="e.g. Wine.com" style={inputStyle} />
          </div>
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="purchase_price">Price Paid ($)</label>
            <input id="purchase_price" type="number" value={fields.purchase_price} onChange={set('purchase_price')} placeholder="0.00" min={0} step="0.01" style={inputStyle} />
          </div>

          {/* Personal Notes */}
          <div style={sectionLabelStyle}>Personal Notes</div>
          <div style={{ marginBottom: '24px' }}>
            <textarea id="notes" value={fields.notes} onChange={set('notes')} rows={4} maxLength={5000} style={{ ...inputStyle, resize: 'vertical' }} />
            <p style={{ margin: '4px 0 0', textAlign: 'right', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#9CA3AF' }}>{fields.notes.length} / 5000</p>
          </div>

          {errors._form && <p style={{ ...errorTextStyle, marginBottom: '16px' }}>! {errors._form}</p>}

          {/* Actions */}
          <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '12px', paddingTop: '16px', borderTop: '1px solid #e5e5e5' }}>
            <a href={mode === 'add' ? '/cellar' : `/wines/${wineId}`} style={{ padding: '12px 24px', borderRadius: '2px', border: '1px solid #d1d5db', backgroundColor: '#FAFAF7', color: '#1A1A1A', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, fontSize: '14px', textTransform: 'uppercase', textDecoration: 'none', display: 'inline-flex', alignItems: 'center', minHeight: '44px' }}>
              Cancel
            </a>
            <button type="submit" disabled={submitting} style={{ padding: '12px 28px', borderRadius: '2px', border: 'none', backgroundColor: '#FBCA5C', color: '#0A0A0A', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, fontSize: '14px', textTransform: 'uppercase', cursor: submitting ? 'not-allowed' : 'pointer', minHeight: '44px', opacity: submitting ? 0.7 : 1 }}>
              {submitting ? 'Saving…' : (mode === 'add' ? 'Save Wine' : 'Save Changes')}
            </button>
          </div>
        </form>
      </main>
    </div>
  );
}
```

---

## `app/wines/new/page.tsx`

```tsx
import { listLocations } from '@/lib/db/queries/locations';
import { WineForm } from '@/components/WineForm';

export default async function AddWinePage() {
  const locations = await listLocations();
  return <WineForm mode="add" locations={locations.map(l => ({ id: l.id, name: l.name }))} />;
}
```

---

## `app/wines/[id]/edit/page.tsx`

```tsx
import { notFound } from 'next/navigation';
import { getWineById } from '@/lib/db/queries/wines';
import { listLocations } from '@/lib/db/queries/locations';
import { WineForm } from '@/components/WineForm';

export default async function EditWinePage({ params }: { params: { id: string } }) {
  const [detail, locations] = await Promise.all([
    getWineById(params.id),
    listLocations(),
  ]);

  if (!detail) notFound();

  const w = detail.wine;
  return (
    <WineForm
      mode="edit"
      wineId={w.id}
      locations={locations.map(l => ({ id: l.id, name: l.name }))}
      initialData={{
        name: w.name,
        producer: w.producer,
        vintage_year: w.vintage_year,
        wine_type: w.wine_type,
        grape_varieties: w.grape_varieties ?? '',
        country: w.country ?? '',
        region: w.region ?? '',
        bottle_size_ml: w.bottle_size_ml,
        quantity: w.quantity,
        storage_location_id: w.storage_location_id,
        purchase_date: w.purchase_date ?? '',
        purchase_source: w.purchase_source ?? '',
        purchase_price: w.purchase_price ?? '',
        drink_window_start: w.drink_window_start?.toString() ?? '',
        drink_window_end: w.drink_window_end?.toString() ?? '',
        notes: w.notes ?? '',
      }}
    />
  );
}
```

---

## `components/TastingNoteForm.tsx`

Client Component. Occasion and Guest Feedback are ABOVE the fold (before sensory fields). Rating input switches between 5-star selector and 100-pt numeric based on `ratingSystem` prop.

```tsx
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

interface TastingNoteFormProps {
  wineId: string;
  wineName: string;
  wineVintage: number;
  ratingSystem: '5star' | '100pt';
}

const inputStyle: React.CSSProperties = {
  width: '100%',
  padding: '10px 12px',
  borderRadius: '2px',
  border: '1px solid #d1d5db',
  fontFamily: '"Open Sans", sans-serif',
  fontSize: '15px',
  color: '#1A1A1A',
  backgroundColor: '#fff',
  boxSizing: 'border-box',
};

const errorInputStyle: React.CSSProperties = { ...inputStyle, border: '1px solid #EF4444' };

const labelStyle: React.CSSProperties = {
  display: 'block',
  fontFamily: '"Open Sans", sans-serif',
  fontWeight: 600,
  fontSize: '14px',
  color: '#1A1A1A',
  marginBottom: '6px',
};

const sectionLabelStyle: React.CSSProperties = {
  fontFamily: '"JetBrains Mono", monospace',
  fontSize: '11px',
  fontWeight: 700,
  letterSpacing: '0.08em',
  textTransform: 'uppercase',
  color: '#6B7280',
  borderBottom: '1px solid #e5e5e5',
  paddingBottom: '8px',
  marginBottom: '20px',
  marginTop: '24px',
};

const errorTextStyle: React.CSSProperties = {
  fontFamily: '"Open Sans", sans-serif',
  fontSize: '13px',
  color: '#EF4444',
  marginTop: '4px',
};

export function TastingNoteForm({ wineId, wineName, wineVintage, ratingSystem }: TastingNoteFormProps) {
  const router = useRouter();
  const today = new Date().toISOString().split('T')[0];

  const [dateTasted, setDateTasted] = useState(today);
  const [occasion, setOccasion] = useState('');
  const [guestFeedback, setGuestFeedback] = useState('');
  const [wouldBuyAgain, setWouldBuyAgain] = useState('');
  const [rating, setRating] = useState<string>('');
  const [appearance, setAppearance] = useState('');
  const [aroma, setAroma] = useState('');
  const [flavor, setFlavor] = useState('');
  const [finish, setFinish] = useState('');
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [submitting, setSubmitting] = useState(false);

  const validate = (): Record<string, string> => {
    const errs: Record<string, string> = {};
    if (!dateTasted) {
      errs.date_tasted = 'Date tasted is required';
    } else {
      const dt = new Date(dateTasted);
      const tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      if (dt > tomorrow) errs.date_tasted = 'Tasting date cannot be in the future';
    }
    if (rating) {
      const r = parseInt(rating, 10);
      if (ratingSystem === '5star' && (isNaN(r) || r < 1 || r > 5)) {
        errs.rating = 'Rating must be between 1 and 5';
      }
      if (ratingSystem === '100pt' && (isNaN(r) || r < 1 || r > 100)) {
        errs.rating = 'Rating must be between 1 and 100';
      }
    }
    if (occasion.length > 255) errs.occasion = 'Occasion must be 255 characters or fewer';
    if (guestFeedback.length > 2000) errs.guest_feedback = 'Guest feedback must be 2000 characters or fewer';
    return errs;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length > 0) { setErrors(errs); return; }
    setSubmitting(true);

    const payload = {
      date_tasted: dateTasted,
      occasion: occasion.trim() || null,
      guest_feedback: guestFeedback.trim() || null,
      would_buy_again: wouldBuyAgain || null,
      rating: rating ? parseInt(rating, 10) : null,
      appearance: appearance.trim() || null,
      aroma: aroma.trim() || null,
      flavor: flavor.trim() || null,
      finish: finish.trim() || null,
    };

    try {
      const res = await fetch(`/api/wines/${wineId}/tasting-notes`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      const data = await res.json();
      if (!res.ok) {
        if (data.errors) setErrors(data.errors);
        else setErrors({ _form: data?.error?.message ?? 'An error occurred. Please try again.' });
        return;
      }
      router.push(`/wines/${wineId}`);
    } catch {
      setErrors({ _form: 'Network error. Please try again.' });
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <div style={{ minHeight: '100vh', backgroundColor: '#0A0A0A' }}>
      <nav style={{ backgroundColor: '#0A0A0A', borderBottom: '1px solid #222', padding: '0 16px', display: 'flex', alignItems: 'center', height: '56px', position: 'sticky', top: 0, zIndex: 40 }}>
        <a href={`/wines/${wineId}`} style={{ color: '#FAFAF7', textDecoration: 'none', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, fontSize: '14px' }}>
          ← Cancel
        </a>
      </nav>

      <main style={{ maxWidth: '600px', margin: '0 auto', padding: '16px', backgroundColor: '#FAFAF7', minHeight: 'calc(100vh - 56px)' }}>
        <h1 style={{ fontFamily: '"JetBrains Mono", monospace', fontWeight: 700, fontSize: '12px', letterSpacing: '0.1em', textTransform: 'uppercase', color: '#6B7280', margin: '0 0 4px' }}>
          Add Tasting Note
        </h1>
        <p style={{ fontFamily: 'Montserrat, sans-serif', fontWeight: 900, fontSize: '18px', color: '#0A0A0A', margin: '0 0 24px' }}>
          {wineName} · {wineVintage}
        </p>

        <form onSubmit={handleSubmit} noValidate>
          {/* WHEN & CONTEXT — above fold */}
          <div style={sectionLabelStyle}>When &amp; Context</div>

          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="date_tasted">Date Tasted <span style={{ color: '#EF4444' }}>*</span></label>
            <input id="date_tasted" type="date" value={dateTasted} onChange={e => { setDateTasted(e.target.value); if (errors.date_tasted) setErrors(er => { const n = {...er}; delete n.date_tasted; return n; }); }} max={today} style={errors.date_tasted ? errorInputStyle : inputStyle} />
            {errors.date_tasted && <p style={errorTextStyle}>! {errors.date_tasted}</p>}
          </div>

          {/* Occasion — above fold per UX spec for Jordan persona */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="occasion">Occasion</label>
            <input id="occasion" type="text" value={occasion} onChange={e => setOccasion(e.target.value)} placeholder="e.g. Marco's birthday dinner" maxLength={255} style={errors.occasion ? errorInputStyle : inputStyle} />
            <p style={{ margin: '4px 0 0', textAlign: 'right', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#9CA3AF' }}>{occasion.length} / 255</p>
            {errors.occasion && <p style={errorTextStyle}>! {errors.occasion}</p>}
          </div>

          {/* Guest Feedback — above fold per UX spec */}
          <div style={{ marginBottom: '16px' }}>
            <label style={labelStyle} htmlFor="guest_feedback">Guest Feedback</label>
            <textarea id="guest_feedback" value={guestFeedback} onChange={e => setGuestFeedback(e.target.value)} rows={3} maxLength={2000} placeholder="e.g. Marco loved it — earthy, structured…" style={{ ...inputStyle, resize: 'vertical' }} />
            <p style={{ margin: '4px 0 0', textAlign: 'right', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#9CA3AF' }}>{guestFeedback.length} / 2000</p>
            {errors.guest_feedback && <p style={errorTextStyle}>! {errors.guest_feedback}</p>}
          </div>

          {/* Would Buy Again */}
          <div style={{ marginBottom: '16px' }}>
            <p style={labelStyle}>Would Buy Again</p>
            <div style={{ display: 'flex', gap: '24px' }}>
              {['yes', 'no', 'maybe'].map(opt => (
                <label key={opt} style={{ display: 'flex', alignItems: 'center', gap: '8px', cursor: 'pointer', fontFamily: '"Open Sans", sans-serif', fontSize: '14px', textTransform: 'capitalize' }}>
                  <input type="radio" name="would_buy_again" value={opt} checked={wouldBuyAgain === opt} onChange={() => setWouldBuyAgain(opt)} style={{ accentColor: '#FBCA5C', width: 18, height: 18 }} />
                  {opt.charAt(0).toUpperCase() + opt.slice(1)}
                </label>
              ))}
            </div>
          </div>

          {/* Rating */}
          <div style={sectionLabelStyle}>Rating</div>
          <div style={{ marginBottom: '8px' }}>
            <label style={labelStyle}>Rating <span style={{ color: '#9CA3AF', fontWeight: 400 }}>(optional)</span></label>

            {ratingSystem === '5star' ? (
              <div style={{ display: 'flex', gap: '12px', flexWrap: 'wrap' }}>
                {[1, 2, 3, 4, 5].map(star => (
                  <label key={star} style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', gap: '4px', cursor: 'pointer' }}>
                    <input type="radio" name="rating" value={star} checked={rating === star.toString()} onChange={() => setRating(star.toString())} style={{ accentColor: '#FBCA5C' }} />
                    <span style={{ fontSize: '18px', color: '#FBCA5C' }}>
                      {'★'.repeat(star)}{'☆'.repeat(5 - star)}
                    </span>
                  </label>
                ))}
              </div>
            ) : (
              <div style={{ display: 'flex', alignItems: 'center', gap: '10px' }}>
                <input
                  type="number"
                  value={rating}
                  onChange={e => setRating(e.target.value)}
                  min={1}
                  max={100}
                  placeholder="91"
                  style={{ ...inputStyle, width: '100px' }}
                />
                <span style={{ fontFamily: '"Open Sans", sans-serif', fontSize: '16px', color: '#6B7280' }}>/ 100</span>
              </div>
            )}
            <p style={{ margin: '6px 0 0', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#9CA3AF' }}>
              Rating scale: {ratingSystem === '5star' ? '5-star' : '100-point'}{' '}
              <a href="/locations" style={{ color: '#FBCA5C', textDecoration: 'underline' }}>Change →</a>
            </p>
            {errors.rating && <p style={errorTextStyle}>! {errors.rating}</p>}
          </div>

          {/* Sensory Notes — below fold */}
          <div style={sectionLabelStyle}>Sensory Notes</div>
          {[
            { id: 'appearance', label: 'Appearance', value: appearance, setter: setAppearance, placeholder: 'e.g. Deep ruby, violet edge' },
            { id: 'aroma', label: 'Aroma / Nose', value: aroma, setter: setAroma, placeholder: 'e.g. Dark cherry, graphite, violet' },
            { id: 'flavor', label: 'Flavor / Palate', value: flavor, setter: setFlavor, placeholder: 'e.g. Rich, structured, long finish' },
            { id: 'finish', label: 'Finish', value: finish, setter: setFinish, placeholder: 'e.g. Long, mineral, drying tannins' },
          ].map(({ id, label, value, setter, placeholder }) => (
            <div key={id} style={{ marginBottom: '16px' }}>
              <label style={labelStyle} htmlFor={id}>{label} <span style={{ color: '#9CA3AF', fontWeight: 400 }}>(optional)</span></label>
              <textarea id={id} value={value} onChange={e => setter(e.target.value)} rows={2} maxLength={1000} placeholder={placeholder} style={{ ...inputStyle, resize: 'vertical' }} />
              <p style={{ margin: '4px 0 0', textAlign: 'right', fontFamily: '"Open Sans", sans-serif', fontSize: '12px', color: '#9CA3AF' }}>{value.length} / 1000</p>
            </div>
          ))}

          {errors._form && <p style={{ ...errorTextStyle, marginBottom: '16px' }}>! {errors._form}</p>}

          {/* Actions */}
          <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '12px', paddingTop: '16px', borderTop: '1px solid #e5e5e5' }}>
            <a href={`/wines/${wineId}`} style={{ padding: '12px 24px', borderRadius: '2px', border: '1px solid #d1d5db', backgroundColor: '#FAFAF7', color: '#1A1A1A', fontFamily: '"Open Sans", sans-serif', fontWeight: 600, fontSize: '14px', textTransform: 'uppercase', textDecoration: 'none', display: 'inline-flex', alignItems: 'center', minHeight: '44px' }}>
              Cancel
            </a>
            <button type="submit" disabled={submitting} style={{ padding: '12px 28px', borderRadius: '2px', border: 'none', backgroundColor: '#FBCA5C', color: '#0A0A0A', fontFamily: '"Open Sans", sans-serif', fontWeight: 700, fontSize: '14px', textTransform: 'uppercase', cursor: submitting ? 'not-allowed' : 'pointer', minHeight: '44px', opacity: submitting ? 0.7 : 1 }}>
              {submitting ? 'Saving…' : 'Save Note'}
            </button>
          </div>
        </form>
      </main>
    </div>
  );
}
```

---

## `app/wines/[id]/tasting-notes/new/page.tsx`

```tsx
import { notFound } from 'next/navigation';
import { getWineById } from '@/lib/db/queries/wines';
import { getSettings } from '@/lib/db/queries/settings';
import { TastingNoteForm } from '@/components/TastingNoteForm';

export default async function AddTastingNotePage({ params }: { params: { id: string } }) {
  const [detail, settings] = await Promise.all([
    getWineById(params.id),
    getSettings(),
  ]);

  if (!detail) notFound();

  const ratingSystem = (settings.rating_system as '5star' | '100pt') ?? '5star';

  return (
    <TastingNoteForm
      wineId={params.id}
      wineName={detail.wine.name}
      wineVintage={detail.wine.vintage_year}
      ratingSystem={ratingSystem}
    />
  );
}
```
  </action>
  <verify>
```bash
# Page files exist
test -f app/wines/new/page.tsx && echo "add wine page OK"
test -f app/wines/[id]/edit/page.tsx && echo "edit wine page OK"
test -f app/wines/[id]/tasting-notes/new/page.tsx && echo "tasting note page OK"
test -f components/WineForm.tsx && echo "WineForm OK"
test -f components/TastingNoteForm.tsx && echo "TastingNoteForm OK"

# WineForm: both modes, correct API calls
grep -n "mode.*add.*edit\|mode === 'add'\|mode === 'edit'" components/WineForm.tsx && echo "WineForm mode prop OK"
grep -n "POST.*api/wines\|PUT.*api/wines" components/WineForm.tsx && echo "WineForm API calls OK"
grep -n "storage_location_id.*null\|isLocationUnknown" components/WineForm.tsx && echo "Location Unknown handling OK"
grep -n "Create one →.*locations\|/locations" components/WineForm.tsx && echo "no locations hint OK"
grep -n "noValidate\|e\.preventDefault" components/WineForm.tsx && echo "form validation OK"

# TastingNoteForm: above-fold fields, rating selector
grep -n "occasion\|guest_feedback" components/TastingNoteForm.tsx && echo "occasion/guest_feedback above fold OK"
grep -n "5star\|100pt\|ratingSystem" components/TastingNoteForm.tsx && echo "rating system switch OK"
grep -n "would_buy_again" components/TastingNoteForm.tsx && echo "would_buy_again OK"
grep -n "router.push.*wines.*id" components/TastingNoteForm.tsx && echo "success redirect OK"
grep -n "date_tasted" components/TastingNoteForm.tsx && echo "date_tasted field OK"

# Server pages use correct Server Component patterns
grep -n "notFound" app/wines/[id]/edit/page.tsx && echo "edit 404 OK"
grep -n "notFound" app/wines/[id]/tasting-notes/new/page.tsx && echo "tasting note 404 OK"
grep -n "listLocations" app/wines/new/page.tsx && echo "new form fetches locations OK"
grep -n "getSettings" app/wines/[id]/tasting-notes/new/page.tsx && echo "tasting note fetches settings OK"
```
  </verify>
  <done>
`components/WineForm.tsx` handles both add and edit modes: all 15 F0 fields present with inline validation (name, producer, vintage range, wine type enum, bottle size enum, quantity ≥ 0, storage location required). Location Unknown state shown with amber warning when `storage_location_id = null`. "No locations? Create one →" hint when locations list is empty. Success redirects to `/wines/[new_id]` (add) or `/wines/[id]` (edit). `components/TastingNoteForm.tsx` places Occasion and Guest Feedback above the fold before sensory fields. Rating input switches between 5-star radio selector and 100-pt numeric input based on `ratingSystem` prop read from `app_settings`. `date_tasted` pre-filled to today, required with future-date rejection. All pages have correct Server Component wrappers with `notFound()` guards for missing wines.
  </done>
</task>

</tasks>

<verification>
After both tasks complete, verify wave 3c deliverables:

```bash
# All 4 route pages exist
for page in "app/wines/[id]/page.tsx" "app/wines/new/page.tsx" "app/wines/[id]/edit/page.tsx" "app/wines/[id]/tasting-notes/new/page.tsx"; do
  test -f "$page" && echo "✓ $page" || echo "✗ MISSING: $page"
done

# All client components exist
for comp in "components/WineDetailClient.tsx" "components/WineForm.tsx" "components/TastingNoteForm.tsx" "components/ReadinessBadge.tsx" "components/QuantityControls.tsx" "components/DecrementModal.tsx" "components/TastingNotePrompt.tsx"; do
  test -f "$comp" && echo "✓ $comp" || echo "✗ MISSING: $comp"
done

# Critical behavior checks
grep -q "notFound" app/wines/[id]/page.tsx && echo "✓ wine detail 404 guard" || echo "✗ MISSING: notFound in wine detail"
grep -q "getReadinessBadge" app/wines/[id]/page.tsx && echo "✓ readiness badge computed" || echo "✗ MISSING: getReadinessBadge"
grep -q "bottle-events" components/DecrementModal.tsx && echo "✓ bottle-events API" || echo "✗ MISSING: bottle-events call"
grep -q "CELLAR EMPTY" components/ReadinessBadge.tsx && echo "✓ cellar empty badge" || echo "✗ MISSING: cellar empty"
grep -q "quantity === 0" components/QuantityControls.tsx && echo "✓ disabled at 0" || echo "✗ MISSING: disabled check"
grep -q "consumed.*gifted\|gifted.*consumed" components/WineDetailClient.tsx && echo "✓ tasting prompt trigger" || echo "✗ MISSING: prompt logic"
grep -q "isLocationUnknown\|Location Unknown" components/WineForm.tsx && echo "✓ location unknown state" || echo "✗ MISSING: location unknown"
grep -q "5star\|100pt" components/TastingNoteForm.tsx && echo "✓ dual rating system" || echo "✗ MISSING: rating system"
grep -q "occasion" components/TastingNoteForm.tsx && echo "✓ occasion field present" || echo "✗ MISSING: occasion"
grep -q "X-Frame-Options\|frame-ancestors" components/WineDetailClient.tsx components/WineForm.tsx components/TastingNoteForm.tsx 2>/dev/null && echo "WARNING: frame-blocking header found" || echo "✓ no frame-blocking headers"

# TypeScript validity (if tsc available)
npx tsc --noEmit 2>&1 | head -20 || echo "TypeScript check skipped — run manually if needed"
```
</verification>

<success_criteria>
Wave 3c complete when:
- `/wines/[id]` renders: readiness badge (via getReadinessBadge), wine name/producer/vintage header, quantity controls (− opens DecrementModal, + calls PATCH increment, − disabled at qty=0, CELLAR EMPTY badge shown), tasting notes list (reverse-chronological, each shows date/rating/occasion/sensory fields), bottle event log (reverse-chronological), delete with confirmation dialog (redirects to /cellar)
- After Consumed or Gifted event: non-blocking TastingNotePrompt banner with "Add Note" (→ /wines/[id]/tasting-notes/new) and "Skip"
- After Opened/Decanting event: NO prompt banner
- `/wines/new` renders: WineForm with all 15 F0 fields, 750ml default, locations dropdown from API, "No locations? Create one →" hint linking to /locations, inline validation, success redirects to /wines/[new_id]
- `/wines/[id]/edit` renders: WineForm pre-populated from API, Location Unknown state shown when storage_location_id is null with amber warning, same validation, success redirects to /wines/[id]
- `/wines/[id]/tasting-notes/new` renders: TastingNoteForm with wine name+vintage header, date_tasted pre-filled to today, Occasion and Guest Feedback ABOVE sensory fields, rating switches between 5-star radio selector and 100-pt numeric based on app_settings.rating_system, success redirects to /wines/[id]
- No X-Frame-Options or frame-ancestors headers emitted
- All buttons have minimum 44×44px tap targets (minHeight/minWidth 44px)
- TechSur brand applied: Gold #FBCA5C accent on primary CTAs (≤10%), Black #0A0A0A nav bg, Bone #FAFAF7 surface, Montserrat 900 for wine name titles, JetBrains Mono for section labels, 2px border-radius buttons uppercase
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/05-SUMMARY.md` with:
- Files created
- Key implementation decisions (e.g., WineDetailClient as single client boundary, TastingNotePrompt trigger logic)
- Any deviations from spec
- Confirmation that all 4 routes render correct content and no dead links exist
</output>
