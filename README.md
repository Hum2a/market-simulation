# LifeSmart

**A classroom app for paper trading, group market simulations, and short investing lessons.**

[![Vue 3](https://img.shields.io/badge/vue-3.x-42b883)](https://vuejs.org/)
[![Firebase](https://img.shields.io/badge/firebase-auth%20%26%20firestore-ffca28)](https://firebase.google.com/)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

LifeSmart (repository name `market-simulation`) lets students build a stock portfolio with live quotes, walk a group through a multi-quarter asset simulation, and work through a short investing course. Teachers and developers get user management, access codes, and portfolio assignment. Nothing here places a real trade.

There is no public demo in this repository. Run it locally with the steps below.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

### Stock portfolios

- Create, append, display, and (for admins) assign or delete portfolios
- Separate desktop and mobile screens for create, display, and append
- Charts with Chart.js (line, pie, and portfolio history) and company logos
- Quotes from Finnhub for a fixed set of large companies, cached in Firestore
- Daily series from Alpha Vantage, and a once-a-day USD to GBP rate
- Login streak, sticky notes, and a stock-market page for admins

### Group market simulation

- Create a group and allocate across equities, bonds, real estate, and commodities
- Step a simulation quarter by quarter or run it through
- Review results, past runs, and award-style summaries (largest gain or loss, comeback, steady hand, highest portfolio)

### Learning

- A basics-of-financial-literacy page
- An investing mini-course with lesson pages and an exam
- Email/password accounts, including a forgotten-password flow on the login page

### Access

- **Student:** portfolios and the course pages
- **Admin or developer:** home dashboard, user manager, access codes, simulation, and portfolio admin tools. The Firestore profile must have `admin` or `developer` set

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | Vue 3, Vue Router 4, Bootstrap 5, Font Awesome |
| Charts | Chart.js 4, vue-chartjs, chartjs-plugin-annotation |
| Data and accounts | Firebase Authentication, Cloud Firestore, Analytics |
| HTTP | Axios in the browser; optional Express server for Alpha Vantage |
| Market data | Finnhub, Alpha Vantage, freecurrencyapi |
| Spreadsheets | SheetJS (`xlsx`) and Papa Parse, plus an Excel control template under `src/frontend/assets/templates` |
| Tooling | Vue CLI 5, Babel, ESLint |

## Getting started

### Prerequisites

- Node.js 18 or newer
- A Firebase project with email/password Authentication and Firestore
- API keys you are willing to embed in a frontend build (see the warning below)

### Install

```bash
git clone https://github.com/Hum2a/market-simulation.git
cd market-simulation
npm install
cp .env.example .env
```

### Environment variables

Fill `.env` with your own values. Do not commit that file. The names match `.env.example`:

```
VUE_APP_FIREBASE_API_KEY=
VUE_APP_FIREBASE_AUTH_DOMAIN=
VUE_APP_FIREBASE_PROJECT_ID=
VUE_APP_FIREBASE_STORAGE_BUCKET=
VUE_APP_FIREBASE_MESSAGING_SENDER_ID=
VUE_APP_FIREBASE_APP_ID=
VUE_APP_FIREBASE_MEASUREMENT_ID=
VUE_APP_ALPHAVANTAGE_API_KEY=
VUE_APP_FINNHUB_API_KEY=
VUE_APP_CURRENCY_API_KEY=
```

`VUE_APP_*` values are compiled into the browser bundle. Restrict the keys in each provider's dashboard, and write Firestore security rules before you share a build. Never commit a Firebase Admin SDK JSON file.

To use the guarded pages, sign up in the app and set `admin: true` or `developer: true` on the `Users/{uid}` document in Firestore.

### Run

```bash
npm run serve
```

Open the URL Vue CLI prints (by default `http://localhost:8080`). The app starts at `/startpage`.

The optional quote cache is a separate process. It expects `firebase-admin` credentials outside the repo and the `node-fetch` package, which is not listed in `package.json`:

```bash
node src/server.js
```

That listens on port 5000 unless `PORT` is set. The dev server proxies `/api` to it (`vue.config.js`).

## Scripts

| Script | Purpose |
| --- | --- |
| `npm run serve` | Development server with hot reload |
| `npm run build` | Production build in `dist/` |
| `npm run lint` | ESLint (`vue3-essential` and `eslint:recommended`) |

## Project structure

```
public/                 index.html and favicon
src/main.js             Vue entry
src/App.vue             Root component and Alpha Vantage helper
src/server.js           Optional Express cache (not started by npm run serve)
src/.htaccess           Apache fallback to index.html for history mode
src/backend/
  api/                  Finnhub, currency rate, stockService client
  firebase/             Web SDK init and Admin init
  router/router.js      Routes and admin navigation guard
  utils/                Login, logout, and data helpers
src/frontend/
  pages/                Start, auth, portfolios, simulation, courses, admin
  components/           Charts and simulation awards
  assets/               Logos, course images, Excel template
  oldPages/             Earlier screens, not registered on the router
```

More detail: [architecture](docs/architecture.md), [development](docs/development.md), [deployment](docs/deployment.md).

## Deployment

Build with `npm run build` and host `dist/` as static files. History-mode routes need a rewrite to `index.html`; `src/.htaccess` is a starting point for Apache. Set `VUE_APP_*` before the build, not after. Full notes are in [docs/deployment.md](docs/deployment.md).

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md), not the public issue tracker. Questions about setup are covered in [SUPPORT.md](SUPPORT.md).

## Licence

Released under the [MIT Licence](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a) — [issues](https://github.com/Hum2a/market-simulation/issues)
