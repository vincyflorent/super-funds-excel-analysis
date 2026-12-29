# Australian super funds, 2025-26: size, returns and costs

An Excel analysis of Australian superannuation funds using APRA's annual fund-level statistics for the year to 30 June 2026. It compares Industry, Public Sector and Retail funds on size, returns and reported costs.

![Dashboard](dashboard.png)

## Questions

1. How many funds, how much money and how many member accounts sit in each fund type?
2. How do median 1-, 5- and 10-year returns compare across fund types?
3. How do reported costs compare across fund types, and does fund size relate to cost?
4. How do the ten largest funds compare with the median fund?

## Key findings

- Industry funds hold 52.4% of assets across 18 funds. Retail has the most funds (38) but holds 27.8%, and Public Sector holds 19.9% (10 funds). Total assets are about $3.36 trillion across 66 funds.
- Industry funds had the highest median returns over 1, 5 and 10 years (8.9%, 6.5% and 7.4%). Retail funds had the lowest (7.4%, 5.5% and 6.3%).
- Median reported cost ratios were 0.62% for Industry funds, 0.51% for Public Sector (4 funds only) and 0.49% for Retail.
- There is a weak tendency for larger funds to report lower cost ratios, but funds of similar size vary widely.
- The ten largest funds hold 61.6% of the assets in the dataset. The median fund holds about $10bn.

These are descriptions of the data, not rankings of funds and not financial advice.

## What is in this repository

| File | Contents |
|---|---|
| `super_analysis.xlsx` | The workbook. Sheets: `Dashboard`, `Funds` (cleaned data table), `Returns` (median returns and costs by fund type), `Top10` (ten largest funds vs the median fund), `Pivot_Type` (PivotTable), then APRA's original sheets |
| `dashboard.png` | Screenshot of the Dashboard sheet |
| `README.md` | This file |

## Method

1. **Data.** APRA's annual fund-level superannuation statistics, June 2026 (Tables 2a and 3a). Table 2a covers funds with a 30 June balance date (66 funds: 38 Retail, 18 Industry, 10 Public Sector). Table 3a holds the dollar figures for the same funds.
2. **Cleaning.** Copied Table 2a into an Excel Table (`FundsTbl`), removed three columns that were empty this year, removed the `*` marks APRA uses to mask values, renamed the return columns, and converted assets from $'000 to $bn with a formula that leaves masked values blank.
3. **Fund-type summary.** PivotTable of fund count, total assets and member accounts by fund type, with each type's share of assets.
4. **Median returns.** Medians rather than averages, because a few very small funds have extreme returns. Medians use only funds with a published figure (for example, 30 of 38 Retail funds for the 10-year column).
5. **Cost ratio.** APRA's published expense ratios are rounded to 0.1%, so I recalculated them with XLOOKUP from Table 3a: (investment expenses + administration and operating expenses) ÷ cash flow adjusted net assets.
6. **Cost-analysis exclusions.** 16 funds are excluded from the cost analysis, with the reason recorded next to each fund in the `Funds` sheet: net assets under $500m, negative net assets, or zero reported investment or administration expenses. The $500m cut-off was chosen after looking at the data (the five smallest funds all had zero or extreme costs). I first used a size-only rule, then revised it after finding larger funds that report zero expenses; those would have understated costs.
7. **Top 10 vs median.** LARGE and XLOOKUP pull the ten largest funds, with conditional formatting showing whether each figure is above (blue) or at or below (grey) the median of all funds.
8. **Dashboard.** Headline figures, three charts (share of assets, median returns, size vs cost on a log scale) and written findings and limitations.

Excel features used: Tables and structured references, PivotTables, XLOOKUP, FILTER, MEDIAN, SUMIFS, COUNTIFS, LARGE, IF/AND/ISNUMBER, conditional formatting, charts.

## Limitations

- Only funds with a 30 June balance date are included. Funds with other balance dates (APRA Table 2b) are not.
- Medians are across funds and are not weighted by size, so they do not show what the average member earned.
- APRA masked some values. One fund has no asset figure, and some returns and member counts are missing, so totals for assets and member accounts are slightly understated.
- Reported cost ratios depend on what each fund reports and may not be comparable across fund types. The Public Sector cost median rests on only 4 funds.
- Funds hold different mixes of investment options, so differences in median return do not show that one fund type is better.
- Past returns do not predict future returns. This project is descriptive only and is not financial advice.

## Data source and licence

Source: Australian Prudential Regulation Authority (APRA), *Annual fund-level superannuation statistics, June 2026*, released 16 December 2026, from apra.gov.au. Licensed under Creative Commons Attribution 3.0 Australia (CC BY 3.0 AU). The data in this workbook has been cleaned, recalculated and summarised by me. APRA does not endorse this analysis.
