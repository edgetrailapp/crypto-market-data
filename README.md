# Crypto market data by Edgetrail

Free, dated crypto market data that [Edgetrail](https://edgetrail.app) measures itself from the exchanges' public APIs, plus three plain trading templates. Everything here is free to reuse under **CC BY 4.0**: please credit "Edgetrail (edgetrail.app)".

Edgetrail is a web app for crypto traders: bar replay on nearly 5,000 crypto markets from Bybit, Binance, OKX and Coinbase, a trading journal exact to the cent and a daily routine. This repository holds only the open data and templates; the app itself is not open source.

Snapshot: **4 November 2026** (refreshed monthly on [edgetrail.app/data](https://edgetrail.app/data/)). The web pages explain each dataset in full, with the method and the known gaps.

## Datasets

| File | What it is | Rows | Page with method |
|---|---|---|---|
| `data/btc-previous-day-high-low.csv` (+ `.json`) | Every completed UTC day of BTCUSDT, ETHUSDT (from 18 Aug 2017) and SOLUSDT (from 12 Aug 2020) on Binance spot, compared with the previous day: did it take the previous high or low, close back inside (sweep) or close beyond. | 9,005 | [Previous day high and low](https://edgetrail.app/data/btc-previous-day-high-low/) |
| `data/crypto-candle-history.csv` (+ `.json`) | How far back 1-minute candles go: the first 1-minute candle of the top 50 coins in nine market types on Bybit, Binance, OKX and Coinbase. The JSON adds market counts and BTC/ETH detail. | 50 | [Crypto 1-minute candle history](https://edgetrail.app/data/crypto-candle-history/) |
| `data/crypto-futures-fees.csv` | Base-tier maker and taker fees for perpetuals and spot (fee pages checked 22 Oct 2026) and measured funding intervals per exchange, with the source URL of every fee. | 19 | [Crypto futures fees compared](https://edgetrail.app/data/crypto-futures-fees/) |

### Columns: `btc-previous-day-high-low.csv`

| Column | Meaning |
|---|---|
| `symbol` | BTCUSDT, ETHUSDT or SOLUSDT (Binance spot) |
| `date_utc` | The UTC day (00:00–24:00 UTC) |
| `open`, `high`, `low`, `close` | Daily candle of that day |
| `prev_high`, `prev_low` | High and low of the previous UTC day |
| `took_prev_high` / `took_prev_low` | 1 if the day traded strictly above the previous high / strictly below the previous low (a wick counts, equal does not) |
| `swept_prev_high` / `swept_prev_low` | 1 if the level was taken and the daily close is back inside the previous day's range |
| `close_above_prev_high` / `close_below_prev_low` | 1 if the daily close is beyond the previous high / low |

The current unfinished day is excluded; pairs with a missing calendar day are skipped. Source: Binance public market data (daily klines).

### Columns: `crypto-candle-history.csv`

`linear_`, `spot_` and `inverse_` = Bybit, `bn_` = Binance, `okx_` = OKX, `cb_` = Coinbase. Each `_symbol` column names the market, each `_first_1m_utc` column the first 1-minute candle found. An empty cell means there was no trading market or no candle. Times are UTC.

## Templates

Plain Markdown and CSV, usable in any notes app or spreadsheet:

- `templates/edgetrail-pre-trade-checklist` – questions to answer before a trade
- `templates/edgetrail-trading-plan-template` – a trading plan template
- `templates/edgetrail-weekly-review-template.md` – 12 questions for the weekly review

## How to cite

> Edgetrail, "Previous day high and low", measured 4 November 2026, https://edgetrail.app/data/btc-previous-day-high-low/ (CC BY 4.0)

Use the same pattern for the other datasets. A `CITATION.cff` is included.

## Licence and disclaimer

Data and templates: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit "Edgetrail (edgetrail.app)".

Market data comes from the exchanges' public APIs and can contain gaps or later corrections by the exchanges. Fees change; check the exchange's own fee page before you trade. This is data, not financial advice. Past market behaviour does not predict future results.

Questions or corrections: support@edgetrail.app
