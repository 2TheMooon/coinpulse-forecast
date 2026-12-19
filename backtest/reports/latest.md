# CoinPulse Strategy Tournament — 2026-12-19

_Generated 2026-12-19T14:55:02.263Z · 14 coins · 300 samples/window · 7.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 35.9 |
| 2 | Momentum | 38.2 |
| 3 | EWMA vol, zero drift (t) | 46.6 |
| 4 | Ensemble (GBM-t + bootstraps) | 49.8 |
| 5 | GBM (normal) | 51.5 |
| 6 | GBM + Student-t | 52.3 |
| 7 | GARCH(1,1)-lite | 56.9 |
| 8 | Bootstrap (IID) | 61.0 |
| 9 | Block bootstrap | 65.6 |
| 10 | Mean-reversion (OU) | 106.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **78** | 86 | 0.46 | 62 | 26% | 19.9 |
| 2 | EWMA vol, zero drift (t) | 52 | **78** | 85 | 0.44 | 57 | 25% | 24.3 |
| 3 | GBM + Student-t | 52 | **79** | 85 | 0.44 | 51 | 25% | 25.0 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 59 | **83** | 89 | 0.44 | 46 | — | 28.0 |
| 5 | GBM (normal) | 54 | **79** | 85 | 0.43 | 54 | 26% | 28.6 |
| 6 | GARCH(1,1)-lite | 49 | **77** | 85 | 0.43 | 52 | 24% | 29.6 |
| 7 | Ensemble (GBM-t + bootstraps) | 49 | **75** | 84 | 0.43 | 55 | 24% | 30.9 |
| 8 | Bootstrap (IID) | 48 | **76** | 83 | 0.43 | 50 | 24% | 33.8 |
| 9 | Block bootstrap | 45 | **74** | 82 | 0.43 | 60 | 23% | 37.3 |
| 10 | Mean-reversion (OU) | 37 | **63** | 71 | 0.45 | 47 | 20% | 62.9 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 55 | **81** | 89 | 0.45 | 42 | — | 29.8 |
| 2 | Momentum | 47 | **72** | 83 | 0.47 | 64 | 37% | 31.2 |
| 3 | GBM (normal) | 44 | **71** | 80 | 0.45 | 52 | 36% | 39.7 |
| 4 | EWMA vol, zero drift (t) | 42 | **71** | 81 | 0.45 | 59 | 35% | 41.8 |
| 5 | GBM + Student-t | 42 | **69** | 81 | 0.45 | 52 | 35% | 44.2 |
| 6 | GARCH(1,1)-lite | 38 | **68** | 80 | 0.44 | 54 | 33% | 48.2 |
| 7 | Ensemble (GBM-t + bootstraps) | 38 | **67** | 78 | 0.43 | 50 | 34% | 51.3 |
| 8 | Bootstrap (IID) | 38 | **67** | 79 | 0.43 | 47 | 34% | 51.4 |
| 9 | Block bootstrap | 36 | **66** | 75 | 0.43 | 54 | 34% | 58.1 |
| 10 | Mean-reversion (OU) | 22 | **48** | 58 | 0.45 | 43 | 25% | 105.5 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 37 | **73** | 85 | 0.48 | 33 | — | 49.7 |
| 2 | Momentum | 35 | **59** | 73 | 0.48 | 62 | 55% | 63.5 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **59** | 75 | 0.48 | 40 | 61% | 67.4 |
| 4 | EWMA vol, zero drift (t) | 30 | **56** | 68 | 0.50 | 54 | 51% | 73.6 |
| 5 | GBM (normal) | 27 | **52** | 66 | 0.49 | 41 | 53% | 86.3 |
| 6 | GBM + Student-t | 27 | **51** | 64 | 0.49 | 44 | 52% | 87.9 |
| 7 | GARCH(1,1)-lite | 23 | **48** | 65 | 0.49 | 43 | 48% | 92.9 |
| 8 | Bootstrap (IID) | 23 | **47** | 62 | 0.46 | 37 | 50% | 97.7 |
| 9 | Block bootstrap | 23 | **45** | 59 | 0.47 | 41 | 50% | 101.6 |
| 10 | Mean-reversion (OU) | 13 | **27** | 39 | 0.52 | 44 | 86% | 150.2 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.39 / 38% / 35.1 | 70% / 0.38 / 37% / 48.6 | 49% / 0.42 / 43% / 91.1 |
| ETH | 84% / 0.39 / 45% / 38.4 | 75% / 0.38 / 46% / 36.6 | 56% / 0.39 / 46% / 79.8 |
| SOL | 77% / 0.4 / 41% / 28.8 | 66% / 0.4 / 41% / 49.4 | 54% / 0.42 / 49% / 87.4 |
| BNB | 80% / 0.46 / 47% / 19.8 | 70% / 0.46 / 39% / 31.7 | 52% / 0.45 / 25% / 76.9 |
| XRP | 84% / 0.39 / 49% / 41.1 | 79% / 0.4 / 44% / 36.5 | 59% / 0.44 / 30% / 63.5 |
| SUI | 85% / 0.44 / 45% / 23.2 | 86% / 0.47 / 37% / 25 | 90% / 0.51 / 16% / 36.2 |
| AVAX | 85% / 0.48 / 42% / 27 | 80% / 0.5 / 27% / 10.2 | 81% / 0.54 / 8% / 34.6 |
| LINK | 84% / 0.44 / 32% / 22.9 | 83% / 0.43 / 28% / 22.3 | 81% / 0.46 / 41% / 26.7 |
| INJ | 85% / 0.48 / 50% / 25.4 | 92% / 0.52 / 46% / 34.2 | 86% / 0.55 / 24% / 32.1 |
| OP | 88% / 0.48 / 57% / 28 | 93% / 0.5 / 51% / 37.9 | 97% / 0.53 / 30% / 43.3 |
| ARB | 84% / 0.44 / 41% / 30 | 83% / 0.48 / 31% / 16.2 | 73% / 0.51 / 21% / 26.6 |
| DOGE | 81% / 0.45 / 58% / 32.3 | 83% / 0.46 / 54% / 22.2 | 65% / 0.48 / 48% / 37.5 |
| TIA | 86% / 0.45 / 45% / 21.4 | 92% / 0.47 / 51% / 27.7 | 97% / 0.51 / 29% / 36.2 |
| APT | 82% / 0.46 / 58% / 19.5 | 83% / 0.49 / 59% / 19 | 81% / 0.51 / 46% / 24.1 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
