# CurrentIQ | NYISO Virtual Trading

Jan 1, 2023 to Dec 17, 2026 · 1,447 daily observations  
Simulated P&L in USD after modeled costs.

[Investor brief (PDF)](data/docs/currentiq-nyiso-investor-brief.pdf) · [Investor overview](data/docs/nyiso-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$3,457,986** | **2.978** | **-$152,008** | **-$82,664** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Maximum drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|
| 2023 | $426,902 | -$150,484 | -$45,898 | Pending | Pending |
| 2024 | $1,180,388 | -$58,624 | -$20,851 | Pending | Pending |
| 2025 | $764,152 | -$135,400 | -$82,664 | Pending | Pending |
| 2026 | $1,086,544 | -$125,260 | -$55,442 | Pending | Pending |

## Coverage

Blank amounts are pending and excluded from totals. A zero is a reported result. Each period shows reported days and calendar days within the dates shown. Partial periods include only reported days.

Required capital covers operating needs plus twice maximum drawdown. ROC includes 4% annual interest on available cash. Trading P&L excludes interest.

Simulated fills exclude own-price impact. Executable depth remains unverified. Modeled allocations and published portfolio scaling remain under review.

## Risk

Market prices, liquidity and execution costs can change results. Losses can exceed the drawdown shown.

Partial totals use reported days only. Blanks are pending. Estimates may be revised. Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv)
