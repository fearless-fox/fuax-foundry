# FUAX Foundry — metal print shop

FUAX (pronounced "fox") Foundry. Metal prints, made to order by Bay Photo, sold via Stripe Payment Links.

Live shop URL: _Netlify URL goes here once deployed — see "Netlify" below._

## What's in here

- `index.html` — the whole shop. One static page, no build step, no cart. FUAX brand: Carbon #0C0C0E, Fox Red #852E0C, Bone #EDEDE6.
- `photos/` — drop your photos in here. See `photos/README.md`. 3 slots built in (`photo-01.jpg`, `photo-02.jpg`, `photo-03.jpg`); copy a card in `index.html` to add more.
- `netlify.toml` — publish directory is the repo root.

## Prices (verified Nov 28, 2026 — Bay Photo × 1.5)

| Size | Print only | Mid-Gloss | Standout | Slim Float | Wide Metal |
|---|---|---|---|---|---|
| 8×10 | $38.99 | $42.89 | $66.18 | $123.81 | $166.92 |
| 12×18 | $89.93 | $93.83 | $142.04 | $231.15 | $258.48 |
| 16×20 | $133.13 | $137.03 | $188.25 | $302.58 | $318.59 |
| 20×30 | $247.50 | $251.40 | $356.28 | $482.94 | $482.34 |

Surfaces: High Gloss, Mid-Gloss (+$3.90), Satin. Presentations: No Float Mount, Large Stainless Posts, Black 3/4" Standout. Frames: Slim Float Black / Dark Pewter, Wide Metal Black / Dark Pewter / Silver. Signed Edition: +$99, Black or Bronze ink only. Shipping: customer pays Bay Economy $7.99 / Standard $11.99 (peak until Jan 17, 2027, then $5.99 / $9.99). No sales tax (Oregon). US only.

Full price sheet: `workspace/goals/get-organized-in-the-business/files/fuax-foundry/metal-print-price-sheet.md` (in Muse, not in this repo).

## Stripe links — PLACEHOLDER, do not invent

**No metal-print Stripe Payment Links exist yet.** The Dashboard build is on hold at Remington's word. The buy buttons in `index.html` are disabled and marked "LINK COMING SOON" on purpose.

To wire them in (after the Dashboard build):
1. In `index.html`, search for `STRIPE_LINK_8X10`, `STRIPE_LINK_12X18`, `STRIPE_LINK_16X20`, `STRIPE_LINK_20X30`.
2. Replace each `"#"` in the `STRIPE_LINKS` script block with the real Payment Link URL for that size.
3. The script enables the button automatically once a real URL is there. Commit, push, Netlify redeploys.

## Netlify

Same workflow as Art Stager: GitHub repo → Netlify, new site from Git, publish directory `.`, no build command. The Netlify URL is the shop URL for now. Do NOT wire fuax-foundry.unstoppable to it — that UD route is parked.

## Repo setup (one-time, his step)

This repo (`fearless-fox/fuax-foundry`) did not exist when the shop was built — Muse's GitHub App returned 403 creating it, because the App isn't installed for the account yet. To finish:
1. Install the Muse GitHub App: https://github.com/apps/meta-muse-ai/installations/new — choose the `fearless-fox` account, allow the `fuax-foundry` repo (or all repos).
2. Create an empty Public repo named `fuax-foundry` (no README/gitignore/license), or tell Muse the App is installed and let Muse create it.
3. Push this folder's contents to it (Muse does this once the App can write to the repo).
4. Connect the repo to Netlify as above.
