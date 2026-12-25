# Fabao.hair · MasterMind MAP

## Destination

A trustworthy bilingual storefront that converts Instagram/WhatsApp demand into clear product
choice and orders, while staff keep catalog, promos, and blog fresh without touching code. Bake
stays the SEO source of truth; WhatsApp stays checkout.

## Decisions so far

2026-11-25 · Full rebuild: static bake from Supabase + staff admin + WhatsApp cart (no payment). → PR #2
2026-11 · RU default + KY mirror pages; content fields `*_ru`/`*_ky` with RU fallback. → `i18n.js` / `render.js`
2026-11 · Popularity via `site_events` + `catalog_popularity`; bake stores ranks, not scores. → analytics patches
2026-11 · Shared `render.js` for bake and browser to avoid template drift. → `assets/js/render.js`
2026-12-03 · MasterMind wired; Cursor analysis recorded improvement backlog for Claude Code. → this MAP + field pack

## Open questions

- Should Charismo replace DekoHair everywhere (slug, logo file, product name), or keep DekoHair as the product line name under brand Charismo?
- Which products must always show a KGS price vs "цена по запросу"?
- Is Абдрахманова 323 still the public address, and should hours be filled in `site_settings`?
- Who owns native Kyrgyz copy review before `/ky/` ships without RU bleed-through?

## Not yet specified

- Order logging beyond WhatsApp (CRM, spreadsheet, or admin inbox).
- Inventory sync with physical stock.
- Native app / payment gateway (explicitly out until asked).

## Out of scope

- Replacing WhatsApp checkout with a payment provider — revisit only with an explicit product decision and compliance plan.
- Rewriting the stack to Next/React — the bake + vanilla JS model is intentional; improve it in place unless destination changes.
