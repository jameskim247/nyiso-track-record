# CurrentIQ | NYISO Virtual Trading

Jan 1, 2023 to Dec 22, 2026 · 1,452 daily observations

Simulated P&L in USD.

[Investor brief (PDF)](currentiq-nyiso-investor-brief.pdf) · [Repository](../../README.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$6,171,687** | **2.921** | **-$282,792** | **-$142,601** |

![Cumulative P&L and drawdown](assets/performance.svg)

## Annual results

| Year | P&L | Sharpe | Max drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | $816,334.22 | 1.674 | -$265,907 | -$77,585 | $2,726,647.58 | 33.60% |
| 2024 | $2,057,703.46 | 4.646 | -$111,686 | -$35,395 | $2,157,539.64 | 100.10% |
| 2025 | $1,367,464.78 | 2.374 | -$262,241 | -$142,601 | $1,120,900.54 | 127.71% |
| 2026 YTD | $1,930,184.49 | 3.273 | -$251,097 | -$110,626 | $2,298,388.68 | 88.24% |

Capital includes operating cash and a risk reserve. ROC includes 4% annual interest on available cash.

Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](../core/daily.csv) · [Weekly](../core/weekly.csv) · [Monthly](../core/monthly.csv) · [Annual](../core/summary.csv) · [Capital and ROC](../core/capital.csv) · [Performance](../core/performance.csv)
