# CoinPulse Strategy Tournament — 2026-12-05

_Generated 2026-12-05T17:50:53.177Z · 14 coins · 300 samples/window · 9.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 30.1 |
| 2 | Ensemble (GBM-t + bootstraps) | 31.6 |
| 3 | Momentum | 33.7 |
| 4 | EWMA vol, zero drift (t) | 34.9 |
| 5 | Block bootstrap | 38.4 |
| 6 | GBM (normal) | 38.5 |
| 7 | GBM + Student-t | 39.1 |
| 8 | Bootstrap (IID) | 39.5 |
| 9 | GARCH(1,1)-lite | 41.7 |
| 10 | Mean-reversion (OU) | 67.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **78** | 86 | 0.48 | 60 | 25% | 16.4 |
| 2 | GBM (normal) | 53 | **77** | 84 | 0.49 | 54 | 25% | 18.1 |
| 3 | GBM + Student-t | 54 | **77** | 84 | 0.49 | 53 | 24% | 18.4 |
| 4 | Ensemble (GBM-t + bootstraps) | 53 | **77** | 84 | 0.48 | 55 | 24% | 20.9 |
| 5 | Bootstrap (IID) | 51 | **76** | 83 | 0.48 | 49 | 23% | 21.1 |
| 6 | GARCH(1,1)-lite | 50 | **75** | 83 | 0.49 | 50 | 23% | 21.4 |
| 7 | EWMA vol, zero drift (t) | 54 | **77** | 84 | 0.48 | 56 | 24% | 21.5 |
| 8 | Block bootstrap | 50 | **76** | 83 | 0.47 | 56 | 23% | 22.0 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 63 | **85** | 90 | 0.47 | 51 | — | 25.5 |
| 10 | Mean-reversion (OU) | 46 | **70** | 79 | 0.49 | 49 | 21% | 33.6 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 50 | **75** | 83 | 0.51 | 51 | 34% | 22.2 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 60 | **84** | 90 | 0.50 | 46 | — | 22.9 |
| 3 | Momentum | 49 | **75** | 84 | 0.50 | 60 | 36% | 23.0 |
| 4 | Block bootstrap | 49 | **73** | 82 | 0.49 | 52 | 35% | 24.1 |
| 5 | EWMA vol, zero drift (t) | 50 | **75** | 84 | 0.50 | 56 | 34% | 25.2 |
| 6 | Bootstrap (IID) | 49 | **72** | 81 | 0.50 | 46 | 33% | 25.5 |
| 7 | GBM (normal) | 51 | **75** | 82 | 0.52 | 51 | 35% | 26.3 |
| 8 | GBM + Student-t | 50 | **73** | 82 | 0.52 | 52 | 33% | 26.9 |
| 9 | GARCH(1,1)-lite | 48 | **73** | 83 | 0.52 | 54 | 32% | 28.6 |
| 10 | Mean-reversion (OU) | 39 | **64** | 73 | 0.53 | 56 | 26% | 52.4 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 44 | **75** | 85 | 0.55 | 35 | — | 41.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 38 | **66** | 78 | 0.54 | 39 | 59% | 51.6 |
| 3 | EWMA vol, zero drift (t) | 38 | **62** | 74 | 0.54 | 51 | 49% | 57.9 |
| 4 | Momentum | 34 | **60** | 73 | 0.49 | 56 | 55% | 61.6 |
| 5 | Block bootstrap | 32 | **57** | 70 | 0.53 | 40 | 51% | 69.0 |
| 6 | GBM (normal) | 33 | **58** | 71 | 0.56 | 40 | 50% | 71.2 |
| 7 | Bootstrap (IID) | 30 | **57** | 70 | 0.53 | 40 | 48% | 71.9 |
| 8 | GBM + Student-t | 32 | **58** | 70 | 0.56 | 42 | 49% | 72.1 |
| 9 | GARCH(1,1)-lite | 31 | **57** | 70 | 0.56 | 43 | 46% | 75.1 |
| 10 | Mean-reversion (OU) | 24 | **41** | 52 | 0.58 | 56 | 32% | 117.6 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 86% / 0.48 / 51% / 31.8 | 79% / 0.5 / 39% / 19.5 | 59% / 0.55 / 30% / 60.8 |
| ETH | 85% / 0.45 / 45% / 35.8 | 77% / 0.46 / 38% / 19.8 | 60% / 0.49 / 21% / 51.3 |
| SOL | 81% / 0.44 / 47% / 21.5 | 77% / 0.46 / 42% / 19.1 | 57% / 0.5 / 32% / 51.1 |
| BNB | 84% / 0.49 / 47% / 14.3 | 79% / 0.51 / 37% / 9.1 | 63% / 0.54 / 19% / 50.2 |
| XRP | 86% / 0.43 / 58% / 40.4 | 80% / 0.45 / 59% / 28.4 | 67% / 0.5 / 46% / 31.1 |
| SUI | 85% / 0.5 / 58% / 17.2 | 82% / 0.53 / 56% / 25.5 | 79% / 0.6 / 40% / 44.9 |
| AVAX | 85% / 0.5 / 54% / 26.3 | 82% / 0.54 / 39% / 24.6 | 70% / 0.61 / 25% / 56.3 |
| LINK | 88% / 0.5 / 34% / 22.7 | 83% / 0.51 / 32% / 13.2 | 78% / 0.55 / 24% / 33.1 |
| INJ | 85% / 0.47 / 39% / 21.6 | 94% / 0.51 / 42% / 35.7 | 92% / 0.54 / 46% / 46 |
| OP | 88% / 0.47 / 57% / 31.3 | 92% / 0.5 / 51% / 37.9 | 95% / 0.55 / 32% / 37.3 |
| ARB | 82% / 0.48 / 46% / 24.2 | 79% / 0.52 / 31% / 18.6 | 76% / 0.57 / 24% / 33.4 |
| DOGE | 85% / 0.48 / 70% / 30.9 | 86% / 0.51 / 66% / 18.1 | 71% / 0.55 / 60% / 24.8 |
| TIA | 91% / 0.47 / 49% / 24.7 | 94% / 0.49 / 49% / 29 | 95% / 0.54 / 27% / 34.3 |
| APT | 84% / 0.48 / 61% / 14.4 | 86% / 0.52 / 63% / 22.7 | 79% / 0.57 / 59% / 31 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
