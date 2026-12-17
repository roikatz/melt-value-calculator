# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A melt-value calculator for silver and gold coins and artifacts. You enter weight, unit and fineness; it applies the spot price and the USD→ILS rate and shows the value in USD and ILS. A second tab, **Lot**, collects several pieces (mixed silver and gold) and totals them. The whole app is `index.html`: inline CSS, HTML and one IIFE `<script>`. There is no build step, no dependencies, no package manager, no linter and no test suite.

## Running and checking

- Open `index.html` directly (`start index.html`). It must keep working from `file://`, including live price fetching.
- Preview server: `.claude/launch.json` defines `static` (`python -m http.server 8765`). Open `http://localhost:8765/index.html`.
- There are no tests. To check the math, call the pure function the page exposes, in the browser console: `window.__melt.compute({weight, unit, purity, spot, fx, quantity})`, and for a lot `window.__melt.lotTotals(items, {silver, gold, fx})`.
- Regression values (silver, 100 g, 935‰, spot 31.50, rate 3.70): pure 93.5 g = 3.0061 ozt → **$94.69 / ₪350.36**. 1 ozt at 999‰ with the same spot → $31.47. This catches a doubled troy-ounce conversion.

## Domain rules the code depends on

- Spot prices are **USD per troy ounce** (31.1034768 g). Weight units are g, ozt and dwt (1.55517384 g).
- Purity is **millesimal fineness, 1–1000**. It is never a fraction or a percent: values outside that range are rejected, not reinterpreted.
- Melt value only. The app adds no numismatic or dealer premium. The one exception is the lot's "Offer at" line: a plain percentage (50–150 %, default 100) of the melt total, always shown as its own labelled line and never folded into the melt figures.

## Script structure (`index.html`, sections marked `// ---- name ----`)

- **math**: `compute()` is pure, with no DOM and no storage. Any output whose inputs are missing or invalid comes back `null`, never `NaN`; `render()` shows `—` for `null`. Weight is for **one piece**; `quantity` (a whole number ≥ 1, defaulting to 1 when omitted) multiplies the content and value, and `usdEach`/`ilsEach` give one piece's value. An empty quantity field means 1; a fraction, 0 or a negative number is rejected with a warning, not rounded. Quantity is not saved.
- **math, lot**: `lotTotals()` is pure too and prices each line through `compute()`. A money total is `null` as soon as any line can't be priced (its metal's spot or the rate is missing), so a partial sum never passes for the whole lot; `unpriced` lists the metals that blocked it.
- **storage**: one `localStorage` key, `silverGoldCalc.v1`. Every read and write is in `try/catch` so the page still works with storage blocked or corrupt JSON. `updatedAt` describes the prices only: `save(true)` is called for price edits and fetches, `save(false)` for metal or unit changes. Editing a price by hand clears `lastSource` so the status line never credits a feed for a typed value.
- **exchange-rate stamp**: the USD→ILS rate has its own `fxAt` / `fxFrom` (saved as `fxAt`, `fxFrom`), shown in the results as "USD → ILS rate used" and "Rate synced". Only a fetch that supplies the rate, or a hand edit of the rate field, changes them. `fxFrom` is `null` for a typed rate. Data saved before these fields existed falls back to the shared `updatedAt`/`source` in `load()`.
- **live prices**:
  - Primary sources: `api.gold-api.com/price/XAG` and `/XAU`, plus `open.er-api.com/v6/latest/USD` for ILS.
  - Fallback: the fawazahmed0 `currency-api` file, on jsdelivr first and then `latest.currency-api.pages.dev`. It returns `xau`/`xag` as units per USD, so they are inverted.
  - All of these sources need no key and send `Access-Control-Allow-Origin: *`, which is why fetching works from `file://`.
  - The `PLAUSIBLE` ranges discard bad feed values instead of writing them into fields.
  - The page fetches on load only when no prices are saved or they are more than 12 h old.
  - Fetching cannot work if the page is published as a claude.ai Artifact, because the Artifact CSP blocks all `fetch`.
