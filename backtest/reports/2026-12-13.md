# CoinPulse Strategy Tournament — 2026-12-13

_Generated 2026-12-13T01:00:24.650Z · 14 coins · 300 samples/window · 8.2s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`gbm_t` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 32.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 38.6 |
| 3 | Momentum | 40.0 |
| 4 | EWMA vol, zero drift (t) | 43.8 |
| 5 | GBM (normal) | 46.6 |
| 6 | GBM + Student-t | 47.4 |
| 7 | GARCH(1,1)-lite | 49.6 |
| 8 | Block bootstrap | 49.8 |
| 9 | Bootstrap (IID) | 50.6 |
| 10 | Mean-reversion (OU) | 84.8 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GBM + Student-t | 54 | **78** | 85 | 0.45 | 56 | 24% | 23.6 |
| 2 | Momentum | 51 | **78** | 87 | 0.45 | 63 | 25% | 24.0 |
| 3 | EWMA vol, zero drift (t) | 53 | **78** | 85 | 0.44 | 54 | 24% | 24.6 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 60 | **83** | 90 | 0.45 | 50 | — | 25.8 |
| 5 | GBM (normal) | 55 | **79** | 85 | 0.45 | 59 | 25% | 26.1 |
| 6 | GARCH(1,1)-lite | 51 | **75** | 86 | 0.44 | 55 | 23% | 26.3 |
| 7 | Ensemble (GBM-t + bootstraps) | 51 | **77** | 86 | 0.44 | 58 | 24% | 26.6 |
| 8 | Bootstrap (IID) | 51 | **77** | 85 | 0.44 | 58 | 24% | 29.4 |
| 9 | Block bootstrap | 50 | **75** | 84 | 0.43 | 61 | 24% | 31.3 |
| 10 | Mean-reversion (OU) | 42 | **67** | 77 | 0.46 | 50 | 21% | 46.1 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 57 | **82** | 90 | 0.47 | 46 | — | 24.9 |
| 2 | Momentum | 47 | **73** | 84 | 0.47 | 61 | 36% | 28.0 |
| 3 | GBM (normal) | 46 | **72** | 82 | 0.48 | 56 | 36% | 32.1 |
| 4 | Ensemble (GBM-t + bootstraps) | 43 | **71** | 82 | 0.46 | 54 | 35% | 33.4 |
| 5 | EWMA vol, zero drift (t) | 43 | **73** | 82 | 0.46 | 59 | 34% | 34.7 |
| 6 | GBM + Student-t | 41 | **71** | 82 | 0.47 | 55 | 34% | 35.4 |
| 7 | GARCH(1,1)-lite | 41 | **69** | 82 | 0.47 | 54 | 33% | 36.6 |
| 8 | Block bootstrap | 43 | **71** | 81 | 0.45 | 57 | 36% | 38.3 |
| 9 | Bootstrap (IID) | 42 | **71** | 80 | 0.45 | 51 | 34% | 40.1 |
| 10 | Mean-reversion (OU) | 29 | **56** | 67 | 0.48 | 51 | 25% | 76.4 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 39 | **72** | 84 | 0.51 | 32 | — | 47.3 |
| 2 | Ensemble (GBM-t + bootstraps) | 32 | **62** | 78 | 0.51 | 40 | 61% | 55.9 |
| 3 | Momentum | 33 | **58** | 72 | 0.47 | 59 | 55% | 67.9 |
| 4 | EWMA vol, zero drift (t) | 32 | **56** | 69 | 0.51 | 52 | 50% | 72.0 |
| 5 | Block bootstrap | 28 | **50** | 68 | 0.49 | 41 | 53% | 79.8 |
| 6 | GBM (normal) | 28 | **52** | 67 | 0.53 | 39 | 51% | 81.7 |
| 7 | Bootstrap (IID) | 26 | **50** | 67 | 0.49 | 35 | 50% | 82.4 |
| 8 | GBM + Student-t | 29 | **52** | 65 | 0.52 | 42 | 50% | 83.4 |
| 9 | GARCH(1,1)-lite | 26 | **50** | 65 | 0.52 | 41 | 47% | 86.0 |
| 10 | Mean-reversion (OU) | 19 | **34** | 45 | 0.54 | 54 | 41% | 132.0 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.44 / 47% / 35.2 | 73% / 0.44 / 38% / 32.3 | 52% / 0.49 / 33% / 72 |
| ETH | 84% / 0.42 / 46% / 35.7 | 77% / 0.42 / 42% / 26.9 | 52% / 0.43 / 22% / 75 |
| SOL | 77% / 0.42 / 46% / 25.8 | 73% / 0.43 / 44% / 31.1 | 51% / 0.46 / 29% / 75.4 |
| BNB | 80% / 0.47 / 47% / 15.4 | 72% / 0.48 / 38% / 20.3 | 57% / 0.49 / 21% / 61.3 |
| XRP | 84% / 0.42 / 55% / 37.2 | 80% / 0.42 / 55% / 30.1 | 65% / 0.47 / 43% / 43.8 |
| SUI | 85% / 0.46 / 53% / 21.3 | 83% / 0.49 / 49% / 21.7 | 83% / 0.55 / 22% / 44.1 |
| AVAX | 85% / 0.49 / 49% / 26 | 82% / 0.52 / 37% / 16.4 | 68% / 0.58 / 19% / 57 |
| LINK | 82% / 0.46 / 35% / 19.9 | 82% / 0.46 / 31% / 14.9 | 78% / 0.5 / 27% / 20.5 |
| INJ | 82% / 0.47 / 39% / 19.7 | 94% / 0.51 / 46% / 34.8 | 90% / 0.54 / 38% / 40.6 |
| OP | 88% / 0.46 / 59% / 27.9 | 93% / 0.49 / 52% / 41 | 97% / 0.53 / 30% / 43 |
| ARB | 85% / 0.45 / 47% / 32.5 | 82% / 0.49 / 31% / 16.8 | 73% / 0.53 / 22% / 30.1 |
| DOGE | 81% / 0.47 / 69% / 29 | 86% / 0.49 / 66% / 19.3 | 68% / 0.51 / 59% / 27 |
| TIA | 86% / 0.45 / 50% / 20.4 | 90% / 0.48 / 51% / 24.1 | 95% / 0.53 / 24% / 40.5 |
| APT | 84% / 0.48 / 61% / 15.3 | 86% / 0.52 / 65% / 18.6 | 79% / 0.55 / 59% / 31.9 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
