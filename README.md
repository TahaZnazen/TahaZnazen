<div align="center">

# Taha Znazen

**Senior Front-End Developer · React · TypeScript · Next.js**

I build data-heavy product interfaces, and I make existing codebases faster and safer to change.

[![Portfolio](https://img.shields.io/badge/Portfolio-tahaznazen.com-111827?style=flat-square)](https://www.tahaznazen.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-taha--znazen-0A66C2?style=flat-square)](https://www.linkedin.com/in/taha-znazen)
![Based in](https://img.shields.io/badge/Based_in-Sousse%2C_Tunisia-374151?style=flat-square)
![Remote](https://img.shields.io/badge/Remote-full_EU_working_day-374151?style=flat-square)
![Status](https://img.shields.io/badge/Open_to-senior_front--end_roles-15803D?style=flat-square)

</div>

---

## About me

I've been building web products since 2020, and since 2023 I've co-led the frontend of a platform used in six European countries. I design in Figma and build in React and TypeScript, so a screen goes from sketch to production with one person who understands both sides.

The work I'm proudest of is often the least visible: the migration nobody on the team wanted to touch, automated tests where there were none, and rules in CI so the same mistake can't come back.

## Selected work

### ELTO · back office for Renault Group / Mobilize
`2023 – now` · frontend co-lead · private codebase

The platform Renault Group / Mobilize teams use to sell, install and support home EV chargers in 6 countries, with about 38,000 orders in France alone.

- Designed its 43 screens in Figma and built them as reusable, typed React components.
- Moved ~1,250 files from Create React App to Vite and pnpm in small, safe steps: **builds went from 8 minutes to under 2**, with zero type errors.
- Rebuilt the rules engine that assigns every order to one of 13 installation partners, recording real save requests as tests first to prove nothing changed for the API.
- Introduced automated testing from zero (Vitest, React Testing Library, Playwright), now running on every pull request.

`React` `TypeScript` `GraphQL` `Apollo Client` `Redux Toolkit` `MUI` `Vite` `Playwright`

### Anagnosis · offline-first PDF reader · [source](https://github.com/TahaZnazen/margin)
`2026` · product owner and architect

Read, highlight and take notes on PDFs, with or without a connection. Notes save on the device first and sync between devices in the background.

- Highlights are anchored to the PDF itself, so they survive zoom, rotation and export (Markdown, annotated PDF or a full backup).
- Row-level security on every user table, so each user can only read and change their own data.
- The reader renders only the pages in view and frees memory as you scroll, so large books stay smooth.
- Built spec-first in phases with Claude Code agents, each phase gated by Vitest, Playwright and axe checks in CI.

`Next.js 16` `React 19` `Supabase` `PowerSync` `PDF.js` `PWA`

### Pre-accounting SaaS for accounting firms
`2026 – now` · co-founder, frontend · early stage

Accounting firms upload their clients' invoices, check each one beside its PDF, and post it to the books.

- A typed API client generated from the backend's OpenAPI spec, with every response checked at the boundary.
- Invoice posting that's safe to retry: if a response is lost, the app checks what really happened before trying again.
- A shared component library with a Storybook story for every component.

`React 19` `TanStack Router · Query · Table` `shadcn/ui` `Storybook` `Zod`

### Chwicha · online clothing store · [chwicha.shop](https://chwicha.shop)
`Jan – Jun 2026` · sole developer, working directly with the owner

A live store in Tunisia, plus the admin the owner runs the business from.

- Checkout locks stock in a database transaction, so the last item in a size can't be sold twice.
- Filters live in the URL, so back, refresh and shared links keep your selection.
- The owner changes delivery, returns and catalog rules without a developer.

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `TanStack Table` `Zod`

More case studies, with screens and the story behind each decision, are on **[tahaznazen.com](https://www.tahaznazen.com/)**.

## How I work

1. **Agree on the contract first.** Payloads, schemas and acceptance checks are written down before the UI is built.
2. **Ship in small, reversible steps.** One phase per pull request, each one live before the next starts.
3. **Turn mistakes into checks.** A type-check gate, lint rules that block regressions, and screenshot tests that catch layout shifts.
4. **Stay close to the people using it.** I demo to the client every week and turn their feedback into scoped work.
5. **Use AI deliberately.** I write the spec, Claude Code agents build one bounded step at a time, and I review every diff before it merges.

## Toolbox

| | |
|---|---|
| **Frontend** | React, TypeScript, Next.js, GraphQL (Apollo Client), Redux Toolkit, TanStack Query / Table / Router, React Hook Form, Zod |
| **UI** | MUI, Tailwind CSS, shadcn/ui, Storybook, Figma, design systems, WCAG 2.2 |
| **Data and APIs** | Node.js, REST, OpenAPI, PostgreSQL, Prisma, Supabase |
| **Quality** | Vitest, React Testing Library, Playwright, axe, GitHub Actions, Docker |

---

<div align="center">

Arabic (native) · English (advanced) · French (B2)

**[tahaznazen.com](https://www.tahaznazen.com/) · [LinkedIn](https://www.linkedin.com/in/taha-znazen)**

</div>
