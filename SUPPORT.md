# Support

LifeSmart is a personal and classroom project by [Humza Butt](https://github.com/Hum2a).

## Get help

- **Setup and how the app is put together:** [README](README.md), [development](docs/development.md), [architecture](docs/architecture.md), and [deployment](docs/deployment.md).
- **Bugs:** open a [bug report](https://github.com/Hum2a/market-simulation/issues/new?template=bug_report.yml).
- **Ideas:** open a [feature request](https://github.com/Hum2a/market-simulation/issues/new?template=feature_request.yml).
- **Security:** follow [SECURITY.md](SECURITY.md). Do not file a public issue.

## What you need locally

The UI will not sign anyone in until `.env` contains a real Firebase web config. Stock quotes also need a Finnhub key, and the optional Express cache in `src/server.js` needs an Alpha Vantage key. Placeholder values in `.env.example` are not valid credentials.

There is no hosted demo attached to this repository. Run it yourself with `npm run serve`.
