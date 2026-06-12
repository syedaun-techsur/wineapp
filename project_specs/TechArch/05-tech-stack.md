---

## 6. Technology Stack

### Framework & Runtime

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Runtime | Node.js | 20 LTS | JavaScript runtime (Alpine-based Docker image) |
| Framework | Next.js | 14.x | App Router; Server Components; API routes; Server Actions |
| Language | TypeScript | 5.x | Type-safe application code |
| React | React | 18.x | UI component library (bundled with Next.js 14) |

### Database

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Database | PostgreSQL | 16 | Primary data store; named volume persistence |
| DB Driver | `pg` (node-postgres) | 8.x | Raw SQL queries; connection pooling |
| UUID generation | `pgcrypto` extension | — | `gen_random_uuid()` for primary keys |

### Styling

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| CSS Foundation | USWDS | 3.x | U.S. Web Design System base; accessible components |
| Brand Overlay | Custom CSS variables | — | TechSur brand: Gold #FBCA5C, Black #0A0A0A, Bone #FAFAF7 |
| Typography | Montserrat | 900 | Display headings, wine names |
| Typography | Open Sans | 400, 600 | Body text, form labels |
| Typography | JetBrains Mono | 400 | Uppercase labels, badges, metadata |
| Font loading | `next/font/google` | — | Automatic font optimization (or self-hosted fallback) |

### Container & Infrastructure

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Containerization | Docker | Latest stable | App container build |
| Orchestration | Docker Compose | v2 | Two-service local stack (`db` + `app`) |
| Base image | `node:20-alpine` | 20-alpine | Minimal app container |
| DB image | `postgres:16` | 16 | PostgreSQL service |

### Key Dependencies (`package.json`)

| Package | Version | Purpose |
|---------|---------|---------|
| `next` | `14.x` | Framework |
| `react` | `18.x` | UI library |
| `react-dom` | `18.x` | DOM rendering |
| `pg` | `^8.11` | PostgreSQL driver |
| `@types/pg` | `^8.11` | TypeScript types for pg |
| `typescript` | `^5` | TypeScript compiler |
| `@types/node` | `^20` | Node.js types |
| `@types/react` | `^18` | React types |
| `@types/react-dom` | `^18` | React DOM types |

No ORM, no migration framework, no authentication library, no external API SDKs.

### Config File Constraint

**`next.config.mjs` ONLY.** Next.js 14 hard-errors if it finds `next.config.ts` in the repository root. The config file MUST use `.mjs` (ESM) or `.js` (CommonJS) extension. This constraint is enforced by a pre-commit check and documented in `AGENTS.md`.

---
