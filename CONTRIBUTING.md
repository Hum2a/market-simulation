# Contributing

Thanks for helping improve LifeSmart. The project is maintained by [Humza Butt](https://github.com/Hum2a).

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Search [open issues](https://github.com/Hum2a/market-simulation/issues) so you do not duplicate work.
- For security reports, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

## Local setup

See [Getting started](README.md#getting-started) and [docs/development.md](docs/development.md). You need Node.js 18 or newer, a Firebase project, and the API keys listed in `.env.example`. Copy that file to `.env` and fill in your own values. Never commit `.env` or a Firebase service-account JSON file.

## Making a change

1. Fork the repository and create a branch from `master`.
2. Keep the change focused. Documentation-only fixes are welcome.
3. Run `npm run lint` before you open a pull request. The app uses Vue CLI's ESLint setup (`plugin:vue/vue3-essential` and `eslint:recommended`).
4. If you add a `VUE_APP_` variable, document it in `.env.example` with a placeholder, not a real key.
5. Open a pull request against `master` and fill in the template.

## What to change

The Vue app lives under `src/frontend`. Routing, Firebase, and market-data helpers live under `src/backend`. `src/frontend/oldPages` is leftover UI that is not wired into the router; prefer the pages that are registered in `src/backend/router/router.js`.

Admin and simulation routes require a signed-in user whose Firestore `Users` document has `admin` or `developer` set. Standard students can use the public portfolio and course routes.

## Commit messages

Write the subject in the imperative ("Add password reset link"), and mention the screen or area when it is not obvious.
