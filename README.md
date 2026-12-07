# Yelp (Yelp for Business rebuild)

**What it is:** a rebuild of the business-owner side of a Yelp-class local-reviews platform, in two parts: a 10-document design blueprint (`docs/01` to `docs/10`, about 1,800 lines) and a working Next.js 15 app (`yelp-business`) that implements part of it. **What it does:** a business owner signs up, claims an existing listing by proving control of it, and then uses a dashboard with ten sections (Home, Inbox, Reviews, Photos, Business info, Menu and services, Programs, Analytics, Billing, Settings) under a role and permission layer. The app is also packaged as an Android Trusted Web Activity for Google Play. **Status:** partial. Home, Reviews, Business info, auth, claim and the permission layer are built; other sections are specified, routed and (per the old README) some are slot scaffolds. All 7 commits are from 2026-08-30. I ran the 10 unit tests (they pass); I did not run the database-backed app or the browser checks.

## Where it fits

Standalone. It is a separate commercial-style product exercise (the Yelp business dashboard), not part of the box. The `user-owned-environment-briefing` design lists "Yelp" as a destination adapter ("listing hours") that the box would write through an official endpoint, but nothing in this repo does that: there is no code that calls the real Yelp. It models a Yelp-like platform's own business side. Nothing here uses approvals, SMS, Paperclip or the phone.

## How it works

1. Auth (`src/lib/auth/`): signup, login, forgot-password (`src/app/(auth)/`), Argon2id password hashing (`password.ts`), opaque server-side sessions stored in the `sessions` table (`session.ts`, cookie name from `SESSION_COOKIE_NAME`), one-time tokens (`tokens.ts`), rate limiting with backoff (`rate-limit.ts`), and `guard.ts` (`requirePermission`) used by every dashboard page.
2. Claim flow (`src/app/claim/`, `src/lib/claim/`): `methods.ts` defines five verification methods (phone call, SMS, domain email, postcard, document upload), always targeting the contact detail already on the listing, with 5 code attempts, 3 sends per day and a 7-day TTL. `actions.ts` and `queries.ts` run the `claims` state machine; a completed claim creates a membership on the location.
3. Permissions (`src/lib/permissions/`): 27 permission strings and 7 roles (owner, admin, billing, location_manager, marketing, responder, analyst). Code checks `can(ctx, 'review.reply', businessId)`, never a role name. `src/lib/nav.ts` declares which permission each of the ten sections needs; a route without one fails closed, and a forbidden route renders `dashboard/no-access`.
4. Proposal and arbitration: `src/lib/listing/publish.ts` is the only writer of the published `businesses` row. Everything else submits a proposal to `business_edits`, and `src/lib/listing/routing.ts` decides whether it publishes at once (descriptive fields) or waits for a moderator (identity fields such as phone). `e2e/flows.mjs` asserts this.
5. Reviews (`src/lib/reviews/`, `src/app/dashboard/reviews/`): filters, rating distribution, reply coverage, publish or edit replies, draft autosave (`reply_drafts`), reporting. Inbox (`src/lib/inbox/`) lists conversations and response stats. Metrics (`src/lib/metrics/`) define rollups from `metrics_daily` and `events`.
6. Shell (`src/components/shell/`): sidebar, top bar with location switcher, bottom nav and "more" sheet for phones. `public/sw.js` and `src/app/offline/page.tsx` give offline handling; `src/app/manifest.ts` is the PWA manifest.
7. Android: a TWA (Bubblewrap) shell around the site; `android/README.md` explains Play Console steps, and `public/.well-known/assetlinks.json` holds placeholder fingerprints.

## What's inside

