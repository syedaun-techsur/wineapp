---
wave: 1
domain: database
depends_on: []
features: [F0, F1, F2, F4, F5, F6]
objective: "Create all PostgreSQL tables and indexes — wines, storage_locations, bottle_events, tasting_notes, app_settings — with exact constraints, FKs, CHECK clauses, and indexes. Auto-migration via npm run migrate on container start."
estimated_plans: 1
---
wave: 2
domain: backend
depends_on: [1]
features: [F0, F1, F2, F4, F5, F6]
objective: "Implement all API route handlers (GET/POST/PUT/DELETE for wines, locations, bottle-events, tasting-notes, settings, dashboard), shared DB pool/transaction helpers, parameterized query patterns, and the pure getReadinessBadge() utility shared across F3/F5/F6."
estimated_plans: 2
---
wave: 3
domain: frontend
depends_on: [2]
features: [F0, F1, F2, F3, F4, F5, F6]
objective: "Build all 7 App Router routes and their Server/Client Components: Dashboard (F6), Cellar list with client-side search/filter/sort/sessionStorage (F3), Wine CRUD forms and detail (F0/F1/F4/F5), Storage Locations manager (F2), Tasting Note form (F4), Readiness badges (F5). Apply TechSur brand (Montserrat/Open Sans/JetBrains Mono, Gold accent, WCAG 2.1 AA)."
estimated_plans: 3
---
wave: 4
domain: integration
depends_on: [1, 2, 3]
features: [F0, F1, F2, F3, F4, F5, F6]
objective: "Wire docker-compose.yml (db + app services, healthcheck, named volume), Dockerfile (entrypoint: npm run migrate && npm start), next.config.mjs (no X-Frame-Options DENY, bind 0.0.0.0:3000, no next.config.ts), DATABASE_URL host=db, and smoke-test all 7 routes returning HTTP 200."
estimated_plans: 1
