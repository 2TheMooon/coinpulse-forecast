# CoinPulse Strategy Tournament — 2026-12-27

_Generated 2026-12-27T15:57:43.228Z · 14 coins · 300 samples/window · 9.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36.7 |
| 2 | Momentum | 36.8 |
| 3 | EWMA vol, zero drift (t) | 42.0 |
| 4 | Ensemble (GBM-t + bootstraps) | 45.2 |
| 5 | GBM (normal) | 46.6 |
| 6 | GBM + Student-t | 47.7 |
| 7 | GARCH(1,1)-lite | 53.9 |
| 8 | Bootstrap (IID) | 62.8 |
| 9 | Block bootstrap | 62.8 |
| 10 | Mean-reversion (OU) | 102.6 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **80** | 88 | 0.51 | 57 | 26% | 15.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 49 | **79** | 87 | 0.47 | 49 | 24% | 18.0 |
| 3 | EWMA vol, zero drift (t) | 56 | **80** | 87 | 0.48 | 55 | 26% | 18.6 |
| 4 | GBM + Student-t | 53 | **80** | 86 | 0.47 | 49 | 26% | 19.2 |
| 5 | GBM (normal) | 55 | **81** | 87 | 0.47 | 46 | 27% | 21.0 |
| 6 | GARCH(1,1)-lite | 50 | **77** | 85 | 0.46 | 37 | 24% | 22.0 |
| 7 | Block bootstrap | 46 | **74** | 85 | 0.47 | 56 | 23% | 23.5 |
| 8 | Bootstrap (IID) | 46 | **76** | 85 | 0.46 | 48 | 23% | 25.0 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 57 | **83** | 89 | 0.44 | 42 | — | 26.1 |
| 10 | Mean-reversion (OU) | 42 | **65** | 74 | 0.47 | 46 | 21% | 52.2 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 47 | **75** | 85 | 0.50 | 61 | 37% | 30.9 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 54 | **82** | 89 | 0.44 | 40 | — | 31.9 |
| 3 | EWMA vol, zero drift (t) | 47 | **73** | 82 | 0.46 | 59 | 36% | 33.1 |
| 4 | GBM (normal) | 47 | **74** | 82 | 0.45 | 47 | 38% | 36.1 |
| 5 | GBM + Student-t | 46 | **72** | 80 | 0.45 | 49 | 36% | 39.6 |
| 6 | GARCH(1,1)-lite | 41 | **69** | 82 | 0.45 | 49 | 34% | 43.0 |
| 7 | Ensemble (GBM-t + bootstraps) | 40 | **69** | 81 | 0.44 | 47 | 34% | 45.5 |
| 8 | Bootstrap (IID) | 37 | **67** | 80 | 0.43 | 44 | 32% | 50.7 |
| 9 | Block bootstrap | 40 | **66** | 76 | 0.44 | 60 | 34% | 53.5 |
| 10 | Mean-reversion (OU) | 26 | **48** | 59 | 0.46 | 41 | 29% | 100.8 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 39 | **75** | 86 | 0.44 | 37 | — | 52.3 |
| 2 | Momentum | 35 | **60** | 74 | 0.49 | 65 | 55% | 63.8 |
| 3 | Ensemble (GBM-t + bootstraps) | 30 | **58** | 74 | 0.44 | 44 | 61% | 72.0 |
| 4 | EWMA vol, zero drift (t) | 30 | **56** | 71 | 0.47 | 58 | 52% | 74.2 |
| 5 | GBM (normal) | 28 | **54** | 69 | 0.45 | 44 | 54% | 82.8 |
| 6 | GBM + Student-t | 28 | **53** | 68 | 0.45 | 45 | 53% | 84.4 |
| 7 | GARCH(1,1)-lite | 23 | **49** | 65 | 0.44 | 43 | 48% | 96.7 |
| 8 | Block bootstrap | 24 | **44** | 57 | 0.42 | 44 | 51% | 111.5 |
| 9 | Bootstrap (IID) | 22 | **44** | 58 | 0.42 | 38 | 48% | 112.7 |
| 10 | Mean-reversion (OU) | 14 | **27** | 37 | 0.46 | 41 | 123% | 154.8 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.41 / 41% / 31 | 70% / 0.39 / 37% / 46.8 | 51% / 0.38 / 46% / 101.2 |
| ETH | 82% / 0.39 / 36% / 36.5 | 73% / 0.37 / 39% / 42.6 | 59% / 0.35 / 40% / 82.1 |
| SOL | 77% / 0.4 / 42% / 27.7 | 65% / 0.39 / 38% / 52.7 | 51% / 0.38 / 43% / 98.7 |
| BNB | 80% / 0.46 / 47% / 23.1 | 70% / 0.44 / 48% / 33.6 | 56% / 0.4 / 38% / 80.5 |
| XRP | 84% / 0.4 / 45% / 39.9 | 79% / 0.4 / 39% / 35.1 | 62% / 0.41 / 32% / 64.3 |
| SUI | 84% / 0.45 / 35% / 20.2 | 86% / 0.46 / 38% / 25.2 | 90% / 0.48 / 25% / 34.2 |
| AVAX | 85% / 0.45 / 36% / 26 | 82% / 0.47 / 34% / 18.9 | 86% / 0.48 / 33% / 33.8 |
| LINK | 82% / 0.44 / 38% / 17.3 | 83% / 0.43 / 35% / 22.9 | 84% / 0.41 / 43% / 38.2 |
| INJ | 82% / 0.47 / 39% / 19.6 | 92% / 0.5 / 44% / 25.3 | 87% / 0.52 / 30% / 24.5 |
| OP | 88% / 0.47 / 36% / 24.8 | 94% / 0.48 / 32% / 46.6 | 100% / 0.48 / 30% / 35.4 |
| ARB | 85% / 0.45 / 45% / 29 | 82% / 0.48 / 35% / 11.7 | 73% / 0.49 / 24% / 27.4 |
| DOGE | 81% / 0.45 / 54% / 26.4 | 83% / 0.45 / 52% / 22.2 | 65% / 0.44 / 51% / 38.9 |
| TIA | 86% / 0.45 / 42% / 21.1 | 94% / 0.46 / 41% / 30.9 | 98% / 0.47 / 46% / 47.4 |
| APT | 78% / 0.45 / 47% / 22.7 | 89% / 0.46 / 51% / 31.9 | 81% / 0.46 / 37% / 25.2 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
