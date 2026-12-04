# Field Pack: fabao-static

The domain knowledge MasterMind loads for **fabao.hair**: a static bilingual catalog baked from
Supabase onto GitHub Pages, with a vanilla-JS storefront and staff admin.

## Scope

Vanilla ES modules, Node bake (`scripts/build.mjs` + `page.mjs` + Sharp), Supabase (Postgres/Auth/Storage/RLS),
GitHub Pages + Actions, RU/KY i18n, WhatsApp commerce. No React/Next unless the destination changes.

## Pack contents (load on demand)

| File | Load when |
| --- | --- |
| `stack-defaults.md` | Choosing patterns for bake, admin, catalog, SEO |
| `audit-rules.md` | Reviewing diffs for this stack's failure modes |
| `mentors.md` | Taste calls on static SEO / CMS architecture |
| `curriculum.md` | Deep dives / recommending sources |
| `learning-sources.md` | Unfamiliar topic in this stack |
| `lessons.md` | Always — durable project lessons and improvement directives |

## Where things are

- Public templates: `assets/js/render.js`, styles `assets/css/site.css`
- Bake: `scripts/build.mjs`, `scripts/page.mjs` — **do not hand-edit** generated `index.html`, `ky/`, `products/`, `brands/`, `catalog/`, `blog/`
- Admin: `admin/index.html`, `assets/js/admin.js`, `assets/css/admin.css`
- Config: `assets/js/config.js` (Supabase URL + anon key)
- Schema: `supabase/schema.sql` + `supabase/patches/*.sql` (patches are the real evolution)
- Fallback seed (stale): `data/content.json`
- Ops: `README.md`, `docs/SETUP.md`, `docs/STAFF_GUIDE.md`
- Improvement backlog for Claude: `.mastermind/MAP.md` + this pack's `lessons.md`
