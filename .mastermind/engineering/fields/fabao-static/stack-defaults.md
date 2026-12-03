---
field: fabao-static
route_when: [stack, tool, library, default, choose, framework, testing, tooling, bake, supabase, pages]
---

# Stack Defaults: fabao.hair

## Posture

Follow the existing architecture. Do not propose Next/React/Shopify unless the MAP destination changes.

## Content pipeline

- **Default:** edit via `/admin` or SQL patches → bake writes HTML; share markup only through `render.js`.
- **When to deviate:** one-off hotfix to a generated page is forbidden; change the generator or the DB.
- **Avoid:** duplicating HTML strings in `site.js` that already exist in `render.js`.

## Languages

- **Default:** every customer-facing string has RU + KY; empty KY falls back to RU via `loc()`.
- **When to deviate:** admin UI may stay RU-only until staff ask for KY admin.
- **Avoid:** shipping `/ky/` pages that are mostly Russian without marking copy as draft.

## Brand naming

- **Default:** public brand list is ZhangGuang 101, Charismo, Follicell.
- **When to deviate:** product title may say DekoHair if that is the SKU line — but slug, logo, schema, and README must stay consistent with one decided model (see MAP open question).
- **Avoid:** silent renames across half the surface.

## Commerce

- **Default:** WhatsApp for consult + cart checkout; price null → "цена по запросу".
- **When to deviate:** only with an explicit payment/CRM decision in MAP.
- **Avoid:** fake stock or featured out-of-stock heroes without a restock story.

## SEO / performance

- **Default:** bake complete HTML; AVIF/WebP in `assets/img/p/`; content-hash `?v=` on assets.
- **When to deviate:** client-only UI that cannot be known at bake time.
- **Avoid:** growing `#bake-data` without need; keep payload intentional.

## Docs honesty

- **Default:** when you add a patch or change bake cadence, update README + patch headers in the same change.
- **Avoid:** "NOT RUN YET" headers on patches that are already live.
