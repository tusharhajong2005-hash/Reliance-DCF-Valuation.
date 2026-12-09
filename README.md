# Reliance Industries DCF Valuation

Excel-based discounted cash flow (DCF) valuation of Reliance Industries, with scenario and sensitivity analysis. Educational project, not investment advice.

## Result

| Scenario | Value per share (Rs) | vs market price (Rs 1,332.7) |
|---|---|---|
| Bear | 536.14 | -59.8% |
| Base | 690.58 | -48.2% |
| Bull | 1,055.53 | -20.8% |

## Method

- 10 years of consolidated financials (FY17 to FY26) from Screener.in
- Free cash flow forecast for FY27 to FY31, terminal growth 4%
- WACC 11.8% (cost of equity 13.3%, after-tax cost of debt 5.2%)
- Equity value = enterprise value - net debt + investments
- Sensitivity table: WACC vs terminal growth (Rs 538 to Rs 950 per share)

## Key findings

- Sales grew about 14.8% a year (Rs 3.04 lakh crore to Rs 10.56 lakh crore) but swing with oil prices
- EBITDA margin stayed between 14.8% and 18.1%
- Net debt is 1.4x EBITDA
- Even the bull case is 21% below the market price, so the market is pricing in growth from Jio, retail and new energy beyond one blended forecast

## Files

- `Reliance DCF Final.xlsx`: the model (sheets: Data Sheet, HISTORICAL, ASSUMPTION, FORECAST, WACC, VALUATION, SCENARIOS)
- `Reliance DCF Report.pdf`: 2-page report

## Limitations

Terminal value is 92% of enterprise value. One consolidated forecast, no sum-of-the-parts. Minority interests not deducted. Beta and equity risk premium are judgement calls.

Tools: Microsoft Excel, Microsoft Word
