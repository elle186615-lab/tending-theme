# Tending Shopify Theme — Baseline

**Tag:** `formi-pdp-accepted-2026-12-03`
**Store:** y1y1yk-0e.myshopify.com (live at www.bytending.com)
**Snapshot date:** 2026-12-03
**Contents:** the complete published theme, byte-identical to the live theme
(`Tending — r140 custom formi merge`, theme id #169548873893) at the time of
this tag. 604 files.

This repo is a code baseline for handoff, not a development workspace.
Future rounds keep working from the local theme directory and publish through
the usual draft → preview → accept → publish flow.

---

## The three Formi PDP pages

| Page | URL | Template | Main section |
|---|---|---|---|
| Formi Zodiac Individual | `/pages/studio?view=formi-zodiac` | `templates/page.formi-zodiac.json` | `sections/tending-studio-series.liquid` |
| Formi Zodiac Set of 12 | `/pages/studio?view=formi-zodiac-set` | `templates/page.formi-zodiac-set.json` | `sections/tending-studio-series.liquid` |
| Custom Formi (Made for You) | `/products/custom-formi` | `templates/product.custom-formi.json` | `sections/made-for-you.liquid` + `sections/made-for-you-details.liquid` |

All three render inside the shared layout (`layout/theme.liquid` → header /
footer groups), so every page automatically carries the same site chrome
(`sections/tending-header.liquid`, `sections/tending-footer.liquid`).

---

## Individual page (Formi Zodiac)

- **Selection logic:** 12 zodiac products × 5 skin-tone variants each. The
  page is gated by `skin_tone_mode` (the series section renders the tone
  selector flow instead of the default format selector). The customer picks
  one zodiac character, then one of the five skin tones (Cream, Warm Beige,
  Honey, Caramel, Cocoa); the buy box variant id updates from the matched
  variant of the selected product.
- **Availability / lead time:** finished pieces are made to order —
  availability row shows `Ships in 2–3 weeks` (production lead time before
  dispatch), set explicitly in `templates/page.formi-zodiac.json`
  (`set_lead_time`). Non-zodiac series pages default to `In stock`.
- **Page modules (top → bottom):** hero + buy area (`#studio-purchase`),
  Project at a Glance (five tone cells: FORMAT / ZODIAC DESIGNS / SKIN TONES /
  PERSONALIZATION / FULFILLMENT), The Design Story / Project in Use duo,
  **Made by Hand** (three columns: HANDMADE VARIATION / QUALITY /
  MATERIALS & CARE), Meet the Patterns gallery, More from the Studio.
- **Key styles:** `.tsv2__glance` (dusty rose `var(--color-inner-dusty-rose)`
  = #c7a3a0), `.tsv2__editorial--tone` (18% title / 82% five-cell field,
  container gutters tightened to 36px so PERSONALIZATION never overflows its
  cell), `.tsv2__madebyhand` (30/40/30 columns), `.tsv2__gallery--after-mbh`
  (cream whitespace above Meet the Patterns).

## Set of 12 page (Formi Zodiac)

- **Selection logic:** gated by `zodiac_set_mode` (forces tone mode). ONE
  skin tone applies to all 12 characters; the set is a single product with
  5 tone variants. The same hidden variant input + tone button wiring as the
  individual page.
- **Availability:** `Ships in 2–3 weeks` (explicit `set_lead_time` in
  `templates/page.formi-zodiac-set.json`; availability row only fills in
  after a skin tone is selected — that empty state is by design).
- **Page modules:** hero + buy area, Project at a Glance (tone cells),
  Meet the Characters gallery (12-image wall, `tsv2__gallery--set`),
  the two-column details accordion (`tsv2__set-acc`):
  ABOUT YOUR SET (3 questions) + QUESTIONS TO HELP YOU CHOOSE
  (3 questions), then More from the Studio.
- The accordion uses native `<details>` (independent open), all answers stay
  in the DOM for search engines, and the "Individual Formis" link inside the
  right column reuses the `set_individual_url` setting
  (default `/pages/studio?view=formi-zodiac`).

## Custom Formi page (Made for You)

- **Customizer (`sections/made-for-you.liquid`):**
  - Four option groups rendered from static blocks in
    `templates/product.custom-formi.json`: `skin_tone` (5), `hair_color` (6),
    `eye_color` (5), `palette` (6), plus `character` (6 decorations + None).
  - The first option of each required group is pre-selected on entry, so the
    preview shows a complete Formi and Add to Bag is immediately enabled.
  - **Character/finishing detail:** max one selection or None. None costs
    nothing; the six decorations (Bow, Glasses, Bunny Ears, Little Horns,
    Floral Detail, Soft Hat) each add **$10**.
  - **Variant logic:** the product has two variants — Essential **$29**
    (None) and With Character **$39** (any decoration). The inline script
    matches variants by title (`essential_variant_title` /
    `character_variant_title` settings) and flips the hidden `input[name=id]`
    when the character choice changes. No visible variant selector.
  - **Cart / order writes:** `properties[Skin tone]`, `properties[Hair color]`,
    `properties[Eye color]`, `properties[Palette]`,
    `properties[Character]`, `properties[_Preview configuration key]` plus
    the variant id and quantity. Field names are part of the order data
    contract — do not rename them.
  - **Sticky preview:** the right column wraps the layered canvas in
    `.mfy-preview__sticky` (position: sticky on desktop). Layers are the
    `mfy-layer--*` images fed by each option's `asset`/`image` setting.
  - **Live summary:** combo line + chips under the preview update on every
    change (`data-mfy-combo`, `[data-chip]`). The buy block ("Your Order")
    keeps only Quantity, Total, the two note lines and the Add to Bag button.
- **Lower page (`sections/made-for-you-details.liquid`):**
  How It Comes Together (3-step dusty rose band) → **About Your Custom Formi
  + Questions to Help You Choose** (13-question two-column accordion,
  `.mfyd-cfaq`; native `<details>` sharing a `name` attribute so only one
  panel opens at a time; answers stay in the DOM) → The Story Behind Formi
  (dusty rose band, copy left / handmade image right, CTA to
  `/blogs/journal/tending-formi` via the `journal_article` setting).

## Shared pieces

- **Sections:** `tending-studio-series.liquid` (every series page —
  individual, set, and the crochet series pages), `tending-header.liquid`,
  `tending-footer.liquid`, `tending-product.liquid` (gift box PDP),
  `tending-contact.liquid`, `tending-shipping-returns.liquid`,
  `tending-faq.liquid`, `tending-page-router.liquid`.
- **Snippets:** `tending-social-links.liquid` (single sitewide social config
  read from the global "Social media" settings group; used by header, footer
  and Contact), `tending-faq-content.liquid`,
  `tending-shipping-returns-content.liquid`, `tending-contact-content.liquid`.
- **Config:** `config/settings_schema.json` (global settings incl. the
  "Social media" group), `config/settings_data.json` (current values,
  incl. the five social URLs).
- **JS:** the two Formi pages share the inline script inside
  `tending-studio-series.liquid` (design switching, tone selection,
  availability text, thumbnails); the customizer has its own inline script
  in `made-for-you.liquid` (option state, variant flip, layers, chips,
  quantity). There are no separate JS bundles for these flows.
- **CSS:** section styles are inlined per section (`{% stylesheet %}` /
  `<style>` blocks) and compiled into `compiled_assets/styles.css` at serve
  time; the customizer and details sections carry their own scoped styles.

## Mobile adaptation

- Series pages stack the hero, glance belt and columns below 820px; the
  tone glance becomes a single-column stack on mobile so long labels never
  overlap.
- The customizer grid collapses to a single column; the sticky preview
  becomes static and the fixed bottom purchase bar (`.mfy-mobile-bar`)
  mirrors the form with the same price/variant wiring.
- The two-column accordions (set page + custom page) stack to single columns
  with the vertical divider removed below 820px.
- All pages verified with no horizontal overflow at 390px.

## Known limitations (as accepted)

- The 13 Formi products are UNLISTED: they are data sources for the two
  aggregate pages and are reachable only via direct links (which the pages
  and cart use). They still appear in storefront search results — this was
  reviewed and accepted as-is.
- Custom Formi orders cannot be changed after production begins; the page
  states this explicitly ("Customized items cannot be cancelled.").
- The preview is a visual guide; handmade variation is expected (stated on
  the page).
- The set page's availability row stays empty until a skin tone is picked
  (tone gating, by design).
- Journal article copy (e.g. /blogs/journal/tending-formi) lives in Shopify
  admin data, not in this repo; the CLI has no article write access, so
  article edits are done in the admin.
- After publishing a theme, the storefront CDN can serve the previous
  theme's cached HTML/CSS for a couple of minutes before switching over.

## Secrets

This repository has been scanned and contains no API keys, tokens,
passwords, or private keys. The only "secret" string matches are product
handles (e.g. `scorpio-formi-the-secret-flame`). The storefront password is
stored in Shopify admin, never in the theme.
