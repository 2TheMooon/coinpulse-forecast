# CoinPulse Strategy Tournament — 2026-12-04

_Generated 2026-12-04T17:48:52.627Z · 14 coins · 300 samples/window · 11.6s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`gbm_t` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 31.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 32.0 |
| 3 | Momentum | 36.1 |
| 4 | EWMA vol, zero drift (t) | 36.2 |
| 5 | GBM + Student-t | 39.0 |
| 6 | GBM (normal) | 39.4 |
| 7 | Block bootstrap | 39.5 |
| 8 | GARCH(1,1)-lite | 40.4 |
| 9 | Bootstrap (IID) | 41.3 |
| 10 | Mean-reversion (OU) | 64.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GBM + Student-t | 56 | **81** | 88 | 0.48 | 58 | 24% | 18.5 |
| 2 | GARCH(1,1)-lite | 54 | **79** | 88 | 0.47 | 54 | 23% | 18.9 |
| 3 | GBM (normal) | 58 | **82** | 88 | 0.47 | 56 | 25% | 20.2 |
| 4 | Momentum | 52 | **80** | 89 | 0.47 | 59 | 25% | 20.7 |
| 5 | Ensemble (GBM-t + bootstraps) | 56 | **81** | 88 | 0.47 | 57 | 24% | 20.7 |
| 6 | Bootstrap (IID) | 53 | **79** | 87 | 0.46 | 53 | 23% | 23.2 |
| 7 | Block bootstrap | 52 | **80** | 87 | 0.45 | 59 | 23% | 23.3 |
| 8 | EWMA vol, zero drift (t) | 57 | **81** | 88 | 0.46 | 64 | 24% | 23.6 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 66 | **86** | 91 | 0.50 | 45 | — | 27.3 |
| 10 | Mean-reversion (OU) | 50 | **74** | 82 | 0.47 | 54 | 21% | 28.9 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 46 | **74** | 84 | 0.49 | 52 | 34% | 23.1 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 60 | **83** | 89 | 0.50 | 45 | — | 25.0 |
| 3 | GBM (normal) | 49 | **75** | 84 | 0.51 | 51 | 35% | 25.5 |
| 4 | EWMA vol, zero drift (t) | 48 | **75** | 84 | 0.48 | 56 | 34% | 26.1 |
| 5 | GARCH(1,1)-lite | 45 | **72** | 83 | 0.50 | 55 | 32% | 26.4 |
| 6 | GBM + Student-t | 47 | **73** | 83 | 0.51 | 53 | 34% | 26.9 |
| 7 | Momentum | 47 | **73** | 84 | 0.47 | 58 | 36% | 27.0 |
| 8 | Block bootstrap | 45 | **73** | 82 | 0.48 | 52 | 35% | 27.1 |
| 9 | Bootstrap (IID) | 45 | **73** | 83 | 0.48 | 49 | 33% | 27.4 |
| 10 | Mean-reversion (OU) | 39 | **64** | 74 | 0.51 | 56 | 26% | 49.7 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 44 | **74** | 84 | 0.55 | 33 | — | 43.0 |
| 2 | Ensemble (GBM-t + bootstraps) | 37 | **66** | 77 | 0.54 | 38 | 59% | 52.1 |
| 3 | EWMA vol, zero drift (t) | 36 | **64** | 73 | 0.54 | 52 | 49% | 59.1 |
| 4 | Momentum | 34 | **61** | 74 | 0.49 | 56 | 55% | 60.7 |
| 5 | Block bootstrap | 32 | **58** | 69 | 0.53 | 40 | 51% | 68.0 |
| 6 | GBM + Student-t | 32 | **60** | 70 | 0.56 | 42 | 48% | 71.7 |
| 7 | GBM (normal) | 32 | **59** | 69 | 0.57 | 38 | 49% | 72.5 |
| 8 | Bootstrap (IID) | 30 | **56** | 68 | 0.53 | 35 | 48% | 73.3 |
| 9 | GARCH(1,1)-lite | 29 | **57** | 70 | 0.56 | 41 | 46% | 75.8 |
| 10 | Mean-reversion (OU) | 23 | **43** | 53 | 0.57 | 56 | 30% | 116.1 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 84% / 0.5 / 38% / 25.3 | 79% / 0.5 / 35% / 14.6 | 60% / 0.55 / 25% / 62 |
| ETH | 85% / 0.48 / 39% / 31 | 79% / 0.47 / 34% / 20.1 | 59% / 0.49 / 24% / 51.2 |
| SOL | 82% / 0.47 / 38% / 23.1 | 77% / 0.46 / 39% / 20.4 | 56% / 0.5 / 35% / 59 |
| BNB | 84% / 0.51 / 36% / 18 | 79% / 0.51 / 39% / 22 | 63% / 0.54 / 22% / 51.4 |
| XRP | 89% / 0.47 / 47% / 43.2 | 83% / 0.46 / 51% / 32.9 | 65% / 0.5 / 43% / 33.5 |
| SUI | 91% / 0.52 / 54% / 31.5 | 80% / 0.53 / 54% / 16.9 | 79% / 0.6 / 38% / 42.3 |
| AVAX | 91% / 0.51 / 51% / 43.4 | 80% / 0.54 / 39% / 25.4 | 71% / 0.61 / 25% / 53.8 |
| LINK | 88% / 0.53 / 35% / 21.7 | 85% / 0.52 / 37% / 15 | 81% / 0.55 / 25% / 31.2 |
| INJ | 86% / 0.51 / 36% / 28.7 | 93% / 0.52 / 38% / 39.7 | 90% / 0.55 / 38% / 43.2 |
| OP | 86% / 0.49 / 53% / 26.6 | 92% / 0.5 / 52% / 38.2 | 90% / 0.54 / 32% / 36.4 |
| ARB | 78% / 0.51 / 31% / 18.1 | 75% / 0.53 / 32% / 25.7 | 76% / 0.57 / 22% / 34.1 |
| DOGE | 88% / 0.51 / 68% / 34.3 | 83% / 0.51 / 70% / 26 | 68% / 0.55 / 57% / 31.5 |
| TIA | 89% / 0.49 / 42% / 22.2 | 94% / 0.49 / 39% / 30.4 | 97% / 0.53 / 19% / 40.2 |
| APT | 86% / 0.51 / 62% / 15.7 | 87% / 0.52 / 63% / 22.4 | 79% / 0.57 / 59% / 31.9 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
