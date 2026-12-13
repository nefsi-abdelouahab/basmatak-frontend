# Basmatak Tatatoua — Frontend

![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38BDF8?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-22C55E)

The Next.js frontend for **Basmatak Tatatoua (بصمتك تطوع)**, a volunteer
marketplace where organizations publish volunteering opportunities, volunteers
apply and submit evidence of their contributions, and verified experiences
become a public **trust layer** that anyone can check and share.

This repository contains the complete web application: public discovery, the
volunteer and organization workspaces, the admin console, public verification
pages, and the in-app AI assistant.

> **Backend repository:** [nefsi-abdelouahab/basmatak-backend](https://github.com/nefsi-abdelouahab/basmatak-backend)

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Routes](#routes)
- [Internationalization & RTL](#internationalization--rtl)
- [Design system](#design-system)
- [Testing](#testing)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### Public experience

- Landing page with live platform highlights.
- Opportunity discovery with filters, search, cursor pagination, and detail
  pages (shareable slug or database id).
- Organization profiles with reliability, activity, and public opportunities.
- Talent directory with opt-out public volunteer profiles and a print-ready
  CV page.
- Public certificate verification by code (`/verify/:code`).
- Guest users can browse all public pages; any authenticated action (apply,
  save, review) redirects to login.

### Authentication

- Register, login, logout, email verification, forgot/reset password.
- Access/refresh JWT flow with automatic, single-flight token refresh on `401`
  and session-expired handling.
- Role-aware shells and guards for volunteer, organization, and admin areas.

### Volunteer workspace

- Dashboard with recommended opportunity feeds, volunteer stats, and suggestions.
- Opportunity application flow with an optional message.
- Favorites (saved opportunities) with live card state.
- Tasks and participation details, evidence submission with media uploads.
- Verified experience cards with downloadable PDF attestation.
- Public profile, portfolio, skills, availability, visibility toggles, and
  account/session settings.

### Organization workspace

- Guided onboarding and profile completion with a verification dossier.
- Opportunity creation, editing, publishing, and closing.
- Applicant inbox with status transitions and review actions.
- Participant roster, aggregates, and organization activity feed.
- Submission review (approve or request changes) and experience records
  with CSV export.
- Public organization page and talent discovery.

### Admin console

- Platform analytics dashboard.
- Searchable, filterable lists for volunteers, organizations, opportunities,
  and verifications, with CSV exports.
- Moderation actions, participant dossiers, and status histories.
- Reports queue, audit logs, and platform settings.

### AI assistant

- Chat widget available across the app, streaming answers over SSE.
- Answers are grounded in platform data and the backend knowledge base, and
  cite their sources with links and cards.
- Handles quota/degraded/disabled states gracefully with localized messages.

### Platform behavior

- Full English/Arabic UI with correct RTL layout and locale-aware formatting.
- Responsive at desktop, tablet, and mobile breakpoints, including mobile
  bottom navigation.
- Centralized system-state screens (maintenance, forbidden, not found, server
  error, offline).
- Toast notifications, accessible dialogs, keyboard-friendly navigation, and
  reduced-motion support.

---

## Tech stack

| Layer | Choice |
|---|---|
| Framework | [Next.js 14.2](https://nextjs.org) (App Router, React 18) |
| Language | TypeScript 5.6 (`strict`, `noUnusedLocals`, `noUnusedParameters`) |
| Styling | [Tailwind CSS 3.4](https://tailwindcss.com) driven by central design tokens |
| Data fetching | [TanStack Query 5](https://tanstack.com/query) + typed Axios modules |
| HTTP | [Axios 1](https://axios-http.com) with JWT + refresh interceptors |
| i18n | [next-intl 3.25](https://next-intl-docs.vercel.app) (`en`, `ar`, RTL) |
| Validation | [Zod 3](https://zod.dev) |
| UI feedback | [Sonner](https://sonner.emilkowal.ski) toasts, [Lucide](https://lucide.dev) icons |
| Unit/component tests | [Vitest 2](https://vitest.dev) + Testing Library |
| End-to-end tests | [Playwright 1.48](https://playwright.dev) |
| Runtime | Node.js 20+ |

---

## Requirements

- **Node.js >= 20 LTS** and **npm >= 10**
- The backend API running and reachable (local default:
  `http://localhost:5000/api/v1`). See the
  [backend repository](https://github.com/nefsi-abdelouahab/basmatak-backend)
  for setup instructions.
- First-time Playwright users need browser binaries:
  `npx playwright install chromium`

---

## Getting started

```bash
git clone https://github.com/nefsi-abdelouahab/basmatak-frontend.git
cd basmatak-frontend
npm install
```

Create `.env.local` in the repository root:

```ini
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api/v1
```

Then start the development server:

```bash
npm run dev
```

Open:

- English: <http://localhost:3000/en>
- Arabic (RTL): <http://localhost:3000/ar>

The root URL redirects to the default locale (`en`). Log in with an account
created through the registration flow, or with the admin account seeded by the
backend.

### Production build locally

```bash
npm run build
npm run start          # serves the production build on http://localhost:3000
```

> `NEXT_PUBLIC_*` values are inlined at **build time**. Set
> `NEXT_PUBLIC_API_BASE_URL` before `npm run build`, not only before
> `npm run start`.

---

## Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Recommended | `http://localhost:3000/api/v1` | Base URL of the backend API, including `/api/v1`. Public and embedded in the browser bundle. |

Notes:

- Without the variable the app falls back to `http://localhost:3000/api/v1`,
  which only works if the backend also runs on port `3000`.
- Never put secrets in `NEXT_PUBLIC_*` variables — they are visible to every
  visitor.
- The backend must allow the frontend origin through its `CORS_ORIGIN`
  allowlist (for example `http://localhost:3000`).

---

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload (`http://localhost:3000`). |
| `npm run build` | Production build (also validates types and pages). |
| `npm run start` | Serve the production build. |
| `npm run lint` | ESLint with the Next.js configuration. |
| `npm test` | Run all Vitest unit, component, and architecture-gate tests. |
| `npm run test:e2e` | Run the Playwright end-to-end suite. |

### Running end-to-end tests

The Playwright config starts `next start` on port **3100**, so build first:

```bash
npm run build
npm run test:e2e
```

Most specs stub backend responses with `page.route(...)`, so the e2e suite does
not need a live backend or database.

Run a single spec or test:

```bash
npx playwright test e2e/auth.spec.ts
npx vitest run src/lib/api/auth.test.ts
```

---

## Project structure

```text
frontend/
├── e2e/                        # Playwright specs (33 files, route-mocked)
├── public/                     # Static assets
├── src/
│   ├── app/
│   │   ├── [locale]/           # Every screen, locale-prefixed (/en, /ar)
│   │   │   ├── (auth)/         # Login, register, password, email verification
│   │   │   ├── (public)/       # Landing, opportunities, talents
│   │   │   ├── (shared)/       # Public org/volunteer/opportunity/verify pages
│   │   │   ├── volunteer/      # Volunteer workspace
│   │   │   ├── org/            # Organization workspace
│   │   │   ├── admin/          # Admin console
│   │   │   └── system/         # Maintenance / error state screens
│   │   ├── layout.tsx          # Root layout
│   │   └── globals.css         # Tailwind layers + CSS variables
│   ├── components/
│   │   ├── ui/                 # Buttons, inputs, cards, tables, dialogs, ...
│   │   ├── shell/              # Navbar, sidebar, bottom nav, page shells
│   │   ├── guards/             # Auth/role/session guards
│   │   ├── profile/            # Shared profile primitives
│   │   ├── system/             # System-state UI
│   │   └── ai-agent/           # Chat launcher, panel, messages, sources, cards
│   ├── hooks/                  # TanStack Query hooks, one domain per file
│   ├── i18n/                   # Locale routing, request config, navigation
│   ├── lib/
│   │   ├── api/                # Typed API modules over one Axios client
│   │   ├── auth/               # Token storage and session hooks
│   │   ├── errors/             # Error mapping and messages
│   │   └── profile/            # Profile helpers
│   ├── messages/               # Feature-scoped en/ar catalogs + parity tests
│   ├── theme/                  # Design tokens, CSS variables, contrast tests
│   ├── gate/                   # Architecture and contract gate tests
│   └── middleware.ts           # next-intl locale routing
├── next.config.mjs             # next-intl plugin
├── tailwind.config.ts          # Tailwind theme derived from tokens
├── playwright.config.ts        # E2E config (port 3100)
└── vitest.config.ts            # Unit test config (`@` -> src)
```

---

## Architecture

### Routing

- Every route lives under `app/[locale]`, so URLs are always locale-prefixed
  (`/en/...`, `/ar/...`). `src/middleware.ts` handles the root redirect and
  catches unprefixed app routes.
- Route groups separate concerns without changing URLs:
  `(auth)`, `(public)`, and `(shared)` for pages reachable by guests and
  signed-in users, while `volunteer`, `org`, `admin`, and `system` render
  authenticated or state-specific shells.
- The `[locale]` layout sets the language, direction (`ltr`/`rtl`), and font.

### Data access

- There is exactly **one** Axios instance (`src/lib/api/index.ts`). Domain
  modules under `src/lib/api/*` expose typed functions — one per backend
  endpoint — and never build their own clients.
- The client attaches the access token, performs a single-flight refresh on
  `401`, retries the original request once, and clears the session if refresh
  fails.
- Errors are normalized to the backend shape
  `{ statusCode, code, message, details? }` by `src/lib/api/errors.ts`, which
  screens map to localized states.
- Components consume data only through TanStack Query hooks in `src/hooks/`,
  never through ad-hoc `fetch`/Axios calls.
- Streamed downloads (CSV/PDF) and the AI SSE stream share dedicated helpers
  (`download.ts`, `sse.ts`, `aiAgent.ts`).

### Authentication & session

- Tokens are stored behind the `TokenStore` interface in
  `src/lib/auth/storage.ts`: in-memory on the server, `localStorage` in the
  browser (key `basmatak.auth.tokens`).
- `useAuth` exposes the current user, role checks, login/logout, and session
  state. Guards redirect guests to login and block wrong-role access.
- Logout and refresh failure publish a single "auth cleared" event so
  dependent state (such as chat history) resets consistently.

### State & UI patterns

- Server data is cached by TanStack Query with domain-scoped query keys;
  mutations invalidate the related keys.
- Toasts go through `src/lib/notify.ts` (Sonner), with translated messages.
- Shared primitives live in `components/ui`; screens compose them rather than
  re-implementing styles.
- All interactive elements are keyboard reachable, dialogs trap focus, and
  motion respects `prefers-reduced-motion`.

---

## Routes

| Area | Example paths | Access |
|---|---|---|
| Public | `/en`, `/en/opportunities`, `/en/opportunities/:idOrSlug`, `/en/talents`, `/en/orgs/:slug`, `/en/volunteers/:username`, `/en/volunteers/:username/cv` | Guest |
| Trust | `/en/verify`, `/en/verify/:code` | Guest |
| Auth | `/en/login`, `/en/create-account`, `/en/forgot-password`, `/en/reset-password`, `/en/verify-email` | Guest |
| Volunteer | `/en/volunteer/dashboard`, `/opportunities`, `/applications`, `/tasks`, `/experiences`, `/favorites`, `/portfolio`, `/profile`, `/settings` | Volunteer |
| Organization | `/en/org/dashboard`, `/profile`, `/complete-profile`, `/opportunities`, `/applications`, `/participants`, `/contributions`, `/experiences`, `/verification-dossier`, `/discover-talents`, `/settings` | Organization |
| Admin | `/en/admin/dashboard`, `/volunteers`, `/organizations`, `/opportunities`, `/verifications`, `/reports`, `/audit-logs`, `/settings` | Admin |
| System | `/en/system/:state` | Public |

Dynamic detail pages exist for applications, participations/submissions,
opportunities, organization profiles, talent profiles, and verification
results.

---

## Internationalization & RTL

- `next-intl` with two locales: `en` (default) and `ar`.
- Every string lives in a feature catalog:
  `src/messages/<feature>/en.json` and `ar.json`. JSX never contains literal
  UI copy.
- Parity tests assert that both catalogs expose the same keys and that every
  key used by the app is translated.
- Arabic sets `dir="rtl"`, swaps to the Arabic font stack, and relies on
  logical CSS properties (`margin-inline`, `padding-inline`, `inset-inline`)
  so layouts mirror correctly.
- Dates, numbers, and relative times are formatted through `next-intl`
  formatters with the active locale.

**When adding UI copy:** add the key to *both* `en.json` and `ar.json` of the
owning feature, then run `npm test` to confirm parity.

---

## Design system

- The single source of truth is `src/theme/tokens.ts`; Tailwind
  (`tailwind.config.ts`) and CSS variables (`src/theme/tokens.css`) are derived
  from it.
- Components must not hardcode colors, radii, shadows, or type sizes. Theme
  gate tests (`src/theme/*.test.ts`, `src/gate/theme-audit.test.ts`) fail on
  raw values.
- The visual language is a warm, light civic identity: near-black actions, a
  gold accent reserved for emphasis, and green reserved for verification or
  success.
- Layouts target desktop (>= 1280 px), tablet (1024–1279 px), and mobile
  (<= 768 px, with bottom navigation).

---

## Testing

```bash
npm run lint
npm test
npm run build
npm run test:e2e   # after build
```

The suite covers:

- **API layer** — request/response contracts, refresh-and-retry, error
  mapping, streamed downloads, SSE parsing.
- **Hooks and components** — auth, favorites, tasks, submissions, AI chat,
  admin dialogs, forms, and validation.
- **Architecture gates** — route coverage, API-layer discipline, theme token
  usage, i18n parity, contract spot checks, RTL/scrollbar audits.
- **End-to-end flows** — landing, auth, public profiles, volunteer account,
  org workspace, admin moderation, verify pages, AI assistant, favorites,
  responsive gate screens.

There are currently **90+ Vitest files** and **33 Playwright specs**. E2E tests
run against a production build with mocked API responses, so they are
deterministic and need no database.

---

## Deployment

The app is a standard Next.js server application and can be hosted on Vercel or
any Node.js 20 host (Render, Railway, Fly.io, a container, ...).

1. Set `NEXT_PUBLIC_API_BASE_URL` to the deployed backend URL **at build time**,
   for example `https://basmatak-backend.onrender.com/api/v1`.
2. Build and start:

   ```bash
   npm ci
   npm run build
   npm run start
   ```

3. Add the frontend origin to the backend's `CORS_ORIGIN` allowlist and the
   backend origin to any deployment allowlists.
4. Ensure locale redirects reach the Node server (do not strip `/en` or `/ar`
   prefixes at the CDN/proxy).

On Vercel, the defaults work: import the repository, add the environment
variable, and deploy. The app does not need any secret environment variables.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Every screen shows a network error | `NEXT_PUBLIC_API_BASE_URL` is missing or wrong, or the backend is not running. Remember the fallback is port `3000`. |
| API calls fail with CORS errors | Add the exact frontend origin (scheme, host, port) to the backend's `CORS_ORIGIN`. Wildcards are rejected by the API. |
| Login succeeds but requests still return `401` | Confirm the backend's `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` are set and stable across restarts. |
| Root URL shows a 404 or blank page | Keep the locale middleware at `src/middleware.ts` (a root-level `middleware.ts` is not loaded by this Next version). |
| Arabic layout is not mirrored | Use `/ar/...`; the locale layout sets `dir="rtl"`. Avoid physical CSS margins in new components. |
| `npm run test:e2e` cannot start the server | Run `npm run build` first and free port `3100`. |
| Playwright reports missing browsers | Run `npx playwright install chromium`. |
| A theme change is ignored | Change the token in `src/theme/tokens.ts`, not a Tailwind class or CSS literal. |
| Production build uses the wrong API | `NEXT_PUBLIC_*` values are inlined at build time; rebuild after changing them. |

---

## Contributing

1. Create a branch from `main`:
   `feat/<topic>`, `fix/<topic>`, or `chore/<topic>`.
2. Keep changes consistent with the architecture:
   - API calls only through `src/lib/api/*` and TanStack Query hooks.
   - UI copy in both locale catalogs.
   - Design values only in `src/theme/tokens.ts`.
   - One hook module per domain.
3. Before opening a pull request, run:

   ```bash
   npm run lint
   npm test
   npm run build
   npm run test:e2e
   ```

4. Use conventional commit messages, for example
   `feat(favorites): add saved opportunity cards` or
   `fix(auth): refresh session before retrying`.
5. Describe the user-visible change and any backend contract change in the PR.

---

## License

Released under the [MIT License](./LICENSE).

Copyright (c) 2026 Nefsi Abdelouahab.
