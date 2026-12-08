# Security policy

## Supported versions

This repository is a classroom project. Security fixes are applied on `master`. There are no versioned releases yet.

| Version | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please do not open a public GitHub issue for a security problem, and do not include exploit details, live credentials, or service-account files in a pull request.

Report it privately to [Humza Butt](https://github.com/Hum2a) (GitHub: Hum2a). You can use [GitHub private vulnerability reporting](https://github.com/Hum2a/market-simulation/security) for this repository.

Include:

- A short description of the issue and the route or file involved
- Steps to reproduce, using a throwaway Firebase project if you can
- The impact you expect (account access, data exposure, and so on)

You should receive an acknowledgement within a few days. Please give the maintainer a reasonable window to fix the issue before discussing it publicly.

## Handling secrets

Firebase web config, Finnhub, Alpha Vantage, and currency API keys belong in `.env` (see `.env.example`). Service-account JSON for `firebase-admin` must stay outside the repository. If a key was committed in the past, rotate it in the provider console even after the file is removed from the tree.
