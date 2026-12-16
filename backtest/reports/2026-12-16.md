# CoinPulse Strategy Tournament — 2026-12-16

_Generated 2026-12-16T04:13:02.242Z · 14 coins · 300 samples/window · 11.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 33.9 |
| 2 | Momentum | 41.2 |
| 3 | Ensemble (GBM-t + bootstraps) | 42.9 |
| 4 | EWMA vol, zero drift (t) | 47.7 |
| 5 | GBM (normal) | 48.2 |
| 6 | GBM + Student-t | 50.6 |
| 7 | GARCH(1,1)-lite | 52.7 |
| 8 | Block bootstrap | 53.7 |
| 9 | Bootstrap (IID) | 56.1 |
| 10 | Mean-reversion (OU) | 97.5 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **79** | 87 | 0.45 | 65 | 26% | 22.3 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 89 | 0.48 | 48 | — | 25.2 |
| 3 | GBM + Student-t | 53 | **77** | 84 | 0.45 | 57 | 25% | 25.7 |
| 4 | GBM (normal) | 56 | **79** | 85 | 0.44 | 60 | 25% | 26.0 |
| 5 | GARCH(1,1)-lite | 52 | **77** | 85 | 0.44 | 52 | 24% | 26.9 |
| 6 | Ensemble (GBM-t + bootstraps) | 50 | **77** | 84 | 0.44 | 60 | 24% | 28.2 |
| 7 | EWMA vol, zero drift (t) | 53 | **77** | 84 | 0.44 | 58 | 25% | 28.2 |
| 8 | Bootstrap (IID) | 50 | **76** | 84 | 0.43 | 57 | 24% | 30.3 |
| 9 | Block bootstrap | 47 | **75** | 84 | 0.43 | 60 | 24% | 32.4 |
| 10 | Mean-reversion (OU) | 38 | **65** | 75 | 0.46 | 49 | 20% | 53.8 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 55 | **80** | 88 | 0.47 | 46 | — | 26.9 |
| 2 | Momentum | 45 | **73** | 83 | 0.47 | 63 | 36% | 31.7 |
| 3 | GBM (normal) | 44 | **72** | 81 | 0.47 | 54 | 36% | 33.8 |
| 4 | GBM + Student-t | 41 | **70** | 80 | 0.46 | 56 | 34% | 38.3 |
| 5 | EWMA vol, zero drift (t) | 42 | **71** | 81 | 0.45 | 57 | 34% | 39.1 |
| 6 | Ensemble (GBM-t + bootstraps) | 41 | **70** | 81 | 0.45 | 56 | 35% | 39.1 |
| 7 | GARCH(1,1)-lite | 40 | **68** | 80 | 0.46 | 56 | 33% | 41.4 |
| 8 | Block bootstrap | 41 | **69** | 80 | 0.45 | 56 | 36% | 42.5 |
| 9 | Bootstrap (IID) | 39 | **69** | 80 | 0.44 | 51 | 34% | 45.7 |
| 10 | Mean-reversion (OU) | 26 | **50** | 61 | 0.47 | 51 | 25% | 93.6 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36 | **70** | 82 | 0.51 | 32 | — | 49.6 |
| 2 | Ensemble (GBM-t + bootstraps) | 29 | **61** | 75 | 0.50 | 37 | 61% | 61.4 |
| 3 | Momentum | 30 | **58** | 72 | 0.48 | 60 | 55% | 69.6 |
| 4 | EWMA vol, zero drift (t) | 27 | **57** | 68 | 0.50 | 51 | 50% | 75.8 |
| 5 | GBM (normal) | 26 | **52** | 65 | 0.52 | 41 | 51% | 84.9 |
| 6 | Block bootstrap | 25 | **49** | 65 | 0.48 | 43 | 54% | 86.3 |
| 7 | GBM + Student-t | 25 | **51** | 64 | 0.52 | 43 | 50% | 87.9 |
| 8 | GARCH(1,1)-lite | 22 | **50** | 65 | 0.51 | 42 | 47% | 89.8 |
| 9 | Bootstrap (IID) | 22 | **48** | 63 | 0.49 | 34 | 50% | 92.1 |
| 10 | Mean-reversion (OU) | 15 | **30** | 40 | 0.53 | 55 | 40% | 145.0 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.45 / 41% / 33.9 | 69% / 0.43 / 41% / 44.5 | 51% / 0.47 / 33% / 81 |
| ETH | 82% / 0.44 / 42% / 35.9 | 79% / 0.41 / 39% / 27.2 | 52% / 0.42 / 27% / 86 |
| SOL | 80% / 0.45 / 38% / 22.1 | 73% / 0.42 / 38% / 42.4 | 48% / 0.46 / 32% / 85.7 |
| BNB | 76% / 0.51 / 50% / 10.8 | 66% / 0.49 / 39% / 28.2 | 57% / 0.5 / 25% / 74.7 |
| XRP | 85% / 0.45 / 50% / 37.9 | 80% / 0.42 / 54% / 30.1 | 63% / 0.47 / 48% / 45.8 |
| SUI | 91% / 0.48 / 47% / 30.8 | 83% / 0.47 / 45% / 20.4 | 78% / 0.53 / 19% / 42.2 |
| AVAX | 88% / 0.5 / 51% / 35.6 | 80% / 0.51 / 39% / 14.5 | 70% / 0.57 / 24% / 55.7 |
| LINK | 85% / 0.48 / 39% / 14.6 | 77% / 0.45 / 44% / 14.1 | 79% / 0.49 / 30% / 26.5 |
| INJ | 86% / 0.51 / 41% / 26.2 | 89% / 0.52 / 39% / 30 | 81% / 0.57 / 21% / 24.9 |
| OP | 86% / 0.48 / 54% / 25.6 | 92% / 0.49 / 55% / 38 | 92% / 0.52 / 29% / 40.5 |
| ARB | 82% / 0.47 / 34% / 19.5 | 79% / 0.49 / 28% / 19.9 | 73% / 0.52 / 19% / 30.1 |
| DOGE | 84% / 0.49 / 69% / 22.1 | 80% / 0.48 / 72% / 20.7 | 65% / 0.5 / 57% / 33.5 |
| TIA | 85% / 0.47 / 47% / 23.2 | 90% / 0.48 / 46% / 25.5 | 92% / 0.53 / 21% / 31.7 |
| APT | 86% / 0.5 / 62% / 14.7 | 87% / 0.51 / 65% / 20.7 | 78% / 0.54 / 59% / 35.7 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
