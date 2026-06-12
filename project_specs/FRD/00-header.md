# FRD: SimpleWineApp (wineapp)

**Version:** 1.0  
**Project Acronym:** wineapp  
**Date:** 2026-06-12  
**Status:** Draft  
**Derived from:** PRD-wineapp.md v1.0  

---

## Scope

This Functional Requirements Document specifies the exact behavior, inputs, outputs, validation rules, API contracts, database schema, and error handling for all features of SimpleWineApp. It is the authoritative reference for implementation. The app is a single-user, mobile-first wine collection manager built on Next.js 14 (App Router), PostgreSQL 16, and deployed via Docker Compose. There is no authentication layer.

---

## How to Read This Document

- **FR-IDs** follow the pattern `F{feature_num}-FR-{seq}` (e.g., `F0-FR-01`). They are unique across the document.
- **Feature chunks** are numbered `F00`–`F06` matching PRD feature IDs F0–F6.
- **Cross-feature chunks** (`Y0`–`Y3`) hold consolidated schema, API, errors, and integrations.
- Per-feature API and schema sections summarize; full specs live in `Y1-api.md` and `Y0-schema.md`.
- HTTP status codes follow RFC 9110.
- All request/response bodies are JSON unless stated otherwise.
- SQL DDL uses PostgreSQL 16 syntax.

---

## Conventions

| Symbol | Meaning |
|--------|---------|
| `(R)` | Required field / parameter |
| `(O)` | Optional field / parameter |
| `→` | Leads to / triggers |
| `§` | Section reference |
| `[id]` | Dynamic route segment (Next.js) |

---

## Application Routes

| Route | Page | Features |
|-------|------|---------|
| `/` | Collection Dashboard | F6 |
| `/cellar` | Collection / Cellar List | F0, F3, F5 |
| `/wines/new` | Add Wine Form | F0, F2 |
| `/wines/[id]` | Wine Detail | F0, F1, F4, F5 |
| `/wines/[id]/edit` | Edit Wine Form | F0, F2, F5 |
| `/wines/[id]/tasting-notes/new` | Add Tasting Note Form | F4 |
| `/locations` | Storage Locations Management | F2 |

---

## Table of Contents

1. [F00: Wine Inventory CRUD](./F00-wine-inventory-crud.md)
2. [F01: Quantity & Bottle Status](./F01-quantity-bottle-status.md)
3. [F02: Storage Locations](./F02-storage-locations.md)
4. [F03: Search & Filter](./F03-search-filter.md)
5. [F04: Tasting Notes & Ratings](./F04-tasting-notes-ratings.md)
6. [F05: Drinking Window](./F05-drinking-window.md)
7. [F06: Collection Dashboard](./F06-collection-dashboard.md)
8. [Y0: Database Schema (DDL)](./Y0-schema.md)
9. [Y1: API Endpoint Catalog](./Y1-api.md)
10. [Y2: Cross-Feature Error Catalog](./Y2-errors.md)
11. [Y3: Integration Points](./Y3-integrations.md)

---

## Shared Terminology

| Term | Definition |
|------|-----------|
| **Wine Record** | A single database row in the `wines` table representing one wine SKU in the cellar |
| **Bottle Event** | An immutable log entry recording a bottle leaving the cellar (Consumed, Gifted, Opened/Decanting) |
| **Tasting Note** | A structured evaluation record linked to a wine, covering appearance, aroma, flavor, finish, and a rating |
| **Storage Location** | A named physical place where bottles are stored (e.g., "Basement Rack A") |
| **Drinking Window** | The user-supplied year range (start_year–end_year) during which a wine is considered at peak readiness |
| **Readiness Badge** | A computed UI label derived from the drinking window vs. the current year |
| **Cellar Empty** | State where a wine's quantity = 0; record is retained for history |
| **Location Unknown** | State where a wine's `storage_location_id` is NULL due to its location being deleted |
| **Rating Scale** | Either "5star" (1–5 stars) or "100pt" (1–100 points); configured once in `app_settings` |
| **Server Action** | A Next.js 14 App Router server-side async function invokable from a Client Component form |
| **Server Component** | A Next.js 14 React component that renders on the server with direct DB access |
| **API Route** | A Next.js App Router handler under `app/api/` responding to HTTP requests |

---

## Critical Technical Constraints (Enforced Throughout FRD)

1. **Config file:** `next.config.mjs` ONLY — never `next.config.ts` (Next 14 hard-errors)
2. **No authentication:** No login page, no session management, no auth middleware
3. **No frame-blocking headers:** `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors` MUST NOT be emitted
4. **Database:** PostgreSQL 16; `DATABASE_URL` host MUST be `db` (Docker Compose service name)
5. **Migrations:** SQL files in `db/` or `lib/migrations/`; auto-run via `npm run migrate` on container start
6. **Quantity guard:** Quantity never goes below 0; enforced both client-side (disabled button) and server-side
7. **Location deletion:** Non-destructive — sets `storage_location_id = NULL` on affected wines
8. **Vintage constraint:** 1900 ≤ vintage ≤ current year + 1

---
