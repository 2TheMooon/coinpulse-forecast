# CoinPulse Strategy Tournament — 2026-12-11

_Generated 2026-12-11T02:26:43.094Z · 14 coins · 300 samples/window · 8.7s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`gbm_t` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 32.0 |
| 2 | Ensemble (GBM-t + bootstraps) | 34.1 |
| 3 | Momentum | 37.0 |
| 4 | EWMA vol, zero drift (t) | 39.7 |
| 5 | GBM (normal) | 43.7 |
| 6 | GBM + Student-t | 44.1 |
| 7 | Block bootstrap | 44.2 |
| 8 | Bootstrap (IID) | 44.5 |
| 9 | GARCH(1,1)-lite | 46.1 |
| 10 | Mean-reversion (OU) | 80.4 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GBM + Student-t | 51 | **76** | 83 | 0.48 | 50 | 24% | 20.4 |
| 2 | GBM (normal) | 52 | **77** | 83 | 0.47 | 53 | 25% | 20.8 |
| 3 | Momentum | 51 | **76** | 84 | 0.47 | 62 | 25% | 21.2 |
| 4 | Ensemble (GBM-t + bootstraps) | 52 | **76** | 83 | 0.47 | 58 | 24% | 22.2 |
| 5 | EWMA vol, zero drift (t) | 52 | **76** | 83 | 0.47 | 45 | 24% | 23.3 |
| 6 | GARCH(1,1)-lite | 49 | **74** | 82 | 0.47 | 50 | 23% | 24.1 |
| 7 | Bootstrap (IID) | 50 | **75** | 82 | 0.47 | 52 | 24% | 24.9 |
| 8 | Shipped engine (forecast.js) _(shipped)_ | 61 | **84** | 89 | 0.46 | 53 | — | 26.0 |
| 9 | Block bootstrap | 49 | **74** | 83 | 0.46 | 56 | 24% | 26.0 |
| 10 | Mean-reversion (OU) | 43 | **67** | 76 | 0.48 | 49 | 20% | 43.7 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 50 | **75** | 84 | 0.49 | 63 | 36% | 22.5 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 58 | **82** | 89 | 0.48 | 48 | — | 23.6 |
| 3 | Ensemble (GBM-t + bootstraps) | 50 | **73** | 82 | 0.49 | 55 | 34% | 26.3 |
| 4 | EWMA vol, zero drift (t) | 49 | **74** | 83 | 0.48 | 57 | 34% | 26.7 |
| 5 | Bootstrap (IID) | 48 | **72** | 83 | 0.48 | 51 | 33% | 26.9 |
| 6 | Block bootstrap | 48 | **72** | 82 | 0.48 | 55 | 35% | 28.1 |
| 7 | GBM + Student-t | 48 | **72** | 81 | 0.50 | 51 | 34% | 28.1 |
| 8 | GBM (normal) | 51 | **74** | 82 | 0.50 | 53 | 35% | 28.4 |
| 9 | GARCH(1,1)-lite | 47 | **72** | 82 | 0.50 | 54 | 33% | 28.4 |
| 10 | Mean-reversion (OU) | 33 | **59** | 70 | 0.50 | 52 | 25% | 67.1 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 40 | **72** | 83 | 0.53 | 33 | — | 46.3 |
| 2 | Ensemble (GBM-t + bootstraps) | 35 | **63** | 79 | 0.52 | 41 | 60% | 53.8 |
| 3 | Momentum | 32 | **58** | 73 | 0.47 | 58 | 55% | 67.2 |
| 4 | EWMA vol, zero drift (t) | 33 | **57** | 70 | 0.52 | 51 | 49% | 68.9 |
| 5 | Block bootstrap | 28 | **52** | 67 | 0.51 | 42 | 53% | 78.5 |
| 6 | Bootstrap (IID) | 26 | **51** | 67 | 0.50 | 36 | 49% | 81.9 |
| 7 | GBM (normal) | 29 | **53** | 67 | 0.54 | 41 | 50% | 81.9 |
| 8 | GBM + Student-t | 29 | **52** | 65 | 0.54 | 42 | 49% | 83.7 |
| 9 | GARCH(1,1)-lite | 26 | **51** | 66 | 0.53 | 42 | 46% | 85.7 |
| 10 | Mean-reversion (OU) | 19 | **36** | 46 | 0.55 | 57 | 35% | 130.5 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.45 / 53% / 35.7 | 75% / 0.46 / 42% / 30.3 | 56% / 0.51 / 37% / 63.9 |
| ETH | 84% / 0.42 / 47% / 36.1 | 77% / 0.43 / 42% / 27.1 | 54% / 0.45 / 22% / 70.2 |
| SOL | 77% / 0.42 / 49% / 25.7 | 76% / 0.44 / 45% / 26.6 | 52% / 0.47 / 30% / 66.9 |
| BNB | 80% / 0.47 / 49% / 15.8 | 73% / 0.49 / 38% / 18.8 | 57% / 0.51 / 19% / 61.9 |
| XRP | 84% / 0.42 / 58% / 40 | 80% / 0.43 / 56% / 29.8 | 65% / 0.48 / 44% / 40.7 |
| SUI | 85% / 0.47 / 58% / 20.8 | 80% / 0.5 / 55% / 17.3 | 81% / 0.57 / 29% / 42 |
| AVAX | 85% / 0.49 / 55% / 26 | 82% / 0.53 / 41% / 17.5 | 68% / 0.59 / 25% / 57.7 |
| LINK | 85% / 0.47 / 38% / 22.1 | 83% / 0.48 / 39% / 15.7 | 78% / 0.51 / 27% / 27.6 |
| INJ | 84% / 0.47 / 42% / 17.5 | 92% / 0.52 / 44% / 32.6 | 90% / 0.56 / 37% / 40.3 |
| OP | 88% / 0.47 / 58% / 30 | 92% / 0.5 / 51% / 37.8 | 95% / 0.54 / 32% / 42.6 |
| ARB | 85% / 0.45 / 47% / 31.7 | 82% / 0.5 / 32% / 15.9 | 73% / 0.53 / 24% / 33.3 |
| DOGE | 81% / 0.47 / 72% / 29.1 | 86% / 0.49 / 68% / 18 | 68% / 0.52 / 60% / 27.5 |
| TIA | 86% / 0.46 / 53% / 18.2 | 90% / 0.5 / 52% / 22.9 | 94% / 0.56 / 22% / 35.7 |
| APT | 84% / 0.48 / 62% / 14.7 | 86% / 0.53 / 65% / 20.2 | 78% / 0.56 / 59% / 38 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
