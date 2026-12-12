# CoinPulse Strategy Tournament — 2026-12-12

_Generated 2026-12-12T02:18:16.250Z · 14 coins · 300 samples/window · 8.7s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 32.0 |
| 2 | Ensemble (GBM-t + bootstraps) | 34.1 |
| 3 | Momentum | 37.2 |
| 4 | EWMA vol, zero drift (t) | 41.0 |
| 5 | Block bootstrap | 42.3 |
| 6 | GBM (normal) | 43.0 |
| 7 | GBM + Student-t | 43.6 |
| 8 | GARCH(1,1)-lite | 44.7 |
| 9 | Bootstrap (IID) | 45.8 |
| 10 | Mean-reversion (OU) | 78.5 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 53 | **81** | 88 | 0.48 | 61 | 25% | 16.0 |
| 2 | Ensemble (GBM-t + bootstraps) | 54 | **80** | 87 | 0.47 | 57 | 24% | 16.4 |
| 3 | GBM + Student-t | 55 | **80** | 87 | 0.48 | 53 | 24% | 16.9 |
| 4 | Block bootstrap | 51 | **78** | 86 | 0.46 | 58 | 24% | 18.0 |
| 5 | GARCH(1,1)-lite | 51 | **79** | 86 | 0.47 | 51 | 23% | 18.1 |
| 6 | GBM (normal) | 56 | **81** | 87 | 0.47 | 54 | 25% | 19.1 |
| 7 | Bootstrap (IID) | 54 | **80** | 86 | 0.46 | 54 | 24% | 20.0 |
| 8 | EWMA vol, zero drift (t) | 55 | **81** | 87 | 0.47 | 53 | 24% | 20.6 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 89 | 0.48 | 46 | — | 23.2 |
| 10 | Mean-reversion (OU) | 48 | **72** | 79 | 0.48 | 52 | 21% | 33.1 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 52 | **79** | 86 | 0.48 | 63 | 36% | 24.8 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 56 | **82** | 88 | 0.48 | 46 | — | 25.1 |
| 3 | GBM (normal) | 51 | **77** | 83 | 0.48 | 54 | 36% | 26.1 |
| 4 | Ensemble (GBM-t + bootstraps) | 48 | **74** | 85 | 0.46 | 57 | 35% | 26.5 |
| 5 | GBM + Student-t | 48 | **76** | 82 | 0.47 | 54 | 34% | 27.4 |
| 6 | GARCH(1,1)-lite | 47 | **74** | 84 | 0.47 | 54 | 33% | 28.0 |
| 7 | Block bootstrap | 48 | **73** | 83 | 0.45 | 59 | 35% | 28.9 |
| 8 | EWMA vol, zero drift (t) | 48 | **76** | 84 | 0.46 | 59 | 34% | 29.4 |
| 9 | Bootstrap (IID) | 48 | **73** | 84 | 0.46 | 49 | 34% | 30.2 |
| 10 | Mean-reversion (OU) | 32 | **58** | 69 | 0.48 | 51 | 26% | 68.7 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 37 | **70** | 82 | 0.52 | 33 | — | 47.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 31 | **61** | 77 | 0.51 | 39 | 61% | 59.4 |
| 3 | Momentum | 30 | **58** | 71 | 0.47 | 59 | 55% | 70.9 |
| 4 | EWMA vol, zero drift (t) | 30 | **57** | 68 | 0.51 | 51 | 49% | 73.0 |
| 5 | Block bootstrap | 28 | **51** | 66 | 0.50 | 41 | 53% | 80.0 |
| 6 | GBM (normal) | 27 | **53** | 65 | 0.53 | 40 | 50% | 83.7 |
| 7 | GBM + Student-t | 27 | **52** | 64 | 0.53 | 41 | 49% | 86.3 |
| 8 | Bootstrap (IID) | 25 | **49** | 63 | 0.50 | 34 | 49% | 87.2 |
| 9 | GARCH(1,1)-lite | 24 | **51** | 65 | 0.52 | 42 | 47% | 88.1 |
| 10 | Mean-reversion (OU) | 18 | **34** | 45 | 0.54 | 56 | 33% | 133.6 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.46 / 41% / 30.4 | 72% / 0.45 / 39% / 35.7 | 54% / 0.5 / 32% / 69.7 |
| ETH | 82% / 0.45 / 42% / 31.3 | 79% / 0.43 / 38% / 23.2 | 52% / 0.44 / 25% / 79.2 |
| SOL | 80% / 0.46 / 36% / 20.8 | 76% / 0.44 / 38% / 32.8 | 49% / 0.47 / 30% / 78.6 |
| BNB | 80% / 0.49 / 39% / 9.8 | 72% / 0.48 / 39% / 18.8 | 57% / 0.5 / 22% / 62.9 |
| XRP | 85% / 0.45 / 49% / 36.2 | 83% / 0.43 / 51% / 33.5 | 60% / 0.47 / 46% / 51.3 |
| SUI | 91% / 0.49 / 50% / 27 | 82% / 0.5 / 51% / 16.2 | 79% / 0.56 / 25% / 42.1 |
| AVAX | 88% / 0.5 / 50% / 36 | 80% / 0.52 / 38% / 18.4 | 70% / 0.58 / 24% / 58.1 |
| LINK | 84% / 0.5 / 35% / 7.9 | 80% / 0.47 / 44% / 9.1 | 79% / 0.51 / 27% / 23.3 |
| INJ | 86% / 0.5 / 35% / 23.5 | 93% / 0.51 / 39% / 33.4 | 84% / 0.54 / 35% / 28.6 |
| OP | 86% / 0.49 / 53% / 25.1 | 92% / 0.5 / 52% / 38.3 | 90% / 0.53 / 29% / 40.5 |
| ARB | 82% / 0.47 / 38% / 20.8 | 77% / 0.49 / 31% / 21.6 | 73% / 0.53 / 22% / 29.8 |
| DOGE | 84% / 0.49 / 68% / 21.1 | 82% / 0.49 / 72% / 20.6 | 65% / 0.52 / 57% / 32.8 |
| TIA | 85% / 0.48 / 51% / 22.4 | 93% / 0.49 / 48% / 26.9 | 90% / 0.54 / 22% / 34.6 |
| APT | 85% / 0.51 / 61% / 13.3 | 87% / 0.52 / 63% / 22.5 | 78% / 0.55 / 59% / 37.9 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
