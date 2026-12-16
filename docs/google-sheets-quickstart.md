# Google Sheets quick start — Dividend Portfolio Lite

This guide turns the free **Dividend Portfolio Lite** CSVs (or the `.xlsx`) into a working Google Sheets tracker, with optional live prices.

## 1. Get the files into Google Sheets

**Option A — start from the CSV files (recommended for Google Sheets)**

1. Open <https://sheets.google.com> and create a blank spreadsheet. Name it `Dividend Portfolio`.
2. **File → Import → Upload** → choose `templates/holdings.csv` → Import location: **Insert new sheet(s)** → **Import data**.
3. Rename the new tab to `Holdings`.
4. Repeat **File → Import** with `templates/dividend_log.csv` → **Insert new sheet(s)** → rename the tab to `Dividend Log`.

**Option B — import the workbook**

1. **File → Import → Upload** → choose `templates/Dividend_Portfolio_Lite.xlsx` → **Replace spreadsheet**.
2. All formulas and sheets come over as they are.

## 2. Holdings sheet — what each column is

| Col | Header | Type |
|---|---|---|
| A | Ticker | input |
| B | Company | input |
| C | Market | input (`US`, `KR`) |
| D | Currency | input (`USD`, `KRW`) |
| E | Shares | input |
| F | Avg Cost | input (per share) |
| G | Current Price | input, or live via GOOGLEFINANCE |
| H | Annual Dividend / Share | input |
| I | Sector | input |
| J | Market Value | formula `=IF(E2="","",E2*G2)` |
| K | Cost Basis | formula `=IF(E2="","",E2*F2)` |
| L | Unrealized P/L | formula `=IF(E2="","",J2-K2)` |
| M | Return % | formula `=IF(K2=0,"",L2/K2)` |
| N | Annual Income | formula `=IF(E2="","",E2*H2)` |
| O | Yield on Cost | formula `=IF(F2=0,"",H2/F2)` |
| P | Weight | formula `=IF($J$21=0,"",J2/$J$21)` (change `$J$21` to the total cell) |

Row 1 is the header in the CSV import; in the Excel/Google Sheets version of the workbook the data starts at row 5. Adjust the cell addresses in the formulas if your rows start elsewhere.

## 3. Live prices with GOOGLEFINANCE (Google Sheets only)

Replace the manual `Current Price` value with a formula:

- **US stocks / ETFs:** `=IFERROR(GOOGLEFINANCE(A2,"price"),"")`
- **Korean stocks (KRX):** `=IFERROR(GOOGLEFINANCE("KRX:"&A2,"price"),"")`

Notes

- `GOOGLEFINANCE` does not exist in Excel — there you enter prices manually.
- Quotes can be delayed up to about 20 minutes. `IFERROR` keeps the cell blank when a ticker is not found.
- If your holdings mix USD and KRW, convert one side with an exchange rate (for example `=GOOGLEFINANCE("CURRENCY:USDKRW")`) before adding totals. The full tracker does this for you.

## 4. Dividend Log — net amount and monthly totals

**Net Amount** (column F): `=IF(D2="","",D2*(1-E2))`
Enter withholding as a decimal or a percent: `0.15` or `15%` both mean 15%.

**Monthly totals** — add a small summary table on the `Dividend Log` tab (or a new tab):

| Month | Gross | Net |
|---|---|---|
| `2026-01-01` | `=SUMIFS($D:$D,$A:$A,">="&DATE(2026,1,1),$A:$A,"<"&DATE(2026,2,1))` | `=SUMIFS($F:$F,$A:$A,">="&DATE(2026,1,1),$A:$A,"<"&DATE(2026,2,1))` |

Copy the formula down for the other months (change the `DATE()` month numbers). For December use `<"&DATE(2027,1,1)`.

**Yearly total:** `=SUM(F2:F200)` for net, `=SUM(D2:D200)` for gross.

**Chart:** select the Month / Net columns → **Insert → Chart** → choose a column or line chart.

## 5. Troubleshooting

- **Dates do not add up in SUMIFS** — the dates were imported as text. Select the Date column → **Format → Number → Date**, or use `=DATEVALUE(A2)` in a helper column.
- **Withholding % looks wrong** — the cell is probably text. Format it as a number or percent and type `0.15` / `15%`.
- **GOOGLEFINANCE returns `#N/A`** — check the ticker, and prefix Korean codes with `KRX:` as shown above.
- **Totals show mixed currencies** — totals in the Lite sheet assume one currency. Convert to a single currency or use the full tracker.

---

Full version: **Dividend & Stock Portfolio Tracker (Excel + Google Sheets)** — dashboard, live prices, US + KR stocks, DRIP simulator, tax & rebalancing.
<https://1665693749993.gumroad.com/l/dividend-stock-tracker>
