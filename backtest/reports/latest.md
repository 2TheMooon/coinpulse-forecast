# CoinPulse Strategy Tournament — 2026-12-07

_Generated 2026-12-07T22:39:25.650Z · 14 coins · 300 samples/window · 14.0s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`gbm_t` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 30.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 35.5 |
| 3 | Momentum | 37.2 |
| 4 | EWMA vol, zero drift (t) | 38.1 |
| 5 | GBM (normal) | 40.5 |
| 6 | GBM + Student-t | 41.5 |
| 7 | Block bootstrap | 43.4 |
| 8 | GARCH(1,1)-lite | 43.7 |
| 9 | Bootstrap (IID) | 44.5 |
| 10 | Mean-reversion (OU) | 71.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GBM + Student-t | 56 | **80** | 86 | 0.47 | 56 | 24% | 20.2 |
| 2 | Momentum | 52 | **78** | 87 | 0.45 | 61 | 25% | 22.0 |
| 3 | GBM (normal) | 57 | **81** | 86 | 0.46 | 59 | 25% | 22.3 |
| 4 | GARCH(1,1)-lite | 53 | **78** | 85 | 0.46 | 54 | 23% | 23.1 |
| 5 | EWMA vol, zero drift (t) | 56 | **80** | 86 | 0.45 | 58 | 24% | 23.3 |
| 6 | Ensemble (GBM-t + bootstraps) | 52 | **78** | 85 | 0.45 | 57 | 24% | 24.6 |
| 7 | Shipped engine (forecast.js) _(shipped)_ | 62 | **85** | 90 | 0.47 | 51 | — | 25.2 |
| 8 | Block bootstrap | 50 | **77** | 85 | 0.45 | 61 | 24% | 25.5 |
| 9 | Bootstrap (IID) | 52 | **78** | 85 | 0.45 | 53 | 23% | 26.6 |
| 10 | Mean-reversion (OU) | 47 | **72** | 80 | 0.46 | 53 | 21% | 34.3 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 59 | **83** | 89 | 0.49 | 47 | — | 23.1 |
| 2 | GBM (normal) | 48 | **73** | 83 | 0.50 | 55 | 35% | 26.1 |
| 3 | Momentum | 48 | **73** | 84 | 0.47 | 58 | 36% | 26.4 |
| 4 | GBM + Student-t | 44 | **73** | 82 | 0.50 | 53 | 34% | 28.9 |
| 5 | Ensemble (GBM-t + bootstraps) | 45 | **71** | 82 | 0.48 | 53 | 34% | 29.3 |
| 6 | EWMA vol, zero drift (t) | 46 | **75** | 83 | 0.47 | 59 | 34% | 29.3 |
| 7 | GARCH(1,1)-lite | 43 | **72** | 82 | 0.49 | 55 | 32% | 29.9 |
| 8 | Bootstrap (IID) | 43 | **72** | 81 | 0.47 | 47 | 34% | 32.1 |
| 9 | Block bootstrap | 44 | **70** | 81 | 0.47 | 53 | 35% | 32.9 |
| 10 | Mean-reversion (OU) | 37 | **60** | 72 | 0.50 | 53 | 25% | 58.9 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 43 | **74** | 84 | 0.54 | 35 | — | 43.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 36 | **65** | 78 | 0.53 | 41 | 59% | 52.5 |
| 3 | EWMA vol, zero drift (t) | 37 | **60** | 72 | 0.53 | 52 | 49% | 61.7 |
| 4 | Momentum | 33 | **60** | 73 | 0.48 | 57 | 55% | 63.1 |
| 5 | Block bootstrap | 31 | **55** | 68 | 0.52 | 38 | 52% | 72.0 |
| 6 | GBM (normal) | 32 | **57** | 70 | 0.56 | 39 | 50% | 73.0 |
| 7 | Bootstrap (IID) | 29 | **55** | 68 | 0.52 | 38 | 49% | 74.8 |
| 8 | GBM + Student-t | 32 | **56** | 68 | 0.55 | 43 | 49% | 75.4 |
| 9 | GARCH(1,1)-lite | 29 | **55** | 69 | 0.55 | 42 | 46% | 78.3 |
| 10 | Mean-reversion (OU) | 23 | **40** | 50 | 0.57 | 56 | 33% | 120.3 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 85% / 0.46 / 50% / 34.9 | 77% / 0.48 / 38% / 25.9 | 57% / 0.53 / 32% / 63.2 |
| ETH | 84% / 0.44 / 46% / 35.6 | 77% / 0.44 / 39% / 24.1 | 59% / 0.47 / 21% / 58.2 |
| SOL | 80% / 0.43 / 49% / 20.7 | 77% / 0.45 / 44% / 19.1 | 56% / 0.48 / 32% / 57.9 |
| BNB | 82% / 0.49 / 47% / 14.3 | 77% / 0.5 / 37% / 7.8 | 62% / 0.53 / 19% / 53 |
| XRP | 85% / 0.43 / 55% / 38.2 | 80% / 0.45 / 56% / 28.7 | 65% / 0.49 / 46% / 35.1 |
| SUI | 85% / 0.49 / 58% / 15.7 | 82% / 0.52 / 56% / 24 | 81% / 0.59 / 40% / 44.8 |
| AVAX | 85% / 0.5 / 54% / 25.5 | 82% / 0.54 / 39% / 22 | 68% / 0.6 / 25% / 59.2 |
| LINK | 86% / 0.49 / 36% / 20.6 | 83% / 0.5 / 37% / 11.3 | 78% / 0.54 / 27% / 30.3 |
| INJ | 85% / 0.48 / 36% / 22.5 | 93% / 0.52 / 45% / 36.7 | 92% / 0.55 / 46% / 45.7 |
| OP | 88% / 0.47 / 58% / 30.2 | 92% / 0.5 / 52% / 38 | 95% / 0.54 / 30% / 39.6 |
| ARB | 84% / 0.48 / 47% / 28.4 | 79% / 0.51 / 32% / 17 | 75% / 0.56 / 25% / 32.7 |
| DOGE | 84% / 0.48 / 70% / 27.8 | 86% / 0.5 / 66% / 19.8 | 70% / 0.54 / 60% / 26.2 |
| TIA | 89% / 0.46 / 49% / 23 | 94% / 0.49 / 51% / 27.8 | 95% / 0.54 / 27% / 35.7 |
| APT | 84% / 0.48 / 61% / 15 | 86% / 0.52 / 63% / 20.8 | 79% / 0.57 / 59% / 30.8 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
