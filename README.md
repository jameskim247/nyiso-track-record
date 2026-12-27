# CurrentIQ · NYISO Virtual Trading

These strategies trade the difference between day-ahead and real-time prices across New York zones.

**Simulated results · January 1, 2023 – December 26, 2026 · 1,456 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

Recent results include reconstructed decisions. [Dates and basis](methodology.md#recent-results)

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Short](data/strategies/short/daily.csv)** | $532K | 3.62 | 46.7% | -6.0% | -$53K | 41 / 48 |
| **[Balanced](data/strategies/balanced/daily.csv)** | $733K | 2.70 | 55.8% | -11.9% | -$76K | 39 / 48 |
| [Long + Short](data/portfolios/long-short/daily.csv) | $769K | 2.73 | 61.3% | -10.2% | -$49K | 40 / 48 |
| [Balanced + Long](data/portfolios/balanced-long/daily.csv) | $942K | 2.19 | 61.1% | -17.5% | -$130K | 39 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

On [October 21, 2026](https://mis.nyiso.com/public/csv/zonalBidLoad/20261001zonalBidLoad_csv.zip), NYISO reported zero virtual load and supply in all 11 zones for all 24 hours, so the simulation recorded no awards and $0 P&L.

![Cumulative simulated trading P&L and drawdown for Short and Balanced](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 26 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Short | $404,153 | $432,162 | $571,422 | $712,899 | $2,120,636 |
| Balanced | $305,007 | $674,880 | $919,199 | $1,022,975 | $2,922,061 |
| Long + Short | $455,432 | $590,444 | $926,968 | $1,095,949 | $3,068,793 |
| Balanced + Long | $319,614 | $805,974 | $1,249,236 | $1,381,864 | $3,756,689 |

Dollar results cover only the dates shown. Individual years are not annualized.

## Daily P&L correlation

| Strategy | Balanced | Short |
| :--- | ---: | ---: |
| Balanced | — | +0.64 |
| Short | +0.64 | — |

The portfolios model all component orders in the same auction. They are alternatives to the individual strategies and overlap with them. Low average correlation can coexist with large losses on the same day.

## Hosting a strategy or portfolio

[Contact James Kim, PhD](mailto:info@currentiq.app) to evaluate a complete strategy or portfolio at your desk’s proposed size. A smaller pilot requires its own execution and funding review.

Historical simulations do not establish achievable fills or future returns. [CurrentIQ](https://currentiq.app/)

[Daily commitments](commitments.csv) link simulated results to decisions recorded before the bidding cutoff. [How to verify](data/README.md#decision-verification)
