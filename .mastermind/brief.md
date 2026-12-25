# Project brief

What this project actually is, so an agent stops making changes that are technically correct and
operationally wrong. Keep it under about 40 lines.

## What this is

Public bilingual (RU/KY) catalog site for **Fabao**, official distributor of ZhangGuang 101, Charismo (DekoHair line), and Follicell in Kyrgyzstan. Staff edit products/brands/texts/blog/promos in `/admin`; GitHub Actions bakes SEO HTML from Supabase every 15 minutes onto GitHub Pages (`www.fabao.hair`). Cart checks out via WhatsApp — no online payment.

## Words we use here

- **bake**: `npm run build` / `scripts/build.mjs` reads published Supabase content and writes static HTML + AVIF/WebP. Generated pages must not be hand-edited.
- **render.js**: single HTML template module shared by Node bake and browser `site.js`.
- **signature / live refresh**: `site.js` re-fetches content if the DB changed since the last bake.
- **ranks**: popularity order baked as ranks (not raw scores) so CI only commits when order changes.
- **staff**: invite-only emails in the `staff` table; roles owner / general_manager / sales_manager / agent.
- **Charismo vs DekoHair**: brand display name is Charismo; product/slug/logo may still say DekoHair — do not "fix" one without aligning the other.

## What breaks, and who feels it

- Empty or failed bake → Pages serves stale or broken catalog; shoppers and staff notice first.
- Supabase free-tier pause → admin dead, live refresh fails; bake falls back only if CI still has credentials.
- Wrong WhatsApp number / empty hours/address → lost consults and trust.

## Irreversible here

- Publishing prices/stock to the live site (bake + Pages): customer-facing.
- SQL patches applied in the Supabase SQL Editor: not auto-reverted.
- Staff invites and role changes: access control.
- Deleting products/images in Storage.

## How it ships

Push or wait for `.github/workflows/bake.yml` (cron every 15 min + push) → bake commits only real diffs → GitHub Pages rebuild. Preview locally: `npm run build && python3 -m http.server 8640`.