| Path | Contents |
|---|---|
| `docs/01` to `docs/10` | Blueprint: architecture, identity/auth/claiming, data model, dashboard sections, permissions, analytics, monetization/billing, API/integrations, trust/moderation, delivery roadmap |
| `src/app/` | Next.js App Router: `(auth)` login, signup, forgot-password; `claim`, `dashboard/*` (analytics, billing, business, inbox, menu, notifications, photos, programs, reviews, settings with locations, notifications, users; `switch/[id]`; `no-access`), `offline`, `privacy`, `terms`, `manifest.ts` |
| `src/lib/` | `auth`, `claim`, `inbox`, `listing`, `metrics`, `permissions` (with `__tests__/matrix.test.ts`), `reviews`, `business/context.ts`, `nav.ts` |
| `src/db/` | `client.ts` (postgres.js and drizzle), `schema/` with 49 tables in 5 files (identity: users, auth_credentials, sessions, organizations, memberships, invitations, audit_log and others; listing: businesses, business_edits, claims, hours, menu; social: reviews, replies, reports, media, questions, metrics_daily, events; messaging: conversations, messages, quote_requests, templates; commerce: programs, ad_campaigns, invoices, deals, payment_methods, api_keys), `seed.ts` (a sample taqueria business with two users) |
| `src/components/` | UI kit (`ui.tsx`), `metrics.tsx`, `section-scaffold.tsx` (slots with built/next/planned status), shell parts, service worker registration |
| `e2e/` | Playwright scripts: `flows.mjs` (reply persistence, edit routing), `permissions.mjs`, `claim.mjs`, `android.mjs`, `android-viewport.mjs`, `screenshots.mjs`, plus `run.sh` and `serve.sh` |
| `android/` | `README.md` (TWA to Play guide), `store-listing.md` (Play text). The `twa-manifest.json` that the guide mentions is not in the repo (it is git-ignored) |
| `tools/build-map.mjs` | Generator for an HTML "UX map" of roles and screens; its default output path is a scratch path in a Claude sandbox |
| `public/` | `sw.js`, `icon.svg`, `.well-known/assetlinks.json` (placeholders) |
| `drizzle.config.ts`, `next.config.ts` (security headers), `postcss.config.mjs`, `tsconfig.json`, `package.json`, `.env.local.example` | Config |

## Run / deploy

```
cp .env.local.example .env.local   # set DATABASE_URL to a Postgres database
npm install
npm run db:push                    # create the tables (drizzle-kit)
npm run db:seed                    # sample business and users
npm run dev                        # http://localhost:3000
npm run typecheck
npm test                           # vitest: 10 permission-matrix tests (passed here)
./e2e/run.sh                       # reseed, build, serve on :3100, run unit and browser checks
```

Env var names: `DATABASE_URL`, `SESSION_COOKIE_NAME`, `APP_URL` (see `.env.local.example`). The seed creates two sample sign-ins (an owner and a responder at a sample taqueria); their shared password is printed in the old README and hard-coded in `src/db/seed.ts` (not repeated here). Android release steps are in `android/README.md` (Bubblewrap, signing key, Play Console). No Dockerfile, CI or hosting config.

## Last month

No commits since 2026-11-07. The history is 7 commits by Claude on 2026-08-30 (default branch `claude/yelp-business-dashboard-rebuild-cmah8e`): the blueprint; dashboard foundation and first sections; real UI for the remaining seven sections; reworking the phone experience around Android conventions; the claim and verification flow; Trusted Web Activity packaging for Google Play; and the map generator with roles and the Play route. Other remote branches: `claude/repo-code-analysis-y4n1k7`, `docs/product-readme` (not inspected).

## Gaps and risks

- Several sections are specified but not fully built (Analytics panels partly wired; the old README says Photos, Menu, Programs, Billing and Settings were scaffolds, though later commits added UI for them; I did not verify each).
- Claim verification by phone call, SMS, postcard and document needs outside providers (telephony, mail); I saw no provider integration, so these are presumably stubs. Not verified end to end.
- The README and `src/db/seed.ts` contain a sample account password in clear text (seed credentials, not a production secret, but it should not be reused). `android/` placeholders in `assetlinks.json` and the `com.yourcompany.business` package id must be replaced before any Play release.
- `tools/build-map.mjs` has a sandbox-specific default output path.
- Default branch is a `claude/...` branch, not `main`.
- No other committed secrets seen (`.env.local` is ignored; only `.env.local.example`).
