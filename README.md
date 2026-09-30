# Yelp

Blueprint plus a partly working prototype of a "Yelp for Business" owner dashboard (Next.js, Postgres).

## What it is

A standalone study project. A business owner signs up, claims an existing listing, and manages reviews, messages, photos, info edits and billing from a dashboard. The core rule: the business does not own its own page, so owner edits go through a moderation pipeline instead of writing straight to the public listing. It is not connected to Gulf Coast Radar or CyberCheck.

## How it works

- Specification: `docs/01-architecture.md` to `docs/10-roadmap.md` (architecture, identity and claiming, data model, dashboard sections, permissions, analytics, billing, integrations, moderation, roadmap).
- Stack (`package.json`, name `yelp-business`): Next.js 15, React 19, Drizzle ORM with Postgres, Argon2 password hashing, Vitest, Playwright.
- Database: `src/db/schema/{identity,listing,social,messaging,commerce}.ts` define 49 tables. Created with `db:push` (no migrations folder). `src/db/seed.ts` seeds a fake taqueria business with two demo accounts.
- Auth: `src/lib/auth/*` (sessions, rate limit, password, tokens). Claim flow in `src/app/claim` and `src/lib/claim`.
- Permissions: `src/lib/permissions/*`, 7 roles, with a unit test in `__tests__/matrix.test.ts`.
- Listing writes: `src/lib/listing/publish.ts` is the only writer to the published business row; `routing.ts` decides whether an edit goes live or waits for a moderator.
- Dashboard pages in `src/app/dashboard/`: reviews, business, inbox, photos, menu, programs, billing, settings, analytics, notifications. Per the previous README, Home, Reviews, Business info and auth are built; analytics is partly wired; inbox, photos, menu, programs, billing and settings are labeled scaffolds.
- PWA and Android wrapper: `public/sw.js`, `src/app/manifest.ts`, `android/`. Browser flows in `e2e/`.

## Run it

```bash
cp .env.local.example .env.local   # set DATABASE_URL
npm install
npm run db:push
npm run db:seed
npm run dev                        # http://localhost:3000
npm run typecheck && npm test      # checks
node e2e/flows.mjs                 # see e2e/README.md
```

Env var names: `DATABASE_URL`, `SESSION_COOKIE_NAME`, `APP_URL`. Needs any Postgres instance. Not run as part of this review.

## Status

Stalled: a thorough spec and a partial working slice from one August 2026 session (single commit), not continued and unrelated to the live GCR platform.

## Where it fits

```mermaid
flowchart LR
  owner[Business owner browser / PWA] --> app[Yelp Next.js app]
  app --> auth[src/lib/auth + permissions]
  app --> publish[listing/publish.ts moderation pipeline]
  app --> db[(Postgres, 49 tables via DATABASE_URL)]
```

It calls no other CultureReset service and nothing calls it.

## Related repos

None. Thematically similar to the owner dashboards (`Dashboards-users-`, `Admin-dashboard-main`) but shares no code or API with them.
