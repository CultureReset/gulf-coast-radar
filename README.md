# gulf-coast-radar

**What it is:** the February–May 2026 working tree for Gulf Coast Radar (GCR), the local guide to businesses in Orange Beach, Gulf Shores and Perdido Key. One repo holding a static public site, the CyberCheck business/admin pages, a small SaaS API and dashboard, CSV import templates, data files and many one-off import and check scripts.
**What it does:** plain HTML + JavaScript pages (no build) show restaurants, happy hours, specials, events, coffee and sweets, things to do, shopping and business profiles, loading data from Supabase (with local-file and localStorage fallbacks). The admin pages manage businesses, menus, bookings and an app store. `saas-api/` is an Express API for SaaS users and installed apps.
**Status:** snapshot / superseded. Last code change 2026-05-13. The pieces were later split into `gcr-unified` (public app), `gcr-api-clean` (API) and `Admin-dashboard-main` (admin). Nothing runs from this repo.

## Where it fits

This is the ancestor of **Gulf Coast Radar** (public visitor guide) and the early **CyberCheck** business side of A NEXT GENT. The March 2026 commit "Connect GCR to Supabase — replaces Google Sheets/Express backend" marks the move from Google Sheets to Supabase that the later repos kept. The "unified bookings manager", "industry onboarding" and "App Store" pages (May 2026) are early versions of the CyberCheck dashboard and the VAPPS store idea.

## How it works

1. Each public page (`index.html`, `restaurants.html`, `happy-hours.html`, `specials.html`, `events.html`, `coffee-sweets.html`, `things-to-do.html`, `shopping.html`, `other.html`, `feed.html`, `search-results.html`, `profile.html`, `ar-hunt.html`) loads shared scripts from `js/` and styles from `css/`.
2. Data comes from Supabase through `js/gcr-supabase-loader.js` / `js/business-loader.js` (public anon key), with fallbacks in `js/data-loader.js`, `js/master-data-loader.js`, `js/fallback-data.js`, `data/*.js` and browser localStorage. Several HTML tools exist only to move data between these (`import-to-localstorage-now.html`, `sync-localstorage-to-supabase.html`, `upload-to-supabase.js`, `import-cobalt-*.{html,js}`).
3. Admin side: `admin-login.html`, `admin-dashboard.html`, `dashboard.html`, `setup-admin-password.html` with scripts such as `js/admin-*.js`, `js/menu-*.js`, `js/reservation-*.js`, `js/csv-import-*.js`, `js/sms-*.js`, `js/square-integration.js`, `js/pos-integrations.js`.
4. AI helpers in the browser: `js/ai-assistant.js`, `js/ai-backend.js`, `js/gemini-ai-backend.js`, `js/grok-search.js`, `js/smart-ai-search.js`, `js/business-concierge.js` (`js/ai-config.example.js` shows the config shape).
5. `saas-api/server.js` (and an identical `saas-server.js`): Express on `PORT` (default 3000) with `/api/saas/auth`, `/api/saas/apps`, `/api/saas/user`, JWT auth, Supabase tables `saas_users`, `saas_apps`, `saas_user_apps` (`saas-api/db/*.sql`). `saas-dashboard/` is its login/signup and dashboard UI with a menu app.

## What's inside

| Path | Contents |
| --- | --- |
| Root `*.html` (about 40) | Public pages, admin pages, and many test/diagnostic pages (`FULL-SYSTEM-TEST.html`, `TEST-*.html`, `VERIFY-API-WORKS.html`, `diagnostic.html`, `find-my-data.html`, `fix-all-data.html`, `check-all-data-sources.html`, `SHOW-LOCALSTORAGE-DATA.html`, `test-supabase-*.html`). |
| `js/` (145 files) | All page logic: listings, profiles, menus, bookings, reviews, loyalty, SMS automations, voice notes/calls, AR hunt, weather and beach-flag widgets, AI assistants, CSV import, Supabase loaders, plus vendored `tabler.min.js`. `js/shared/` has `api.js` and `auth.js`. |
| `css/` (70 files) | Page and component styles, plus vendored Tabler CSS. |
| `data/` | `data.js`, `services-and-attractions.js`, `social-feed-data.js` (static fallback data). |
| `gulf-coast-radar/happy-hours.html` | A second copy of the happy-hours page (the only file in that folder). |
| `CYBERCHECK-MODULAR-PLATFORM/` | `admin.html`, `api-routes/gcr.js`, `modules-dashboard/` (`app-store.html`, `bookings-unified.js`, `module-loader.js`): the May 2026 modular platform start. |
| `saas-api/` | Express API (`server.js`, `saas-server.js`), `routes/`, `middleware/`, `db/` schema and Supabase client, `.env.example` and `saas-env.example`. |
| `saas-dashboard/` | SaaS login, signup and dashboard pages; `apps/saas-menu.js` (+ a `.bak`). |
| `CSV-TEMPLATES/` | 32 CSV templates and guides: the numbered "main gcr csv" set (business profiles, hours, happy hours, specials, menu sections, food and drink items, option groups, options, events, policies) and per-category examples. |
| `cobalt_master_all_data_with_events.csv` | A data export (about 355 rows) for one venue group, used by the `import-cobalt-*` scripts. |
| Root `*.py`, `check-*.js`, `import-*.js`, `upload-to-supabase.js`, `test-csv-import.js` | One-off data check and import scripts. |
| Root `*.md` (16) | Status notes from Feb–May 2026: `SYSTEM-STATUS.md`, `ISSUES.md`, `MISSING-ITEMS.md`, `CLEANUP-CHECKLIST.md`, `API-KEYS-NEEDED.md`, `EMAIL-SETUP-GUIDE.md`, `CYBERCHECK-HTML-FLOW.md`, `SUPABASE_CONNECTION_COMPLETE.md`, `READY-FOR-GITHUB.md` and others. |
| `gcr-logo.png`, `gcr-header.html` | Logo and shared header fragment. |

## Run / deploy

No build and no deploy config. Serve the folder statically (`python3 -m http.server`) and open `index.html`.

SaaS API:

```bash
cd saas-api
npm install
npm start        # node server.js, PORT default 3000
```

Config (names only): `PORT`, `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_KEY`, `JWT_SECRET` (saas-api); scripts read `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, `GOOGLE_MAPS_API_KEY`.

## Last month

- 2026-11-11: README added.
- 2026-11-16: "Remove hardcoded secrets; read them from the environment" (touched `API-KEYS-NEEDED.md`). The commit message says service-role keys, database passwords and API keys had been committed and must be rotated.

Unmerged: `chore/redact-leaked-credentials` (2026-11-17, "Read Maps and related API keys from config or env": `js/api-manager.js`, `js/config.js`, `js/fallback-data.js`). Other branch: `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Keys still in the current files on `main`:** Google API keys in `js/api-manager.js` (`googleApiKey`) and in image URLs in `js/fallback-data.js`. The fix is on the unmerged `chore/redact-leaked-credentials` branch. Rotate/restrict those keys.
- **Supabase anon keys** are hard-coded in `js/business-loader.js` and `js/gcr-supabase-loader.js` (public by design, but they pin the old project).
- **Credentials in history:** per the 2026-11-16 commit, older commits contain service-role keys, database passwords and API keys. Rotate them.
- **Duplicated code:** `saas-api/server.js` and `saas-server.js` are identical; `gulf-coast-radar/happy-hours.html` duplicates the root page; several `.bak` files; multiple overlapping data loaders.
- **Superseded** by `gcr-unified`, `gcr-api-clean` and `Admin-dashboard-main`.
