# Dividend Portfolio Lite (Free)

[![GitHub stars](https://img.shields.io/github/stars/k01800797-droid/dividend-portfolio-lite?style=social)](https://github.com/k01800797-droid/dividend-portfolio-lite)
[![Gumroad](https://img.shields.io/badge/Gumroad-Full%20Dividend%20Tracker-FF90E8?style=for-the-badge&logoColor=white)](https://1665693749993.gumroad.com/l/dividend-stock-tracker)

A **free, simple dividend & stock portfolio tracker** you can open in Excel or Google Sheets right now. Record your holdings and every dividend payment, and let formulas calculate market value, return, annual dividend income and yield for you.

This is the free **Lite** version of the **[Dividend & Stock Portfolio Tracker (Excel + Google Sheets)](https://1665693749993.gumroad.com/l/dividend-stock-tracker)** — a full tracker with a dashboard, live prices, DRIP projection, tax and rebalancing sheets (from **$15**).

---

## What's inside

| File | What it is |
|---|---|
| [`templates/Dividend_Portfolio_Lite.xlsx`](templates/Dividend_Portfolio_Lite.xlsx) | Ready-to-use 2-sheet workbook (Holdings + Dividend Log) with working formulas and sample data |
| [`templates/holdings.csv`](templates/holdings.csv) | Plain CSV holdings list — for Google Sheets or your own spreadsheet |
| [`templates/dividend_log.csv`](templates/dividend_log.csv) | Plain CSV dividend log — one row per payment |
| [`docs/google-sheets-quickstart.md`](docs/google-sheets-quickstart.md) | Step-by-step Google Sheets setup, live-price formulas and troubleshooting |

## What it calculates

**Holdings sheet** (up to 20 positions, single currency)

- Market Value = Shares × Current Price
- Cost Basis = Shares × Avg Cost
- Unrealized P/L and Return %
- Annual Income = Shares × Annual Dividend / Share
- Yield on Cost
- Portfolio Weight
- Portfolio summary: total cost, market value, unrealized P/L, return %, estimated annual dividends, portfolio yield, average monthly dividend

**Dividend Log sheet**

- Net Amount = Gross × (1 − Withholding %)
- Monthly gross and net totals (Jan–Dec) and a yearly total

## Quick start

### Excel

1. Open `templates/Dividend_Portfolio_Lite.xlsx`.
2. On **Holdings**, replace the sample rows — every **yellow cell** is an input.
3. On **Dividend Log**, add one row each time you receive a payment (Date, Ticker, Currency, Gross Amount, Withholding %, Notes).
4. That's it — the calculated columns and summaries update automatically.

### Google Sheets

1. Open Google Sheets → **File → Import → Upload** → choose `Dividend_Portfolio_Lite.xlsx` → **Replace spreadsheet** (or **Insert new sheet(s)**).
2. Formulas and colour coding carry over.
3. For live prices, use `GOOGLEFINANCE` — see [`docs/google-sheets-quickstart.md`](docs/google-sheets-quickstart.md).

> The free Lite sheet is single-currency (USD in the samples) and prices are entered by hand. The full tracker adds GOOGLEFINANCE live prices, FX conversion for US + Korean stocks, DRIP projection, tax and rebalancing.

## Lite vs. Full tracker

| | This repo (free) | [Full Dividend & Stock Portfolio Tracker](https://1665693749993.gumroad.com/l/dividend-stock-tracker) |
|---|---|---|
| Holdings ledger (20 positions) | ✅ | ✅ |
| Dividend log + monthly totals | ✅ | ✅ |
| Summary of value, return, annual income, yield | ✅ | ✅ |
| Dashboard with charts & goal progress | — | ✅ |
| Google Sheets live prices (GOOGLEFINANCE) | Formula snippet only | ✅ Included workbook |
| US + Korean stocks with FX conversion | — | ✅ |
| DRIP 20-year simulator | — | ✅ (Deluxe & Premium) |
| Tax & rebalancing sheet | — | ✅ (Premium) |
| Detailed PDF guide | — | ✅ (Premium) |
| Price | Free | $15 Standard / $25 Deluxe / $35 Premium |

### Inside the full tracker

- **Dashboard** — invested, market value, return, estimated annual dividends (gross and net), average monthly income, goal progress, monthly dividend chart
- **Holdings** — up to 20 positions with cost basis, market value, unrealized P/L, return, yield and portfolio weight
- **Dividend Log** — each payment with withholding tax, net income, monthly totals and per-holding totals
- **DRIP Simulator** — projects 20 years of reinvested dividends vs. taking cash
- **Tax & Rebalance** — threshold check, capital gains estimate and target-weight rebalancing
- **Settings** — exchange rate, tax rates, goals and lists in one place
- Works in **Excel and Google Sheets**; a **Google Sheets live-price version** is included in Deluxe and Premium

[![Get the full Dividend & Stock Portfolio Tracker on Gumroad](https://img.shields.io/badge/Gumroad-Get%20the%20Full%20Tracker%20%E2%86%92-FF90E8?style=for-the-badge&logoColor=black)](https://1665693749993.gumroad.com/l/dividend-stock-tracker)

> More practical templates: [Silsoo SheetLab on Gumroad](https://1665693749993.gumroad.com)

## Notes

- This is a tracking tool, **not investment or tax advice**. Tax rates in the samples are examples — adjust them for your country and year.
- All sample names, prices and amounts are fictional; replace them with your own.
- If something does not work or you spot a bug, open an issue in this repository.

## License

Free for personal and commercial use in your own projects or client work. Do not resell or redistribute these files as your own product (paid or free). See [LICENSE.md](LICENSE.md).

Made by **Silsoo SheetLab**.
