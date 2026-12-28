---
field: fabao-static
route_when: [lesson, gotcha, pattern, review-finding, house-style, improve, backlog, claude]
---

# Lessons: fabao-static (leveling + Cursor improvement brief)

Durable rules for Claude Code / MasterMind on this repo. Ranked improvements from the 2026-12-03
Cursor architecture review are marked **IMPROVE**. Treat **IMPROVE** items as the preferred next
work unless Eldar reprioritizes in MAP.

## Architecture intent (do not fight)

- **Intent:** convert Bishkek hair-loss demand (Instagram `@fabao_kg`, WhatsApp) into trusted product
  choice and orders; staff operate the catalog without developers. [Distributor storefront, not a brochure.]
- **Keep the bake + shared `render.js` + live signature refresh.** [Template drift and SEO holes are
  the expensive failure modes this design already solved.]

## IMPROVE · P0 — trust & truthfulness (customer-facing)

- **IMPROVE: Align Charismo / DekoHair naming** across brand record, product title, slug, logo file,
  JSON-LD, and README — after resolving the MAP open question. [Split naming confuses SEO and staff.]
- **IMPROVE: Fill real address, hours, and maps link** in `site_settings` (and baked contacts). Empty
  hours and "Бишкек"-only address undercut the consult CTA. [Instagram/2GIS already have fuller data.]
- **IMPROVE: Featured + out-of-stock policy** — either restock/hide 101B from featured, or show a clear
  "ожидается" path to WhatsApp substitutes. [Featured OOS erodes trust.]
- **IMPROVE: Price coverage** — set KGS prices for hero SKUs; keep "по запросу" only where wholesale
  or consult is required. [Anonymous price shopping bounces to competitors.]

## IMPROVE · P1 — content & KY quality

- **IMPROVE: Native Kyrgyz review** of product/brand/blog KY fields; mark unfinished KY rather than
  silently falling back to RU on `/ky/`. [Mixed-language `/ky/` pages look unfinished.]
- **IMPROVE: Complete thin product copy** (e.g. DekoHair null descriptions) and usage steps that match
  Instagram education posts. [Catalog depth is the SEO moat.]
- **IMPROVE: Refresh `data/content.json` seed** to match live Charismo naming and current products, or
  document it as emergency-only and stop treating it as source of truth. [Stale fallback misleads local
  preview and new environments.]

## IMPROVE · P1 — docs & schema hygiene

- **IMPROVE: Reconcile patch headers** ("NOT RUN YET") with reality; add a short `supabase/README.md`
  listing apply order. [Onboarding risk if someone runs only `schema.sql`.]
- **IMPROVE: Fix README bake cadence** (says hourly; workflow is every 15 minutes). [Ops trust.]
- **IMPROVE: Single brand glossary** in STAFF_GUIDE (Charismo vs DekoHair, categories, featured rules).

## IMPROVE · P2 — product / UX

- **IMPROVE: Soft-save or warn on admin idle logout** (60 min) when forms are dirty. [Staff lose edits.]
- **IMPROVE: Admin preview** of a product/promo as it will appear on the storefront before publish.
- **IMPROVE: Reduce home payload** — trim `#bake-data` on pages that do not need the full catalog, or
  split signatures. [Home HTML is heavy for mobile.]
- **IMPROVE: Self-host or subset Google Fonts** (Cormorant + Manrope) for Kyrgyzstan latency/privacy.
- **IMPROVE: Meaningful `alt` on promotional slides** when the slide carries a product claim (decorative-only stays empty).

## IMPROVE · P3 — growth (only after P0–P1)

- **IMPROVE: Lightweight order mirror** (email/Telegram/admin event) when WhatsApp checkout fires, without
  building a full ERP. [Today orders vanish into chat history.]
- **IMPROVE: Blog ↔ product linking** so winter/tonic posts deep-link in-stock SKUs with WhatsApp CTAs.
- **Avoid** payment gateways, React rewrites, or multi-warehouse inventory until MAP destination changes.

## House rules while implementing

- Prefer admin/SQL + bake path over editing generated HTML.
- One coherent naming decision before mass renames.
- Update MAP "Decisions so far" when an IMPROVE item ships.
