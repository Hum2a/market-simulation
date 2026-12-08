# Deployment

The app is a static Vue build plus Firebase. Nothing in this repository describes a live public URL or a CI pipeline.

## Build

```bash
npm install
npm run build
```

`npm run build` writes `dist/`. Serve that directory as static files. `dist/` is gitignored. `dist.zip` in the repository root is a leftover archive and is not produced by the npm scripts.

## Client-side routes

The router uses HTML5 history (`createWebHistory`). A host that only serves real files will 404 on refresh of `/login` or `/portfolio-display`.

`src/.htaccess` is an Apache snippet that sends unknown paths to `index.html`:

```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

Copy those rules into the deploy root (or the equivalent for Nginx, Firebase Hosting, or Netlify). Vue CLI does not copy `src/.htaccess` into `dist/` on its own; place the rewrite config where your host reads it.

## Environment

Set the same `VUE_APP_*` variables at **build** time. Vue CLI inlines them into the JavaScript bundle. Changing them on the server after `npm run build` has no effect until you rebuild.

Configure Firestore security rules and Authentication in the Firebase console. This repository does not ship `firestore.rules` or `firebase.json`.

## Optional API process

`src/server.js` is a separate Node process. It is only required if you want the `/api/stocks/:symbol` cache. The dev server proxies `/api` to port 5000; a static host will not. If you deploy that process, give it `PORT`, `VUE_APP_ALPHAVANTAGE_API_KEY`, and Admin credentials, and do not expose the Admin key to the browser.

Bind any HTTP server you run yourself to `0.0.0.0` and the platform `PORT` when the host requires it. The checked-in server listens on `process.env.PORT || 5000` without setting the host, which is fine for local use.
