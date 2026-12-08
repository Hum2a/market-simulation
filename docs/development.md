# Development

## Prerequisites

- Node.js 18 or newer, and npm
- A Firebase project with Authentication (email/password) and Cloud Firestore
- API keys for the providers you want to exercise (see below)

## Install

```bash
npm install
cp .env.example .env
```

Edit `.env`. Every value in the example file is a placeholder.

| Variable | Used by |
| --- | --- |
| `VUE_APP_FIREBASE_API_KEY` | Firebase web SDK |
| `VUE_APP_FIREBASE_AUTH_DOMAIN` | Firebase web SDK |
| `VUE_APP_FIREBASE_PROJECT_ID` | Firebase web SDK |
| `VUE_APP_FIREBASE_STORAGE_BUCKET` | Firebase web SDK |
| `VUE_APP_FIREBASE_MESSAGING_SENDER_ID` | Firebase web SDK |
| `VUE_APP_FIREBASE_APP_ID` | Firebase web SDK |
| `VUE_APP_FIREBASE_MEASUREMENT_ID` | Firebase Analytics |
| `VUE_APP_FINNHUB_API_KEY` | `src/backend/api/FinnHubAPI.js` |
| `VUE_APP_ALPHAVANTAGE_API_KEY` | `src/App.vue` and `src/server.js` |
| `VUE_APP_CURRENCY_API_KEY` | `src/backend/api/ConversionRateChecker.js` (freecurrencyapi.com) |

Vue CLI only exposes variables that start with `VUE_APP_` to the browser. Those keys are visible in the built client. Use provider restrictions (HTTP referrer, API quotas) and Firebase security rules. Do not put a Firebase Admin private key in a `VUE_APP_` variable.

`src/server.js` loads the Alpha Vantage key with `dotenv` and uses `firebase-admin` through `src/backend/firebase/initAdmin.js`. Point `GOOGLE_APPLICATION_CREDENTIALS` at a service-account JSON file that is **not** inside the repository, or initialise Admin another way your environment already supports. `node-fetch` is required by that file and is not declared in `package.json`; install it only if you run the optional server.

## Commands

| Command | What it does |
| --- | --- |
| `npm run serve` | Webpack dev server with hot reload. Proxies `/api` to `http://localhost:5000`. |
| `npm run build` | Production bundle in `dist/` (gitignored). |
| `npm run lint` | ESLint via Vue CLI. |
| `node src/server.js` | Optional Express cache for Alpha Vantage. Listens on `PORT` or 5000. |

There is no test script.

## Admin access

Create a user through `/create-account`, then in Firestore set `admin` or `developer` to `true` on `Users/{uid}`. Until you do that, `/homepage`, the simulation, and the other guarded routes refuse access.

## Mobile layouts

Portfolio creation, display, and append have separate components (`*Mobile.vue`) and routes ending in `-M`. Check both widths when you change those flows.

## Lint

The config lives in `package.json` under `eslintConfig`. Parser is `@babel/eslint-parser`. Rules extend `plugin:vue/vue3-essential` and `eslint:recommended`.
