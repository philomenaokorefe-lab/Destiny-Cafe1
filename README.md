# Destiny Cafe — backend-enabled project

This project keeps the supplied Destiny Cafe HTML interface and its existing Adsterra snippet, and adds a Node.js/Express API with PostgreSQL-backed accounts and service requests.

## What's included
- Existing `index.html` copied into `public/` (including existing services and Adsterra script).
- Large animated capital G opening screen in the site's blue `#3B82F6`.
- Email-or-phone login and registration connected to the server.
- Passwords hashed with bcrypt; no plaintext passwords stored in the browser or database.
- Server-side sessions stored in PostgreSQL, HTTP-only cookies, login rate limiting, Helmet security headers.
- PostgreSQL tables for users and service requests; health endpoint at `/api/health`.
- Render Blueprint at `render.yaml` for a Node web service and PostgreSQL database.

## Deploy on Render
1. Put the contents of this folder in the root of a GitHub repository (the `package.json` and `server.js` must be at the repository root; do not upload only a ZIP file).
2. In Render, create a new Blueprint from that repository and review the service/database costs before applying it. `render.yaml` requests a paid web plan and a small paid PostgreSQL plan; change plans only after checking current Render availability/pricing.
3. Set `ADMIN_EMAIL` to the email address you intend to use for the owner account. Keep `SESSION_SECRET` private; Render generates it from the Blueprint.
4. Deploy and check `https://YOUR-SERVICE.onrender.com/api/health` for `{ "ok": true, ... }`.

## Local run
- Install Node.js 20+ and PostgreSQL.
- Copy `.env.example` to `.env`, set `DATABASE_URL`, and create a long random `SESSION_SECRET`.
- Run `npm install`, then `npm start`.
- Open `http://localhost:10000`.

## Important limitations to finish before public business use
- The existing admin UI still has its original browser-side password setup. Do not treat that as production-grade owner authentication. The API's protected admin endpoints require a signed-in user whose email matches `ADMIN_EMAIL`; the admin UI needs a follow-up integration with this server-side role check before it can be considered secure.
- Existing local-only history, local reply threads, and browser file-upload UI are not yet migrated to persistent database/object storage. The included API persists user accounts and new service-order records only.
- Email verification, password reset email delivery, payment processing, and real payment confirmation are not configured. Do not collect payment credentials or mark an order paid based on a browser message.
- Adsterra is preserved as supplied, but ad display and earnings depend on Adsterra approval, site verification, policy compliance, and their own reporting.
- Set up backups, monitoring, a privacy policy, terms, and a secure file-storage provider before collecting sensitive customer documents.
