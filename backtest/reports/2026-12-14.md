# CoinPulse Strategy Tournament — 2026-12-14

_Generated 2026-12-14T00:40:34.804Z · 14 coins · 300 samples/window · 9.7s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 32.4 |
| 2 | Ensemble (GBM-t + bootstraps) | 36.7 |
| 3 | Momentum | 37.3 |
| 4 | EWMA vol, zero drift (t) | 41.1 |
| 5 | GBM (normal) | 44.1 |
| 6 | GBM + Student-t | 45.4 |
| 7 | Block bootstrap | 47.0 |
| 8 | Bootstrap (IID) | 48.1 |
| 9 | GARCH(1,1)-lite | 48.4 |
| 10 | Mean-reversion (OU) | 85.5 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **77** | 84 | 0.48 | 62 | 25% | 18.5 |
| 2 | GBM + Student-t | 50 | **76** | 83 | 0.48 | 53 | 24% | 21.6 |
| 3 | GBM (normal) | 53 | **77** | 84 | 0.47 | 55 | 25% | 22.0 |
| 4 | EWMA vol, zero drift (t) | 51 | **76** | 83 | 0.47 | 52 | 25% | 22.1 |
| 5 | Ensemble (GBM-t + bootstraps) | 51 | **76** | 83 | 0.47 | 54 | 24% | 22.6 |
| 6 | GARCH(1,1)-lite | 49 | **75** | 83 | 0.47 | 51 | 24% | 24.1 |
| 7 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 89 | 0.48 | 45 | — | 24.4 |
| 8 | Bootstrap (IID) | 52 | **75** | 83 | 0.46 | 52 | 24% | 26.0 |
| 9 | Block bootstrap | 50 | **74** | 83 | 0.46 | 57 | 24% | 26.4 |
| 10 | Mean-reversion (OU) | 43 | **67** | 75 | 0.48 | 49 | 21% | 43.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **76** | 83 | 0.49 | 63 | 36% | 23.2 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 56 | **82** | 88 | 0.47 | 45 | — | 26.9 |
| 3 | GBM (normal) | 51 | **73** | 82 | 0.49 | 55 | 36% | 27.6 |
| 4 | EWMA vol, zero drift (t) | 48 | **73** | 83 | 0.47 | 59 | 34% | 28.3 |
| 5 | GBM + Student-t | 48 | **72** | 82 | 0.49 | 53 | 34% | 28.8 |
| 6 | Ensemble (GBM-t + bootstraps) | 48 | **71** | 82 | 0.48 | 54 | 35% | 29.3 |
| 7 | Bootstrap (IID) | 48 | **71** | 82 | 0.47 | 49 | 34% | 29.8 |
| 8 | Block bootstrap | 48 | **71** | 81 | 0.47 | 58 | 36% | 31.3 |
| 9 | GARCH(1,1)-lite | 46 | **69** | 81 | 0.49 | 52 | 33% | 33.5 |
| 10 | Mean-reversion (OU) | 31 | **57** | 67 | 0.49 | 48 | 26% | 73.9 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 37 | **71** | 84 | 0.51 | 31 | — | 46.0 |
| 2 | Ensemble (GBM-t + bootstraps) | 31 | **60** | 77 | 0.50 | 39 | 61% | 58.2 |
| 3 | Momentum | 30 | **58** | 71 | 0.48 | 59 | 55% | 70.3 |
| 4 | EWMA vol, zero drift (t) | 29 | **57** | 68 | 0.51 | 50 | 50% | 72.9 |
| 5 | GBM (normal) | 27 | **53** | 66 | 0.52 | 39 | 51% | 82.8 |
| 6 | Block bootstrap | 27 | **51** | 65 | 0.49 | 41 | 53% | 83.2 |
| 7 | GBM + Student-t | 27 | **52** | 64 | 0.52 | 42 | 50% | 85.8 |
| 8 | GARCH(1,1)-lite | 23 | **51** | 66 | 0.51 | 41 | 47% | 87.5 |
| 9 | Bootstrap (IID) | 24 | **49** | 63 | 0.49 | 33 | 49% | 88.6 |
| 10 | Mean-reversion (OU) | 17 | **32** | 42 | 0.53 | 54 | 38% | 139.0 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.46 / 39% / 31.2 | 70% / 0.44 / 39% / 39.6 | 54% / 0.48 / 32% / 73.8 |
| ETH | 82% / 0.44 / 41% / 33.2 | 79% / 0.42 / 38% / 24.9 | 52% / 0.43 / 25% / 80.7 |
| SOL | 80% / 0.45 / 36% / 21.2 | 75% / 0.43 / 38% / 36.9 | 49% / 0.46 / 30% / 79.7 |
| BNB | 80% / 0.47 / 41% / 18.3 | 72% / 0.46 / 39% / 32.7 | 63% / 0.47 / 24% / 47.5 |
| XRP | 85% / 0.45 / 47% / 35.5 | 83% / 0.43 / 52% / 32.7 | 63% / 0.47 / 46% / 44.7 |
| SUI | 91% / 0.48 / 47% / 29.1 | 83% / 0.48 / 46% / 20.5 | 78% / 0.54 / 21% / 43.7 |
| AVAX | 88% / 0.5 / 47% / 35.5 | 80% / 0.51 / 37% / 16.4 | 71% / 0.57 / 21% / 53.9 |
| LINK | 84% / 0.49 / 34% / 10.9 | 79% / 0.46 / 41% / 12.5 | 79% / 0.5 / 29% / 21.9 |
| INJ | 85% / 0.51 / 39% / 24.6 | 90% / 0.52 / 38% / 33.8 | 81% / 0.57 / 22% / 27.5 |
| OP | 86% / 0.48 / 54% / 25.7 | 92% / 0.49 / 55% / 39.3 | 92% / 0.53 / 29% / 40.7 |
| ARB | 82% / 0.47 / 35% / 19 | 79% / 0.49 / 30% / 21.1 | 73% / 0.52 / 21% / 28.7 |
| DOGE | 84% / 0.49 / 66% / 21.5 | 82% / 0.49 / 70% / 20.7 | 65% / 0.51 / 56% / 31.6 |
| TIA | 85% / 0.47 / 47% / 21.9 | 90% / 0.48 / 46% / 26.1 | 92% / 0.53 / 21% / 32.5 |
| APT | 86% / 0.51 / 61% / 14.1 | 87% / 0.52 / 63% / 20 | 78% / 0.55 / 59% / 36.5 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
