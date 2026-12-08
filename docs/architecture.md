# Architecture

LifeSmart is a single-page Vue 3 application. Firebase is the backend. A small Express process in `src/server.js` is optional and is not started by `npm run serve`.

## Runtime

`src/main.js` creates the Vue app, installs the router, and imports `src/backend/firebase/initFirebase.js` so the Firebase web SDK initialises before the first screen renders.

```
Browser
  └─ Vue 3 (src/frontend)
       ├─ vue-router (src/backend/router/router.js)
       ├─ Firebase Auth + Firestore + Analytics (initFirebase.js)
       ├─ Finnhub quotes (FinnHubAPI.js) — cached in Firestore
       └─ freecurrencyapi USD→GBP (ConversionRateChecker.js)
Optional: Express on port 5000 (src/server.js)
  └─ Alpha Vantage TIME_SERIES_DAILY, written with firebase-admin
```

`vue.config.js` proxies `/api` to `http://localhost:5000` during `npm run serve`. `src/backend/api/stockService.js` calls that proxy. The Vue app also calls Alpha Vantage directly from `src/App.vue` with `VUE_APP_ALPHAVANTAGE_API_KEY`.

## Routes

Public routes (no navigation guard): `/startpage`, `/login`, `/create-account`, portfolio create/display/append (desktop and `-M` mobile variants), `/stock-trading-select`, `/basics-of-financial-literacy`, and `/basics-of-investing`.

`meta.requiresAuth` routes check Firebase Auth and then the `Users/{uid}` document. The user must have `admin` or `developer` set to a truthy value. Otherwise the guard sends them to `/login` or `/stock-trading-select`. Those routes cover the home dashboard, user and code managers, the group simulation, admin portfolio tools, sticky notes, and `/stock-market-today`.

`/` redirects to `/startpage`.

## Data

Firestore collections used by the current code include:

| Collection | Role |
| --- | --- |
| `Users` | Profile, `admin` / `developer` flags, used by the navigation guard |
| `Stock Market Data` | Cached quotes and Alpha Vantage series, keyed by symbol |
| `Conversion Rates` | Document `USD-GBP` with the latest rate and `lastUpdated` |

Portfolio, group, course, and login-streak documents are written from the page components. Treat those pages as the source of field names if you are mapping the database.

## Market data

- **Finnhub** (`VUE_APP_FINNHUB_API_KEY`): quote endpoint for a fixed list of companies in `FinnHubAPI.js` (Amazon, Apple, Barclays, Boeing, Coca-Cola, Disney, IBM, Microsoft, Nike, NVIDIA, Pfizer, Roblox, Shell, Spotify, Tesla, Visa, Walmart). Results are stored on the symbol document.
- **Alpha Vantage** (`VUE_APP_ALPHAVANTAGE_API_KEY`): daily time series, from the Vue app and from `src/server.js`.
- **freecurrencyapi** (`VUE_APP_CURRENCY_API_KEY`): USD to GBP, refreshed at most once per calendar day.

Company logos under `src/frontend/assets/StocksLogos` are static images, not live brand fetches.

## Roles

- **Student:** register, sign in, build and view a portfolio, and open the literacy and investing course pages.
- **Admin or developer:** everything above, plus user management, access codes, group simulations, portfolio assignment and deletion, and the market-today view.

## What is unused

`src/frontend/oldPages` and several commented routes in the router (upload, omni view, admin portfolio display) are not part of the live navigation. `mongoose` is listed in `package.json` but the running app talks to Firestore. `bootstrap-vue` targets Vue 2; the UI is Vue 3 with Bootstrap 5 and Font Awesome from the CDN in `public/index.html`.
