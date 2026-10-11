# CSV Column Generation Report

How xtb2sure turns an XTB export into Sure.am-compatible CSV files.

## Pipeline overview

`src/index.ts` -> `readCashOperationsSheet()` (`src/excel.ts`) reads the XTB `Cash Operations` sheet into typed rows -> `convertRows()` (`src/convert.ts`) classifies each row and builds record objects -> `transactionsToCsv()` / `investmentsToCsv()` (`src/output.ts`) serialize them via `csv-stringify`.

Source columns read from XTB (all strings/numbers, `src/excel.ts`): `Type`, `Instrument`, `Ticker`, `Time`, `Amount`, `ID`, `Comment`, `Product`, `Position ID`.

Two outputs, two different row types. Rows are routed by `classifyOperation(row.Type)` (`src/operations.ts`):

- **Transaction** types: `Deposit`, `Free funds interest`, `Free funds interest tax`, `IKE deposit`, `IKZE deposit`, `Withholding tax`
- **Investment** types: `Stock purchase`, `Stock sell`
- Everything else (including literal `Total` rows) is **ignored**.

## Transactions CSV — `date,amount,name,account,notes`

| Column | Source | How generated |
|---|---|---|
| `date` | `Time` | **Transformed.** Excel serial number -> `YYYY-MM-DD` via `excelSerialToYYYYMMDD` (`src/date.ts`, epoch `Date.UTC(1899,11,30)` + `serial * 86400000` ms, formatted with UTC getters). |
| `amount` | `Amount` | **Transformed.** `normalizeAmount` = `amount.toFixed(2)` (`src/convert.ts`). Always 2 decimals, sign preserved (e.g. `-0.01`). |
| `name` | `Type` | **Copied 1:1.** `name: row.Type` (`src/convert.ts`). |
| `account` | CLI `--account` | **Not from source.** Constant for every row (`options.account`). |
| `notes` | `ID` + `Comment` + `Product` | **Composed.** `buildTransactionNotes` (`src/operations.ts`): `XTB {ID}: {Comment}`; if `Product` is non-empty and not `IKE`/`IKZE`, appends ` [subaccount: {Product}]`. If `Comment` is empty, only `XTB {ID}`. |

## Investments CSV — `date,ticker,currency,qty,price,account,name`

| Column | Source | How generated |
|---|---|---|
| `date` | `Time` | **Transformed.** Same `excelSerialToYYYYMMDD` as above. |
| `ticker` | `Ticker` | **Copied 1:1, with optional override.** `options.tickerOverrides?.[row.Ticker] ?? row.Ticker` (`src/convert.ts`). Overrides come from config JSON (`src/config.ts`), keyed on the XTB ticker. |
| `currency` | CLI `--currency` | **Not from source.** Constant for every row (`options.currency`). |
| `qty` | `Comment` | **Extracted + transformed.** `parseTradeValues(row.Comment)` (`src/operations.ts`) regex-extracts the quantity before `@` (e.g. `BUY 7/7.7575 @ 42.75` -> `7`, the pre-split qty; `0.9179 @ 1233.0` -> `0.9179`). Then signed: `forceNegative` for `Stock sell`, else `forcePositive` (both `Math.abs`/`Number` round-trip, `src/convert.ts`). Finally `formatQtyOutput` (`src/operations.ts`): IKE -> integer dropped decimals (e.g. `24`); non-IKE with an `Instrument` and no explicit decimal -> `.0` suffix (e.g. `1.0`, `114.0`); explicit decimals preserved (`-0.1019`, `0.6747`). |
| `price` | `Amount` / `qty` | **Calculated.** `calculateUnitPriceFromAmount` (`src/convert.ts`) = `abs(Amount) / abs(qty)`, rounded to 8 decimals then `Number()` strips trailing zeros -> string. **Note:** the `@ price` parsed from `Comment` is discarded — output price is derived from `Amount`/`qty`, not the comment. |
| `account` | CLI `--account` | **Not from source.** Constant (`options.account`). |
| `name` | `Type` / `Instrument` / `ID` / `Product` | **Composed.** `buildInvestmentName` (`src/operations.ts`): if `Product === "IKE"` -> `XTB {ID}: {Type}`; else if `Instrument` non-empty -> `{Instrument} - {Type} (XTB {ID})`; else -> `XTB {ID}: {Type}`. |

## Additional behaviors worth noting

- **Sorting** (`src/convert.ts`): investments are sorted by `date` **only if** at least one row has a non-empty `Product` other than `IKE`; otherwise original sheet order is preserved.
- **Error handling**: rows failing qty/price parsing are skipped and recorded in `issues` (with `operationId` = `row.ID`, `rowIndex` = sheet row). In `--strict` mode, conversion stops at the first issue.
- **`Position ID`** is read but never used in any output column.
- **`normalizeNumberString`** (`src/operations.ts`) preserves a `.0` decimal on integer-valued numbers only in the comment-parsing step; this affects the `qtyHadExplicitDecimal` flag used by `formatQtyOutput`.

Key distinction for review: `date`, `amount`, `qty`, `price`, `notes`, and `name` are all **transformed/extracted**, while `name` (transactions) and `ticker` (investments, minus overrides) are the only near-verbatim **1:1 copies**; `account` and `currency` are injected constants, not from the source.