- **lot**: saved under its own key, `silverGoldCalc.lot.v1` (`{items, offerPct}`), so a corrupt lot can't cost the saved prices. Items store what was entered (`metal, weight, unit, purity, qty, name, id`), never a value: every render re-prices them. `loadLot()` drops any item that fails `validItem()`. An unnamed item is named from its metal and fineness by `itemName()`. Tapping a line loads it into the calculator and sets `editingId`, which turns "Add to lot" into "Update in lot". Removing a line offers one-step Undo; Clear lot asks `confirm()` first. Copy summary writes plain text (lines, totals, offer, prices used) with `navigator.clipboard`, falling back to `execCommand("copy")`. Names are user text, so lot rows are built with `textContent`, never `innerHTML`.
- **share**: Share and Save image exist on both tabs. `calcSpec()` / `lotSpec()` describe a card (coins, title, lines, totals, rows, footer) and `drawSpec()` paints it on a `<canvas>` at 540 px × 2 in the current theme's colours, read from the CSS variables. It runs twice, a measuring pass then a painting pass, so the canvas fits its content. No library is used, so the price feeds stay the only network requests. `shareResult()` builds the PNG synchronously (`toDataURL` → `Blob`) so `navigator.share()` still runs inside the tap. It shares file + text when `canShare({files})` allows, text only when just `share` exists, and otherwise copies the text with `copyText()`. An `AbortError` (share sheet closed) is not an error. `saveResultImage()` downloads `melt-value-YYYY-MM-DD.png` / `lot-YYYY-MM-DD.png`. Calculator share messages use `#add-hint`, lot ones `#lot-status`; both go through `say()`. The calculator's buttons are disabled until the result is priced.
- **tabs**: `showTab()` toggles `#panel-calc` / `#panel-lot` with `hidden`. The Market prices panel sits below both panels because both depend on it. The active tab isn't saved.
- **render**: one `render()` recomputes everything on every input and finishes with `renderLot()`, so a price fetch or edit re-prices the lot too. It also switches the purity hint, which legend is visible, and which pill is highlighted.

## Purity legends

Gold uses `#karat-legend` and silver uses `#silver-legend`. Both use `.pill` buttons whose `data-f` holds the fineness; clicking one fills the purity field. In the hint:

- Gold karat labels are **derived** as `fineness × 24 / 1000`, rounded to the nearest karat within 0.15. That way 583 and 585 both read as 14K and 375 reads as 9K without a table entry. Standards that fall between karats come from `GOLD_NAMES` instead: 900 is "Coin gold (21.6K)".
- Silver names come only from `SILVER_NAMES`, and only finenesses with a real trade name get one: Fine, Britannia, Sterling, Coin silver (900), and Silver clad (US) for 400. Values like 935, 835, 800 and 500 stay unlabelled on purpose.

## Styling conventions

- Colours are tokens declared in three blocks: bare `:root` (light), `@media (prefers-color-scheme: dark)` guarded by `:root:not([data-theme="light"])`, and `:root[data-theme="dark"]`. A new token must be added to all three. Each block also sets `color-scheme` so native controls match.
- The header's theme button cycles Auto → Light → Dark by setting or removing `data-theme` on `<html>`, saved under its own key `silverGoldCalc.theme` (Auto removes it). A small script in `<head>` applies the saved choice before first paint; it repeats the key, so keep the two in step.
- Gold uses `--accent` / `--accent-bg`; silver uses `--silver` / `--silver-bg`. The metal toggle, the active spot-price label, each legend's pill text and the pressed-pill highlight all use that metal's colour.
- `--metal` / `--metal-bg` are the selected metal's colour: `render()` sets `data-metal` on `<html>` (the `<head>` script sets it from the saved metal before first paint). Every plain button, link, focus ring and the offer slider use `--metal`, so the page is gold only while Gold is selected and silver only while Silver is. The Au/Ag tags in the lot always show their own metal.
- Scale: text 12 / 13 / 14 / 16 / 20 / 32 px, weights 400 / 500 / 600, spacing on a 4 px grid, radii 4 (tags) / 8 (controls) / 12 (cards) / full (chips). Labels are sentence case with no letter spacing. Controls are 44 px tall. Dates go through `whenFmt()`, and money pairs are written `$x / ₪y`. Short hints and status lines end without a full stop.
- The coin icons on the metal toggle are inline SVG with fixed metal colours (they don't follow the theme tokens). Each has its own gradient id (`coin-silver`, `coin-gold`); ids must stay unique in the page.
- `.legend[hidden] { display: none; }` is required because `.legend` sets `display: flex`, which otherwise overrides the `hidden` attribute.
- The JavaScript is plain ES5-style (`var`, `function`). The only external requests are the price feeds.
