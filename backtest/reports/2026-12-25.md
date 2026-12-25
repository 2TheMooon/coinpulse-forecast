# CoinPulse Strategy Tournament — 2026-12-25

_Generated 2026-12-25T16:22:43.203Z · 14 coins · 300 samples/window · 10.9s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 37.2 |
| 2 | Momentum | 38.4 |
| 3 | EWMA vol, zero drift (t) | 47.0 |
| 4 | GBM (normal) | 51.3 |
| 5 | Ensemble (GBM-t + bootstraps) | 53.4 |
| 6 | GBM + Student-t | 54.4 |
| 7 | GARCH(1,1)-lite | 59.7 |
| 8 | Bootstrap (IID) | 69.6 |
| 9 | Block bootstrap | 71.5 |
| 10 | Mean-reversion (OU) | 108.1 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **76** | 86 | 0.47 | 60 | 26% | 18.9 |
| 2 | EWMA vol, zero drift (t) | 54 | **78** | 85 | 0.45 | 54 | 25% | 24.9 |
| 3 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.44 | 42 | — | 26.6 |
| 4 | GBM (normal) | 52 | **78** | 85 | 0.44 | 47 | 26% | 27.0 |
| 5 | GBM + Student-t | 52 | **78** | 84 | 0.44 | 48 | 25% | 28.9 |
| 6 | GARCH(1,1)-lite | 47 | **75** | 83 | 0.43 | 42 | 24% | 31.4 |
| 7 | Ensemble (GBM-t + bootstraps) | 46 | **74** | 83 | 0.43 | 52 | 24% | 32.7 |
| 8 | Bootstrap (IID) | 44 | **73** | 82 | 0.43 | 48 | 23% | 37.4 |
| 9 | Block bootstrap | 42 | **70** | 80 | 0.43 | 57 | 23% | 41.1 |
| 10 | Mean-reversion (OU) | 37 | **62** | 72 | 0.44 | 44 | 20% | 64.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 46 | **72** | 82 | 0.48 | 63 | 37% | 30.6 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 54 | **82** | 89 | 0.44 | 41 | — | 32.8 |
| 3 | EWMA vol, zero drift (t) | 43 | **70** | 81 | 0.45 | 62 | 36% | 39.7 |
| 4 | GBM (normal) | 43 | **71** | 81 | 0.44 | 50 | 38% | 41.3 |
| 5 | GBM + Student-t | 41 | **68** | 80 | 0.44 | 52 | 36% | 46.7 |
| 6 | GARCH(1,1)-lite | 38 | **67** | 80 | 0.43 | 53 | 34% | 52.0 |
| 7 | Ensemble (GBM-t + bootstraps) | 39 | **66** | 78 | 0.43 | 51 | 34% | 54.0 |
| 8 | Bootstrap (IID) | 37 | **64** | 76 | 0.42 | 44 | 33% | 61.1 |
| 9 | Block bootstrap | 37 | **63** | 74 | 0.43 | 59 | 34% | 61.8 |
| 10 | Mean-reversion (OU) | 21 | **48** | 60 | 0.44 | 40 | 26% | 106.0 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **74** | 87 | 0.45 | 37 | — | 52.1 |
| 2 | Momentum | 33 | **59** | 73 | 0.49 | 64 | 55% | 65.9 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **57** | 74 | 0.45 | 46 | 61% | 73.6 |
| 4 | EWMA vol, zero drift (t) | 30 | **56** | 69 | 0.48 | 54 | 52% | 76.3 |
| 5 | GBM (normal) | 28 | **52** | 68 | 0.46 | 43 | 54% | 85.6 |
| 6 | GBM + Student-t | 27 | **52** | 67 | 0.46 | 45 | 53% | 87.6 |
| 7 | GARCH(1,1)-lite | 23 | **48** | 66 | 0.45 | 43 | 48% | 95.7 |
| 8 | Bootstrap (IID) | 21 | **45** | 58 | 0.43 | 38 | 49% | 110.3 |
| 9 | Block bootstrap | 24 | **44** | 55 | 0.44 | 45 | 50% | 111.6 |
| 10 | Mean-reversion (OU) | 13 | **27** | 38 | 0.47 | 42 | 112% | 154.0 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.4 / 46% / 33.2 | 70% / 0.38 / 44% / 49.9 | 48% / 0.38 / 52% / 100.3 |
| ETH | 82% / 0.38 / 34% / 35.9 | 73% / 0.37 / 37% / 45 | 59% / 0.35 / 40% / 84.5 |
| SOL | 77% / 0.4 / 41% / 31.4 | 66% / 0.39 / 38% / 52.8 | 51% / 0.38 / 44% / 93.2 |
| BNB | 80% / 0.46 / 47% / 22 | 70% / 0.44 / 48% / 34 | 52% / 0.41 / 37% / 83.9 |
| XRP | 84% / 0.4 / 46% / 40.3 | 79% / 0.39 / 41% / 35.9 | 60% / 0.41 / 30% / 64 |
| SUI | 84% / 0.45 / 35% / 20.4 | 86% / 0.46 / 38% / 26 | 90% / 0.49 / 24% / 34.7 |
| AVAX | 85% / 0.46 / 35% / 26.6 | 82% / 0.47 / 34% / 18.8 | 86% / 0.49 / 32% / 34.1 |
| LINK | 82% / 0.44 / 38% / 17.6 | 85% / 0.43 / 35% / 25.2 | 83% / 0.42 / 44% / 37.8 |
| INJ | 82% / 0.47 / 41% / 22.1 | 92% / 0.5 / 42% / 27.9 | 90% / 0.53 / 27% / 30.2 |
| OP | 88% / 0.46 / 38% / 24.1 | 94% / 0.47 / 34% / 47.2 | 100% / 0.48 / 29% / 37.3 |
| ARB | 85% / 0.45 / 41% / 29.7 | 83% / 0.47 / 32% / 13.1 | 75% / 0.49 / 30% / 25.3 |
| DOGE | 81% / 0.45 / 51% / 26.6 | 82% / 0.45 / 54% / 19.8 | 65% / 0.44 / 51% / 37.5 |
| TIA | 86% / 0.45 / 39% / 22.5 | 94% / 0.46 / 39% / 31.2 | 98% / 0.48 / 46% / 42.7 |
| APT | 81% / 0.45 / 51% / 20.1 | 89% / 0.46 / 54% / 32.9 | 81% / 0.46 / 33% / 23.7 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
