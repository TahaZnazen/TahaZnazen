## Taha Znazen

**Senior Front-End Engineer.** Frontend architecture, migrations and quality for data-heavy B2B products.

Since 2023 I've co-led the frontend of **ELTO**, the back office Renault Group / Mobilize use to sell, install and support home EV chargers in 6 European countries. Most of my job is keeping a large, shared TypeScript codebase fast, consistent and safe to change while the product keeps shipping.

### Impact at ELTO

- **Planned and led the toolchain migration nobody wanted to touch:** ~1,250 files from Create React App to Vite and pnpm, in phased pull requests, each one live in production before the next. Builds went from 8 minutes to under 2, with type errors down to zero across 3 packages.
- **Set the frontend architecture standard and made it enforceable:** wrote the standard and the migration guides the team follows, then added a CI ratchet that blocks new violations. 10 feature areas moved over, including a 112-file restructure.
- **Rebuilt the engine that routes every order to one of 13 installation partners:** moved the rules out of React into a fully tested TypeScript domain layer, and proved the API saw no change by replaying recorded save requests before switching.
- **Introduced automated testing from zero:** Vitest, React Testing Library and Playwright, including screenshot checks that catch layout shifts, on every pull request.
- **Work directly with the client and the backend team:** weekly demos to Renault Group / Mobilize, API contracts agreed with the backend team, code review, and guidance for interns.

### Also building

- **Co-founder, early-stage pre-accounting SaaS for accounting firms.** I own the frontend architecture: 19 written decision records, a typed client generated from the backend's OpenAPI spec, idempotent writes that recover safely from lost responses, and a shared component library documented in Storybook.
- **[Anagnosis](https://github.com/TahaZnazen/margin)** (source public). An offline-first PDF reader: local-first sync with PowerSync and Supabase, row-level security, and highlights anchored to the PDF itself. I designed the architecture and contracts, and Claude Code agents built it phase by phase behind Vitest, Playwright and axe gates in CI.

### How I work

Contract first, small reversible steps, and checks instead of promises. I use AI agents daily, inside a written spec with acceptance gates, and I review every diff that merges.

**Stack:** React, TypeScript, Next.js, GraphQL / Apollo, Redux Toolkit, TanStack Query and Router, MUI, Tailwind, shadcn/ui · Node.js, PostgreSQL, Prisma, Supabase · Vitest, Playwright, GitHub Actions, Docker · Figma

---

Sousse, Tunisia · remote, full EU working-day overlap · open to senior front-end and product engineering roles

[tahaznazen.com](https://www.tahaznazen.com/) (case studies) · [LinkedIn](https://www.linkedin.com/in/taha-znazen)
