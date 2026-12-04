# Dive Atlas

Dive Atlas is an open-source scuba diving seasonality atlas. This repository is in the planning phase. Start application implementation after the owner reviews the decisions in the implementation plan.

- [Product requirements](docs/product-requirements.md) defines scope and acceptance criteria.
- [Architecture](docs/architecture.md) describes application boundaries, URL state, and hosting.
- [Data model](docs/data-model.md) defines evidence, geographic scope, and validation.
- [Implementation plan](docs/implementation-plan.md) tracks review decisions and delivery phases.

Use React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zod, Vitest, and static JSON on Netlify. Preserve the public `/scuba/` path in asset URLs and shared links.

Attach sources and last-verified dates to published claims. Preserve gaps and geographic scope. Keep diving conditions and wildlife encounters independent. Follow the data model when adding records.

Verify changes at their normal entry points. Once the app exists, run the affected tests and production build. For routing changes, verify the production base path and proxied requests.
