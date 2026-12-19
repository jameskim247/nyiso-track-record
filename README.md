# CurrentIQ | NYISO Virtual Trading

Jan 1, 2023 to Dec 18, 2026 · 1,448 daily observations

Simulated P&L in USD.

[Investor brief (PDF)](data/docs/currentiq-nyiso-investor-brief.pdf) · [Investor overview](data/docs/nyiso-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$1,768,422** | **2.978** | **-$73,055** | **-$42,352** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Sharpe | Max drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | $226,228.55 | 1.619 | -$73,055 | -$32,157 | $859,881.43 | 29.97% |
| 2024 | $604,746.74 | 4.490 | -$28,269 | -$10,470 | $697,329.26 | 91.41% |
| 2025 | $386,256.78 | 2.452 | -$68,978 | -$42,352 | $320,520.16 | 126.21% |
| 2026 YTD | $551,189.92 | 3.455 | -$62,845 | -$27,773 | $588,625.68 | 97.87% |

Capital includes operating cash and a risk reserve. ROC includes 4% annual interest on available cash.

Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv) · [Capital and ROC](data/core/capital.csv) · [Performance](data/core/performance.csv)
