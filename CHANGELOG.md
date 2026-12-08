# Changelog

All notable changes to LifeSmart are summarised here. The project does not use version tags yet; dates follow the commit history on `master`.

## Unreleased

- Repository documentation, MIT licence, and GitHub community files.

## 2025-03-21

- Firebase and third-party API keys are read from environment variables.
- A committed Firebase Admin service-account file was removed from the tree. Rotate that key if it was ever used.

## 2024-07

- Apache `.htaccess` rewrite so client-side routes resolve after a static deploy.
- Navigation guards: routes marked `requiresAuth` allow only signed-in users with `admin` or `developer` on their Firestore profile.
- Investing mini-course pages, exam questions, and a forgotten-password flow.
- Admin settings and visibility updates.

## 2024-06

- Initial LifeSmart market simulation: Vue 3 app, Firebase Authentication and Firestore, and Chart.js portfolio charts.
- Group simulation (creation, quarter controls, results, awards, and an investment calculator).
- Stock portfolios with desktop and mobile views, company logos, assignment and delete tools, login and logout tracking, and access codes.
- Finnhub quotes, Alpha Vantage daily series, and a USD–GBP conversion cache.
- Chart.js 4 and chart annotations.
