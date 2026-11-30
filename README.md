# BetterAlcala — Municipal Civic Portal

Public civic information portal for the **Municipality of Alcala, Pangasinan**, built on an editorial broadsheet & government-form design system.

- **Live Main Portal:** [https://betteralcala.org/](https://betteralcala.org/)
- **Fiscal & Budget Subdomain:** [https://budget.betteralcala.org/](https://budget.betteralcala.org/)

---

## Key Features

- **Municipal Services Directory (`/services`):** Step-by-step procedures, requirements, fees, and office desks (Local Civil Registrar, BPLO / BOSS, MSWDO / AICS, Treasury, RHU, Engineering).
- **Government & Officials (`/government`, `/officials`):** Municipal executive and legislative leadership, department directory, and barangay governance details.
- **Barangay & Municipal Statistics (`/statistics`):** Population, land area, and civic indicators across all 21 barangays of Alcala.
- **Legislative Hub (`/legislative`):** Sangguniang Bayan ordinances, resolutions, and legislative frameworks (`/legislative/ordinance-framework`, `/legislative/resolution-framework`).
- **Budget Transparency Redirects:** `/budget`, `/tracker`, `/budgetdocs`, `/contracts`, and `/transparency` redirect seamlessly to the dedicated budget portal at `https://budget.betteralcala.org/`.
- **Weather, News & Hotlines (`/weather`, `/news`, `/contact`):** Local weather forecast, municipal advisories, and verified emergency/agency hotlines.
- **Multilingual & Searchable:** Language switcher (`English`, `Filipino`, `Ilocano`) and `⌘K` / `Ctrl+K` command search modal.
- **SEO & PWA Ready:** Static route metadata prerendering (`scripts/prerender-meta.mjs`) and offline service worker support (`vite-plugin-pwa`).

---

## Tech Stack

- **Frontend:** React 19, TypeScript, React Router v7, Tailwind CSS v4, `lucide-react`, `bootstrap-icons`
- **Build & Tooling:** Vite 8, `vite-plugin-pwa`, `tsx`
- **Backend / Data:** Express (`server.ts`), Firebase, static civic JSON datasets in `public/` and `src/data/`

---

## Routes

| Route | Description |
| :--- | :--- |
| `/` | Home page (municipal overview, 5-year budget summary, brief history, hotlines) |
| `/services`, `/services/:category` | Municipal services directory |
| `/service-details/:id` | Detailed procedure & requirements for a service |
| `/government` | Municipal government overview & departments |
| `/officials` | Elected & appointed officials directory |
| `/statistics`, `/statistics/:barangay` | Municipal & barangay-level statistics |
| `/legislative` | Sangguniang Bayan ordinances & resolutions |
| `/legislative/ordinance-framework` | Ordinance drafting & enactment guide |
| `/legislative/resolution-framework` | Resolution drafting & enactment guide |
| `/news` | Municipal news & advisories |
| `/weather` | Local weather conditions & advisories for Alcala |
| `/contact` | Municipal contact details & emergency hotlines |
| `/faq` | Frequently asked questions |
| `/sitemap` | Portal sitemap |
| `/privacy`, `/terms`, `/accessibility` | Legal & accessibility notices |
| `/budget`, `/tracker`, `/budgetdocs`, `/contracts`, `/transparency` | Redirects to `https://budget.betteralcala.org/` |

---

## Getting Started

### Prerequisites

- Node.js 20+ and npm (or Bun)

### Install & Run Locally

```bash
npm install
npm run dev
```

### Available Scripts

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start the local development server (`tsx server.ts`) |
| `npm run lint` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm run build` | Build production bundle and prerender route SEO metadata |
| `npm run preview` | Preview the production Vite build |
| `npm run start` | Run the production Node server (`node server.ts`) |
| `npm run validate:data` | Validate civic JSON datasets (`scripts/validate-data.mjs`) |
| `npm run seed:check` | Check official data sources (`scripts/seed-official-sources.mjs`) |
| `npm run sync:budget` | Sync BetterGov national budget data (`scripts/sync-bettergov-budget.mjs`) |

---

## Project Structure

```text
betteralcala/
├── index.html              # Root HTML shell, fonts, and base SEO metadata
├── server.ts               # Express server entry point
├── vite.config.ts          # Vite + Tailwind v4 + PWA configuration
├── scripts/
│   ├── prerender-meta.mjs  # Per-route static HTML SEO metadata generator
│   ├── sync-bettergov-budget.mjs
│   ├── seed-official-sources.mjs
│   └── validate-data.mjs
├── public/                 # Static assets, icons, and civic JSON datasets
└── src/
    ├── App.tsx             # Route definitions & lazy-loaded pages
    ├── components/         # Layout chrome (Header, Footer, CommandSearchModal) & v2 UI primitives
    ├── contexts/           # AuthContext and LanguageContext (en / fil / ilo)
    ├── data/               # Municipal info, services, officials, translations
    ├── hooks/              # Weather & civic dataset hooks
    ├── pages/              # Route page components
    └── styles/             # Editorial broadsheet CSS tokens and overrides
```
