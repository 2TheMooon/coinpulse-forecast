# CoinPulse Strategy Tournament — 2026-12-15

_Generated 2026-12-15T06:23:12.328Z · 14 coins · 300 samples/window · 8.0s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 33.6 |
| 2 | Ensemble (GBM-t + bootstraps) | 36.6 |
| 3 | Momentum | 37.1 |
| 4 | EWMA vol, zero drift (t) | 42.0 |
| 5 | GBM (normal) | 45.5 |
| 6 | GBM + Student-t | 45.8 |
| 7 | Block bootstrap | 46.5 |
| 8 | GARCH(1,1)-lite | 47.6 |
| 9 | Bootstrap (IID) | 48.5 |
| 10 | Mean-reversion (OU) | 88.7 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 54 | **81** | 89 | 0.48 | 61 | 26% | 15.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 54 | **80** | 87 | 0.47 | 56 | 24% | 17.7 |
| 3 | GBM + Student-t | 55 | **80** | 86 | 0.48 | 54 | 25% | 19.1 |
| 4 | Bootstrap (IID) | 54 | **79** | 86 | 0.46 | 53 | 24% | 19.4 |
| 5 | Block bootstrap | 51 | **79** | 86 | 0.46 | 58 | 24% | 19.8 |
| 6 | GARCH(1,1)-lite | 53 | **79** | 87 | 0.47 | 52 | 24% | 20.5 |
| 7 | EWMA vol, zero drift (t) | 56 | **80** | 87 | 0.47 | 57 | 25% | 20.7 |
| 8 | GBM (normal) | 58 | **82** | 87 | 0.47 | 59 | 25% | 22.9 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 60 | **84** | 89 | 0.46 | 52 | — | 26.2 |
| 10 | Mean-reversion (OU) | 43 | **69** | 77 | 0.48 | 51 | 20% | 41.2 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 56 | **81** | 89 | 0.47 | 48 | — | 25.8 |
| 2 | Momentum | 50 | **78** | 86 | 0.47 | 63 | 36% | 27.4 |
| 3 | GBM (normal) | 51 | **75** | 82 | 0.47 | 54 | 36% | 29.2 |
| 4 | EWMA vol, zero drift (t) | 47 | **75** | 84 | 0.45 | 60 | 35% | 31.2 |
| 5 | GBM + Student-t | 46 | **74** | 82 | 0.47 | 54 | 34% | 31.7 |
| 6 | Ensemble (GBM-t + bootstraps) | 46 | **73** | 84 | 0.46 | 55 | 35% | 32.2 |
| 7 | GARCH(1,1)-lite | 45 | **72** | 83 | 0.47 | 55 | 33% | 32.9 |
| 8 | Block bootstrap | 45 | **71** | 82 | 0.45 | 57 | 36% | 34.4 |
| 9 | Bootstrap (IID) | 46 | **72** | 82 | 0.45 | 51 | 34% | 35.4 |
| 10 | Mean-reversion (OU) | 28 | **53** | 64 | 0.48 | 51 | 26% | 84.4 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **71** | 83 | 0.51 | 31 | — | 48.9 |
| 2 | Ensemble (GBM-t + bootstraps) | 31 | **60** | 78 | 0.50 | 39 | 61% | 59.7 |
| 3 | Momentum | 31 | **58** | 72 | 0.48 | 60 | 55% | 68.2 |
| 4 | EWMA vol, zero drift (t) | 30 | **56** | 69 | 0.51 | 52 | 50% | 74.0 |
| 5 | GBM (normal) | 28 | **51** | 66 | 0.52 | 41 | 51% | 84.4 |
| 6 | Block bootstrap | 26 | **49** | 65 | 0.49 | 43 | 53% | 85.3 |
| 7 | GBM + Student-t | 27 | **51** | 64 | 0.52 | 43 | 50% | 86.5 |
| 8 | GARCH(1,1)-lite | 24 | **49** | 65 | 0.51 | 41 | 47% | 89.2 |
| 9 | Bootstrap (IID) | 24 | **48** | 63 | 0.49 | 33 | 50% | 90.5 |
| 10 | Mean-reversion (OU) | 17 | **31** | 42 | 0.54 | 54 | 45% | 140.5 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.44 / 49% / 35.7 | 72% / 0.43 / 39% / 37 | 51% / 0.48 / 33% / 78.5 |
| ETH | 84% / 0.41 / 47% / 36.3 | 76% / 0.41 / 44% / 31.5 | 52% / 0.42 / 24% / 78 |
| SOL | 77% / 0.42 / 46% / 25.9 | 72% / 0.42 / 44% / 36.4 | 51% / 0.46 / 29% / 77.8 |
| BNB | 78% / 0.5 / 51% / 16.6 | 69% / 0.5 / 41% / 27.6 | 52% / 0.51 / 21% / 78.4 |
| XRP | 84% / 0.42 / 59% / 39.8 | 79% / 0.42 / 59% / 31.9 | 65% / 0.47 / 46% / 45.6 |
| SUI | 85% / 0.46 / 53% / 22.6 | 83% / 0.48 / 48% / 22.3 | 83% / 0.54 / 21% / 42.2 |
| AVAX | 85% / 0.49 / 50% / 26.3 | 82% / 0.51 / 38% / 14.9 | 68% / 0.57 / 19% / 55.7 |
| LINK | 84% / 0.45 / 36% / 23.3 | 80% / 0.45 / 38% / 13.7 | 78% / 0.49 / 27% / 24.8 |
| INJ | 85% / 0.48 / 47% / 16.1 | 89% / 0.52 / 46% / 30 | 83% / 0.57 / 27% / 31.1 |
| OP | 88% / 0.46 / 61% / 26.2 | 93% / 0.49 / 54% / 39.9 | 97% / 0.53 / 32% / 42.9 |
| ARB | 85% / 0.45 / 46% / 34.4 | 82% / 0.49 / 30% / 16.1 | 73% / 0.52 / 21% / 30.8 |
| DOGE | 81% / 0.47 / 70% / 29.1 | 83% / 0.48 / 69% / 17.8 | 68% / 0.51 / 60% / 25.9 |
| TIA | 86% / 0.45 / 51% / 18.7 | 89% / 0.48 / 49% / 23.5 | 95% / 0.53 / 22% / 40.1 |
| APT | 84% / 0.48 / 61% / 15.7 | 86% / 0.51 / 66% / 18.8 | 78% / 0.54 / 59% / 32.4 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
