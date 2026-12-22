# CoinPulse Strategy Tournament — 2026-12-22

_Generated 2026-12-22T16:33:59.222Z · 14 coins · 300 samples/window · 12.2s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36.8 |
| 2 | Momentum | 40.0 |
| 3 | EWMA vol, zero drift (t) | 47.3 |
| 4 | GBM (normal) | 52.2 |
| 5 | Ensemble (GBM-t + bootstraps) | 53.6 |
| 6 | GBM + Student-t | 54.4 |
| 7 | GARCH(1,1)-lite | 61.3 |
| 8 | Bootstrap (IID) | 70.5 |
| 9 | Block bootstrap | 74.4 |
| 10 | Mean-reversion (OU) | 107.3 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **77** | 87 | 0.46 | 62 | 26% | 21.0 |
| 2 | EWMA vol, zero drift (t) | 54 | **79** | 84 | 0.44 | 57 | 25% | 23.8 |
| 3 | Shipped engine (forecast.js) _(shipped)_ | 61 | **84** | 90 | 0.45 | 40 | — | 28.4 |
| 4 | GBM + Student-t | 52 | **78** | 84 | 0.43 | 47 | 25% | 28.5 |
| 5 | GBM (normal) | 51 | **78** | 85 | 0.42 | 45 | 26% | 30.6 |
| 6 | Ensemble (GBM-t + bootstraps) | 46 | **75** | 83 | 0.42 | 50 | 24% | 34.2 |
| 7 | GARCH(1,1)-lite | 47 | **75** | 83 | 0.42 | 47 | 24% | 35.6 |
| 8 | Bootstrap (IID) | 45 | **72** | 82 | 0.41 | 49 | 23% | 42.4 |
| 9 | Block bootstrap | 42 | **70** | 80 | 0.42 | 56 | 22% | 44.9 |
| 10 | Mean-reversion (OU) | 38 | **64** | 72 | 0.42 | 45 | 20% | 64.1 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 46 | **73** | 83 | 0.47 | 62 | 37% | 30.5 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 53 | **81** | 88 | 0.43 | 42 | — | 34.6 |
| 3 | EWMA vol, zero drift (t) | 42 | **70** | 81 | 0.45 | 60 | 35% | 40.7 |
| 4 | GBM (normal) | 43 | **71** | 81 | 0.44 | 50 | 37% | 43.3 |
| 5 | GBM + Student-t | 40 | **69** | 81 | 0.43 | 52 | 36% | 48.6 |
| 6 | GARCH(1,1)-lite | 38 | **67** | 79 | 0.42 | 55 | 33% | 53.0 |
| 7 | Ensemble (GBM-t + bootstraps) | 37 | **66** | 78 | 0.42 | 51 | 34% | 56.0 |
| 8 | Bootstrap (IID) | 35 | **65** | 77 | 0.41 | 44 | 33% | 61.4 |
| 9 | Block bootstrap | 37 | **64** | 72 | 0.41 | 56 | 33% | 65.1 |
| 10 | Mean-reversion (OU) | 22 | **49** | 61 | 0.42 | 40 | 26% | 104.0 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **73** | 88 | 0.45 | 39 | — | 47.4 |
| 2 | Momentum | 32 | **59** | 72 | 0.50 | 63 | 55% | 68.4 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **57** | 74 | 0.46 | 45 | 61% | 70.7 |
| 4 | EWMA vol, zero drift (t) | 27 | **56** | 68 | 0.49 | 54 | 51% | 77.6 |
| 5 | GBM (normal) | 27 | **54** | 67 | 0.47 | 43 | 54% | 82.8 |
| 6 | GBM + Student-t | 27 | **53** | 65 | 0.47 | 47 | 53% | 86.0 |
| 7 | GARCH(1,1)-lite | 23 | **48** | 64 | 0.46 | 45 | 48% | 95.4 |
| 8 | Bootstrap (IID) | 23 | **43** | 59 | 0.44 | 42 | 49% | 107.8 |
| 9 | Block bootstrap | 23 | **42** | 54 | 0.45 | 45 | 49% | 113.2 |
| 10 | Mean-reversion (OU) | 14 | **27** | 36 | 0.48 | 44 | 135% | 153.8 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.4 / 41% / 39.7 | 69% / 0.38 / 42% / 57.4 | 49% / 0.4 / 51% / 89.7 |
| ETH | 82% / 0.4 / 36% / 41.3 | 72% / 0.36 / 34% / 43.4 | 62% / 0.35 / 46% / 77.7 |
| SOL | 78% / 0.41 / 41% / 30.2 | 66% / 0.38 / 42% / 60.4 | 49% / 0.39 / 48% / 84.3 |
| BNB | 81% / 0.46 / 50% / 20 | 68% / 0.43 / 51% / 38.9 | 57% / 0.41 / 41% / 72.3 |
| XRP | 84% / 0.41 / 42% / 33.9 | 79% / 0.38 / 35% / 37.5 | 59% / 0.42 / 37% / 64.1 |
| SUI | 89% / 0.45 / 31% / 30 | 86% / 0.45 / 37% / 26.1 | 87% / 0.48 / 27% / 36 |
| AVAX | 88% / 0.46 / 31% / 37.2 | 82% / 0.47 / 39% / 10.6 | 81% / 0.5 / 29% / 26.6 |
| LINK | 88% / 0.46 / 35% / 16.4 | 82% / 0.42 / 44% / 24.4 | 81% / 0.42 / 48% / 29.9 |
| INJ | 85% / 0.49 / 35% / 26 | 93% / 0.49 / 37% / 32.1 | 83% / 0.52 / 25% / 21.2 |
| OP | 86% / 0.46 / 42% / 31.9 | 93% / 0.46 / 45% / 46.2 | 97% / 0.48 / 32% / 34.3 |
| ARB | 82% / 0.46 / 34% / 17.1 | 80% / 0.47 / 28% / 16.2 | 73% / 0.49 / 32% / 33 |
| DOGE | 82% / 0.46 / 47% / 29.3 | 79% / 0.44 / 55% / 27.7 | 68% / 0.45 / 46% / 36.1 |
| TIA | 85% / 0.46 / 39% / 24.4 | 92% / 0.45 / 42% / 29.7 | 94% / 0.47 / 54% / 36.4 |
| APT | 84% / 0.46 / 53% / 19.8 | 87% / 0.46 / 55% / 33.9 | 81% / 0.47 / 33% / 21.4 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
