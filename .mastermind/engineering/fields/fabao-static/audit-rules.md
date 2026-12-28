---
field: fabao-static
route_when: [review, audit, code-review, defect, lint]
---

# Audit rules: fabao-static

## Bake / Pages

- **Hand-edited generated HTML under `index.html`, `ky/`, `products/`, `brands/`, `catalog/`, `blog/`**: *correctness.* Changes vanish on next bake or diverge from `render.js`. Fix the generator or DB instead.
- **HTML strings duplicated in `site.js` that already exist in `render.js`**: *correctness.* Template drift. Share via `render.js`.
- **Bake that can publish zero products/brands without refusing**: *correctness.* Empty catalog on Pages. Keep the empty-bake guard.

## Naming / i18n

- **Public brand list missing Charismo or still teaching DekoHair as the brand without glossary**: *convention.* Align with MAP open question; do not half-rename.
- **New customer-facing UI string without KY counterpart**: *convention.* Add both or document intentional RU-only.

## Commerce / trust

- **Featured product that is out of stock with no substitute CTA**: *correctness.* Trust failure on home/popular.
- **Hard-coded WhatsApp number outside settings/render helpers**: *correctness.* Number drift across CTAs.

## Supabase / security

- **New table without RLS + staff checks matching existing `can()` patterns**: *security.* Anon write/read holes.
- **Patch applied in production but header still says NOT RUN / missing from apply-order docs**: *convention.* Onboarding landmine.

## Docs

- **README cadence or brand list disagrees with workflow/code**: *convention.* Update docs in the same PR.
