# coromandal-
3 statement model 
# Coromandel International: three-statement model and forecast

A financial model of Coromandel International Ltd (NSE: COROMANDEL): historical statements for FY22 to FY26, and a forecast of the income statement, balance sheet and cash flow for FY27E to FY30E.

Built as a personal portfolio project. This is independent analysis, not investment advice, and it is not affiliated with the company.

## Data source

- Coromandel International Ltd, consolidated annual report FY2025-26 (consolidated balance sheet, profit and loss, cash flow, equity statement).
- Figures are in ₹ lakh (1 crore = 100 lakh).

## Workbook structure

| Sheet | Contents |
|---|---|
| `financials` | Historical statements FY22 to FY26, with balance and reconciliation checks |
| `forecast` | Drivers (blue inputs), forecast statements, revolver, ratios and scenario switches |
| `Notes` | Assumptions, sources and definitions |

## Key outputs (base case)

| Metric | FY26A | FY30E |
|---|---|---|
| Net debt (₹ lakh) | 3,62,683 | 5,63,737 |
| Net debt / EBITDA | 1.02x | 1.02x |
| Debt to equity | 0.45x | 0.29x |
| ROCE | 15.9% | 17.3% |
| Interest coverage | 8.8x | 13.6x (upper bound; see limitations) |

## Method

- **Revenue:** prior-year revenue grown at an assumed rate (12% in FY27E).
- **Costs:** driven as percentages of revenue; working capital in days.
- **Funding gap:** current investments are sold first. A revolver draws only if cash falls below the minimum balance of ₹42,253 lakh.
- **Interest:** existing interest is held flat. Revolver interest is charged on the opening balance to avoid circularity.
- **Dividends:** 27% payout.

## Scenarios

Switch `forecast!B97` (rate: 1 = 6.6% base, 2 = 9% stress) and `forecast!B105` (1 = sell investments, 0 = keep them and borrow).

## Checks

- Balance sheet check is zero for all historical and forecast years.
- Historical cash flow reconciles to the balance sheet.


## Limitations

- Growth of 12% is a judgement, not a company forecast. It may include acquired revenue (NACL Industries), which is not yet verified.
- The revolver rate (6.6%) is an estimate from the FY26 blended borrowing rate and needs checking against the finance cost note.
- Current investments are assumed to sell at book value, with no tax modelled.
- Depreciation may be understated relative to fixed asset growth.
- Exceptional items are not modelled as recurring.

## Sources

- Coromandel International Ltd, annual report FY2025-26.

