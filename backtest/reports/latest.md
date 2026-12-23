# CoinPulse Strategy Tournament — 2026-12-23

_Generated 2026-12-23T16:25:01.665Z · 14 coins · 300 samples/window · 8.4s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36.8 |
| 2 | Momentum | 39.2 |
| 3 | EWMA vol, zero drift (t) | 45.5 |
| 4 | GBM (normal) | 48.5 |
| 5 | Ensemble (GBM-t + bootstraps) | 49.8 |
| 6 | GBM + Student-t | 51.3 |
| 7 | GARCH(1,1)-lite | 56.9 |
| 8 | Bootstrap (IID) | 65.5 |
| 9 | Block bootstrap | 67.6 |
| 10 | Mean-reversion (OU) | 103.6 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **73** | 83 | 0.49 | 60 | 26% | 21.9 |
| 2 | EWMA vol, zero drift (t) | 50 | **76** | 82 | 0.46 | 55 | 25% | 23.0 |
| 3 | GBM (normal) | 51 | **76** | 83 | 0.45 | 45 | 26% | 25.7 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 57 | **83** | 89 | 0.43 | 43 | — | 26.1 |
| 5 | GBM + Student-t | 50 | **75** | 82 | 0.45 | 49 | 25% | 27.0 |
| 6 | Ensemble (GBM-t + bootstraps) | 48 | **74** | 81 | 0.45 | 51 | 23% | 30.8 |
| 7 | GARCH(1,1)-lite | 47 | **74** | 81 | 0.45 | 49 | 24% | 31.3 |
| 8 | Block bootstrap | 44 | **70** | 80 | 0.45 | 54 | 22% | 37.0 |
| 9 | Bootstrap (IID) | 48 | **71** | 80 | 0.44 | 51 | 23% | 37.1 |
| 10 | Mean-reversion (OU) | 38 | **63** | 70 | 0.46 | 47 | 20% | 62.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 46 | **74** | 82 | 0.50 | 64 | 37% | 28.9 |
| 2 | GBM (normal) | 49 | **72** | 80 | 0.46 | 46 | 37% | 32.1 |
| 3 | Shipped engine (forecast.js) _(shipped)_ | 53 | **81** | 89 | 0.44 | 42 | — | 32.5 |
| 4 | EWMA vol, zero drift (t) | 46 | **71** | 80 | 0.47 | 61 | 35% | 35.6 |
| 5 | GBM + Student-t | 47 | **70** | 80 | 0.45 | 50 | 35% | 37.1 |
| 6 | GARCH(1,1)-lite | 43 | **68** | 78 | 0.45 | 51 | 33% | 41.9 |
| 7 | Ensemble (GBM-t + bootstraps) | 42 | **66** | 78 | 0.45 | 48 | 34% | 44.9 |
| 8 | Bootstrap (IID) | 41 | **67** | 78 | 0.44 | 45 | 33% | 47.4 |
| 9 | Block bootstrap | 41 | **65** | 74 | 0.45 | 54 | 33% | 52.3 |
| 10 | Mean-reversion (OU) | 28 | **51** | 60 | 0.46 | 42 | 28% | 95.1 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 37 | **73** | 85 | 0.46 | 37 | — | 51.8 |
| 2 | Momentum | 33 | **59** | 73 | 0.49 | 64 | 54% | 66.7 |
| 3 | Ensemble (GBM-t + bootstraps) | 28 | **55** | 74 | 0.46 | 43 | 60% | 73.8 |
| 4 | EWMA vol, zero drift (t) | 29 | **55** | 68 | 0.49 | 54 | 51% | 77.9 |
| 5 | GBM (normal) | 26 | **53** | 66 | 0.47 | 42 | 53% | 87.8 |
| 6 | GBM + Student-t | 25 | **51** | 65 | 0.47 | 45 | 52% | 89.8 |
| 7 | GARCH(1,1)-lite | 22 | **47** | 64 | 0.46 | 41 | 47% | 97.6 |
| 8 | Bootstrap (IID) | 22 | **43** | 57 | 0.44 | 41 | 48% | 111.9 |
| 9 | Block bootstrap | 22 | **43** | 54 | 0.45 | 44 | 49% | 113.5 |
| 10 | Mean-reversion (OU) | 13 | **27** | 37 | 0.49 | 43 | 119% | 153.2 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.4 / 45% / 34.7 | 70% / 0.38 / 42% / 47.7 | 48% / 0.4 / 51% / 99.6 |
| ETH | 82% / 0.38 / 39% / 37.1 | 73% / 0.37 / 44% / 43.2 | 57% / 0.37 / 43% / 83 |
| SOL | 77% / 0.39 / 41% / 28.1 | 65% / 0.38 / 38% / 55.7 | 51% / 0.39 / 46% / 96.7 |
| BNB | 80% / 0.46 / 47% / 20 | 70% / 0.45 / 48% / 35.1 | 52% / 0.43 / 35% / 82 |
| XRP | 84% / 0.39 / 47% / 40.2 | 79% / 0.39 / 42% / 35.3 | 59% / 0.43 / 29% / 67.7 |
| SUI | 82% / 0.44 / 38% / 19 | 86% / 0.46 / 35% / 25.4 | 90% / 0.5 / 21% / 33 |
| AVAX | 85% / 0.46 / 39% / 26.3 | 80% / 0.47 / 35% / 15.3 | 83% / 0.51 / 27% / 31.9 |
| LINK | 82% / 0.44 / 38% / 17.1 | 83% / 0.42 / 35% / 26 | 81% / 0.43 / 46% / 31.6 |
| INJ | 82% / 0.46 / 41% / 20 | 92% / 0.49 / 45% / 24.8 | 90% / 0.53 / 30% / 29.1 |
| OP | 88% / 0.46 / 39% / 23.7 | 94% / 0.47 / 39% / 46.6 | 98% / 0.49 / 27% / 34.2 |
| ARB | 84% / 0.45 / 45% / 27.7 | 82% / 0.47 / 34% / 12.2 | 73% / 0.5 / 25% / 25.5 |
| DOGE | 81% / 0.45 / 54% / 28.6 | 83% / 0.45 / 55% / 22.6 | 62% / 0.46 / 48% / 43 |
| TIA | 86% / 0.44 / 41% / 21.3 | 94% / 0.46 / 41% / 32.6 | 98% / 0.48 / 52% / 40.8 |
| APT | 78% / 0.44 / 53% / 21.1 | 87% / 0.46 / 55% / 31.9 | 81% / 0.47 / 32% / 27.2 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
