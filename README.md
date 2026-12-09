# Silver & Gold Melt-Value Calculator

A single-page calculator for the metal value of a silver or gold coin or artifact. You enter the weight and the fineness stamped on the piece, and it shows what the metal content is worth at the current spot price, in **US dollars and Israeli shekels**.

The whole app is one file, `index.html`. It needs no build, no install and no server, and you can open it straight from disk.

**Use it online:** https://roikatz.github.io/melt-value-calculator/ (on a phone, add it to the home screen).

## Using it

1. Open `index.html` in a browser.
2. Choose **Silver** or **Gold**.
3. Enter the **weight** of one piece and pick the unit: grams, troy ounces or pennyweight (dwt).
4. If you have several identical pieces (say, 2 sovereigns), set **Quantity** with the − / + buttons. The totals cover all of them, and a "Per piece" row shows the value of one.
5. Enter the **purity** as millesimal fineness, such as `925` or `750`, or tap a value in the legend under the field.

The USD and ILS values update as you type. Underneath, the page shows the pure metal content in grams and troy ounces, the price per gram of pure metal, and the USD→ILS rate used together with when it was synced and where from (or "Typed by hand").

The button next to the title switches between **Auto** (follow the device's light/dark setting), **Light** and **Dark**. The choice is remembered in that browser.

### Market prices

The first time you open the page, it fetches live silver and gold spot prices and the USD→ILS rate. They're saved in your browser, and the page fetches again only when they're more than 12 hours old. You can also press **Fetch live prices** at any time.

Every price field stays editable, so you can type your own figures, for example a dealer's quote. If no price source can be reached, the page keeps your saved values and says so.

| Data | Source | Updates |
|---|---|---|
| Silver and gold spot (USD per troy oz) | [gold-api.com](https://gold-api.com) | Live |
| USD → ILS | [exchangerate-api.com](https://www.exchangerate-api.com) open endpoint | Daily |
| Fallback for all three | [fawazahmed0/currency-api](https://github.com/fawazahmed0/exchange-api) | Daily |

None of these sources needs an API key. Values outside a sensible range are thrown away instead of being used.

## Purity reference

Purity is entered as **parts per thousand**. Sterling silver is `925`, not `92.5` or `0.925`. The hint under the field shows how your number was read, for example `750‰ = 75% pure gold · 18K`, so a mistake shows up immediately.

**Gold:**

| Karat | 24K | 22K | Coin gold | 20K | 18K | 14K |
|---|---|---|---|---|---|---|
| Fineness | 999 | 916 | 900 | 833 | 750 | 585 |

Karat is worked out from the fineness, so values not in the table are named too: 583 reads as 14K, 417 as 10K and 375 as 9K. 900 falls between karats (21.6K); it's the "coin gold" standard of pre-1933 US gold and Latin Monetary Union coins.

**Silver:**

| Fineness | 999 | 958 | 935 | 925 | 900 | 835 | 800 | 500 | 400 |
|---|---|---|---|---|---|---|---|---|---|
| Common name | Fine | Britannia | — | Sterling | Coin silver | — | — | — | 40% (US silver clad) |

## Limitations

- **Melt value only.** It doesn't include dealer premiums, numismatic value or craftsmanship. Treat the result as a floor for negotiating, not a selling price.
- The exchange rate is a daily rate, not a live trading rate.
- Saved prices are kept per browser, so a phone and a computer each have their own.
- The free price sources have no uptime guarantee. If they all disappear, the calculator still works with prices entered by hand.

## Development

There are no dependencies and nothing to build. To serve the page locally:

```bash
python -m http.server 8765
```

Then open `http://localhost:8765/index.html`.

Architecture notes, invariants and test values are in [CLAUDE.md](CLAUDE.md).

## License

[MIT](LICENSE)
