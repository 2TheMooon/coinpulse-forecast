# CoinPulse Strategy Tournament — 2026-12-29

_Generated 2026-12-29T17:01:13.743Z · 14 coins · 300 samples/window · 9.5s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36.0 |
| 2 | Momentum | 36.6 |
| 3 | EWMA vol, zero drift (t) | 43.3 |
| 4 | GBM (normal) | 46.9 |
| 5 | Ensemble (GBM-t + bootstraps) | 47.9 |
| 6 | GBM + Student-t | 49.5 |
| 7 | GARCH(1,1)-lite | 55.1 |
| 8 | Bootstrap (IID) | 63.0 |
| 9 | Block bootstrap | 65.8 |
| 10 | Mean-reversion (OU) | 101.0 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 49 | **77** | 84 | 0.50 | 61 | 26% | 17.1 |
| 2 | EWMA vol, zero drift (t) | 53 | **76** | 83 | 0.47 | 55 | 26% | 20.8 |
| 3 | GBM (normal) | 53 | **77** | 84 | 0.46 | 51 | 27% | 21.7 |
| 4 | GBM + Student-t | 52 | **76** | 82 | 0.47 | 51 | 26% | 22.7 |
| 5 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.44 | 42 | — | 25.8 |
| 6 | GARCH(1,1)-lite | 49 | **74** | 82 | 0.46 | 41 | 24% | 27.2 |
| 7 | Ensemble (GBM-t + bootstraps) | 50 | **74** | 81 | 0.46 | 52 | 24% | 27.3 |
| 8 | Bootstrap (IID) | 48 | **73** | 81 | 0.45 | 49 | 23% | 31.3 |
| 9 | Block bootstrap | 45 | **70** | 80 | 0.46 | 57 | 23% | 34.9 |
| 10 | Mean-reversion (OU) | 40 | **63** | 71 | 0.47 | 44 | 21% | 57.9 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 46 | **75** | 83 | 0.52 | 61 | 37% | 28.7 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 54 | **81** | 89 | 0.45 | 40 | — | 30.1 |
| 3 | EWMA vol, zero drift (t) | 47 | **71** | 80 | 0.48 | 60 | 36% | 33.3 |
| 4 | GBM (normal) | 49 | **71** | 80 | 0.47 | 47 | 38% | 35.0 |
| 5 | GBM + Student-t | 47 | **69** | 79 | 0.47 | 49 | 36% | 37.8 |
| 6 | GARCH(1,1)-lite | 44 | **67** | 79 | 0.47 | 47 | 34% | 40.7 |
| 7 | Ensemble (GBM-t + bootstraps) | 42 | **67** | 77 | 0.47 | 47 | 34% | 43.0 |
| 8 | Bootstrap (IID) | 41 | **68** | 78 | 0.45 | 42 | 33% | 45.1 |
| 9 | Block bootstrap | 42 | **65** | 74 | 0.46 | 57 | 34% | 48.7 |
| 10 | Mean-reversion (OU) | 28 | **50** | 61 | 0.47 | 42 | 29% | 90.9 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **75** | 86 | 0.43 | 36 | — | 52.2 |
| 2 | Momentum | 35 | **60** | 74 | 0.48 | 65 | 55% | 64.0 |
| 3 | Ensemble (GBM-t + bootstraps) | 30 | **57** | 75 | 0.43 | 44 | 61% | 73.5 |
| 4 | EWMA vol, zero drift (t) | 30 | **57** | 70 | 0.46 | 59 | 52% | 75.7 |
| 5 | GBM (normal) | 28 | **53** | 69 | 0.45 | 45 | 54% | 84.2 |
| 6 | GBM + Student-t | 27 | **53** | 67 | 0.44 | 45 | 53% | 88.0 |
| 7 | GARCH(1,1)-lite | 23 | **49** | 65 | 0.43 | 44 | 48% | 97.4 |
| 8 | Bootstrap (IID) | 21 | **45** | 59 | 0.41 | 40 | 49% | 112.5 |
| 9 | Block bootstrap | 23 | **43** | 56 | 0.42 | 46 | 51% | 113.7 |
| 10 | Mean-reversion (OU) | 14 | **27** | 38 | 0.45 | 40 | 126% | 154.3 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.42 / 39% / 29.2 | 70% / 0.39 / 38% / 45.7 | 52% / 0.37 / 44% / 101.8 |
| ETH | 82% / 0.39 / 36% / 36.6 | 73% / 0.38 / 39% / 41.5 | 59% / 0.34 / 40% / 82.1 |
| SOL | 77% / 0.41 / 43% / 27.2 | 65% / 0.4 / 39% / 51.2 | 51% / 0.37 / 41% / 101.6 |
| BNB | 80% / 0.46 / 45% / 23.3 | 70% / 0.44 / 45% / 32.7 | 57% / 0.39 / 37% / 79.8 |
| XRP | 84% / 0.4 / 43% / 38.8 | 79% / 0.4 / 38% / 35.3 | 63% / 0.39 / 33% / 62 |
| SUI | 84% / 0.45 / 38% / 19.2 | 86% / 0.47 / 34% / 24.2 | 90% / 0.48 / 24% / 35 |
| AVAX | 85% / 0.45 / 39% / 26.9 | 82% / 0.47 / 34% / 18.2 | 86% / 0.48 / 32% / 34.4 |
| LINK | 82% / 0.45 / 41% / 17.8 | 83% / 0.44 / 35% / 20 | 84% / 0.4 / 41% / 41.8 |
| INJ | 82% / 0.47 / 36% / 18.8 | 92% / 0.5 / 39% / 25.8 | 86% / 0.52 / 33% / 17.9 |
| OP | 88% / 0.48 / 41% / 25.2 | 93% / 0.5 / 34% / 38.3 | 97% / 0.5 / 29% / 34.8 |
| ARB | 85% / 0.45 / 43% / 28.9 | 82% / 0.48 / 35% / 11 | 73% / 0.48 / 24% / 29.9 |
| DOGE | 81% / 0.46 / 51% / 28 | 83% / 0.46 / 48% / 20.8 | 68% / 0.43 / 56% / 36.9 |
| TIA | 86% / 0.46 / 45% / 20.3 | 92% / 0.48 / 49% / 28.2 | 97% / 0.48 / 40% / 45.5 |
| APT | 80% / 0.46 / 51% / 20.8 | 87% / 0.47 / 51% / 28.3 | 79% / 0.47 / 35% / 27.5 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
