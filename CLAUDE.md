# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A melt-value calculator for silver and gold coins and artifacts. You enter weight, unit and fineness; it applies the spot price and the USD→ILS rate and shows the value in USD and ILS. The whole app is `index.html`: inline CSS, HTML and one IIFE `<script>`. There is no build step, no dependencies, no package manager, no linter and no test suite.

## Running and checking

- Open `index.html` directly (`start index.html`). It must keep working from `file://`, including live price fetching.
- Preview server: `.claude/launch.json` defines `static` (`python -m http.server 8765`). Open `http://localhost:8765/index.html`.
- There are no tests. To check the math, call the pure function the page exposes, in the browser console: `window.__melt.compute({weight, unit, purity, spot, fx, quantity})`.
- Regression values (silver, 100 g, 935‰, spot 31.50, rate 3.70): pure 93.5 g = 3.0061 ozt → **$94.69 / ₪350.36**. 1 ozt at 999‰ with the same spot → $31.47. This catches a doubled troy-ounce conversion.

## Domain rules the code depends on

- Spot prices are **USD per troy ounce** (31.1034768 g). Weight units are g, ozt and dwt (1.55517384 g).
- Purity is **millesimal fineness, 1–1000**. It is never a fraction or a percent: values outside that range are rejected, not reinterpreted.
- Melt value only. The app adds no numismatic or dealer premium.

## Script structure (`index.html`, sections marked `// ---- name ----`)

- **math**: `compute()` is pure, with no DOM and no storage. Any output whose inputs are missing or invalid comes back `null`, never `NaN`; `render()` shows `—` for `null`. Weight is for **one piece**; `quantity` (a whole number ≥ 1, defaulting to 1 when omitted) multiplies the content and value, and `usdEach`/`ilsEach` give one piece's value. An empty quantity field means 1; a fraction, 0 or a negative number is rejected with a warning, not rounded. Quantity is not saved.
- **storage**: one `localStorage` key, `silverGoldCalc.v1`. Every read and write is in `try/catch` so the page still works with storage blocked or corrupt JSON. `updatedAt` describes the prices only: `save(true)` is called for price edits and fetches, `save(false)` for metal or unit changes. Editing a price by hand clears `lastSource` so the status line never credits a feed for a typed value.
- **exchange-rate stamp**: the USD→ILS rate has its own `fxAt` / `fxFrom` (saved as `fxAt`, `fxFrom`), shown in the results as "USD → ILS rate used" and "Rate synced". Only a fetch that supplies the rate, or a hand edit of the rate field, changes them. `fxFrom` is `null` for a typed rate. Data saved before these fields existed falls back to the shared `updatedAt`/`source` in `load()`.
- **live prices**:
  - Primary sources: `api.gold-api.com/price/XAG` and `/XAU`, plus `open.er-api.com/v6/latest/USD` for ILS.
  - Fallback: the fawazahmed0 `currency-api` file, on jsdelivr first and then `latest.currency-api.pages.dev`. It returns `xau`/`xag` as units per USD, so they are inverted.
  - All of these sources need no key and send `Access-Control-Allow-Origin: *`, which is why fetching works from `file://`.
  - The `PLAUSIBLE` ranges discard bad feed values instead of writing them into fields.
  - The page fetches on load only when no prices are saved or they are more than 12 h old.
  - Fetching cannot work if the page is published as a claude.ai Artifact, because the Artifact CSP blocks all `fetch`.
- **render**: one `render()` recomputes everything on every input. It also switches the purity hint, which legend is visible, and which pill is highlighted.

## Purity legends

Gold uses `#karat-legend` and silver uses `#silver-legend`. Both use `.pill` buttons whose `data-f` holds the fineness; clicking one fills the purity field. In the hint:

- Gold karat labels are **derived** as `fineness × 24 / 1000`, rounded to the nearest karat within 0.15. That way 583 and 585 both read as 14K and 375 reads as 9K without a table entry. Standards that fall between karats come from `GOLD_NAMES` instead: 900 is "Coin gold (21.6K)".
- Silver names come only from `SILVER_NAMES`, and only finenesses with a real trade name get one: Fine, Britannia, Sterling, Coin silver (900), and Silver clad (US) for 400. Values like 935, 835, 800 and 500 stay unlabelled on purpose.

## Styling conventions

- Colours are tokens declared in three blocks: bare `:root` (light), `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and `:root[data-theme="dark"]`. A new token must be added to all three. Each block also sets `color-scheme` so native controls match.
- The header's theme button cycles Auto → Light → Dark by setting or removing `data-theme` on `<html>`, saved under its own key `silverGoldCalc.theme` (Auto removes it). A small script in `<head>` applies the saved choice before first paint; it repeats the key, so keep the two in step.
- Gold uses `--accent` / `--accent-bg`; silver uses `--silver` / `--silver-bg`. The metal toggle, the active spot-price label, each legend's pill text and the pressed-pill highlight all use that metal's colour.
- The coin icons on the metal toggle are inline SVG with fixed metal colours (they don't follow the theme tokens). Each has its own gradient id (`coin-silver`, `coin-gold`); ids must stay unique in the page.
- `.legend[hidden] { display: none; }` is required because `.legend` sets `display: flex`, which otherwise overrides the `hidden` attribute.
- The JavaScript is plain ES5-style (`var`, `function`). The only external requests are the price feeds.
