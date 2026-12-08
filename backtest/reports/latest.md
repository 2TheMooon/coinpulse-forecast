# CoinPulse Strategy Tournament — 2026-12-08

_Generated 2026-12-08T21:14:33.864Z · 14 coins · 300 samples/window · 9.7s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`gbm_t` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 31.4 |
| 2 | Ensemble (GBM-t + bootstraps) | 34.8 |
| 3 | Momentum | 36.6 |
| 4 | EWMA vol, zero drift (t) | 37.8 |
| 5 | GBM (normal) | 41.6 |
| 6 | Block bootstrap | 42.4 |
| 7 | GBM + Student-t | 43.1 |
| 8 | Bootstrap (IID) | 43.6 |
| 9 | GARCH(1,1)-lite | 44.6 |
| 10 | Mean-reversion (OU) | 75.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GBM + Student-t | 51 | **76** | 83 | 0.49 | 53 | 24% | 20.1 |
| 2 | Momentum | 50 | **76** | 84 | 0.47 | 61 | 25% | 20.9 |
| 3 | GBM (normal) | 52 | **77** | 82 | 0.48 | 56 | 25% | 21.5 |
| 4 | Ensemble (GBM-t + bootstraps) | 50 | **75** | 83 | 0.48 | 56 | 24% | 22.8 |
| 5 | EWMA vol, zero drift (t) | 51 | **77** | 83 | 0.47 | 56 | 24% | 23.3 |
| 6 | Shipped engine (forecast.js) _(shipped)_ | 64 | **85** | 89 | 0.49 | 46 | — | 23.5 |
| 7 | Bootstrap (IID) | 51 | **75** | 83 | 0.47 | 51 | 24% | 24.1 |
| 8 | GARCH(1,1)-lite | 50 | **75** | 82 | 0.48 | 51 | 23% | 24.4 |
| 9 | Block bootstrap | 48 | **73** | 83 | 0.47 | 56 | 23% | 26.4 |
| 10 | Mean-reversion (OU) | 44 | **68** | 77 | 0.48 | 50 | 20% | 40.5 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 49 | **75** | 83 | 0.50 | 63 | 36% | 22.1 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.50 | 45 | — | 23.9 |
| 3 | GBM (normal) | 52 | **75** | 82 | 0.52 | 54 | 35% | 25.1 |
| 4 | Bootstrap (IID) | 48 | **73** | 82 | 0.49 | 48 | 34% | 25.2 |
| 5 | EWMA vol, zero drift (t) | 49 | **75** | 83 | 0.49 | 57 | 34% | 25.3 |
| 6 | Ensemble (GBM-t + bootstraps) | 49 | **72** | 82 | 0.50 | 52 | 34% | 25.6 |
| 7 | Block bootstrap | 48 | **72** | 82 | 0.49 | 54 | 35% | 25.7 |
| 8 | GBM + Student-t | 49 | **74** | 82 | 0.52 | 53 | 34% | 27.0 |
| 9 | GARCH(1,1)-lite | 48 | **72** | 82 | 0.51 | 54 | 32% | 27.5 |
| 10 | Mean-reversion (OU) | 36 | **61** | 71 | 0.52 | 54 | 25% | 59.8 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 40 | **72** | 83 | 0.54 | 34 | — | 46.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 33 | **63** | 76 | 0.53 | 39 | 59% | 56.1 |
| 3 | EWMA vol, zero drift (t) | 33 | **61** | 70 | 0.52 | 51 | 49% | 64.8 |
| 4 | Momentum | 32 | **59** | 72 | 0.48 | 58 | 55% | 66.8 |
| 5 | Block bootstrap | 29 | **55** | 66 | 0.52 | 39 | 52% | 75.1 |
| 6 | GBM (normal) | 29 | **56** | 69 | 0.56 | 39 | 50% | 78.4 |
| 7 | Bootstrap (IID) | 27 | **52** | 67 | 0.52 | 36 | 48% | 81.6 |
| 8 | GARCH(1,1)-lite | 26 | **55** | 67 | 0.55 | 42 | 46% | 81.8 |
| 9 | GBM + Student-t | 28 | **54** | 66 | 0.55 | 42 | 49% | 82.2 |
| 10 | Mean-reversion (OU) | 20 | **39** | 48 | 0.56 | 57 | 30% | 125.5 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 81% / 0.48 / 39% / 27.6 | 75% / 0.48 / 37% / 22.4 | 57% / 0.53 / 27% / 67.2 |
| ETH | 82% / 0.47 / 42% / 27.3 | 79% / 0.45 / 37% / 20.7 | 56% / 0.47 / 24% / 64.8 |
| SOL | 80% / 0.46 / 38% / 21.9 | 77% / 0.45 / 39% / 25.1 | 52% / 0.49 / 32% / 68.2 |
| BNB | 81% / 0.5 / 36% / 10.3 | 75% / 0.5 / 38% / 13.8 | 60% / 0.53 / 21% / 65 |
| XRP | 86% / 0.46 / 49% / 36.8 | 83% / 0.45 / 49% / 31.7 | 63% / 0.49 / 44% / 37.7 |
| SUI | 91% / 0.52 / 54% / 27.8 | 80% / 0.53 / 54% / 17.4 | 76% / 0.59 / 38% / 46 |
| AVAX | 88% / 0.51 / 51% / 38.9 | 80% / 0.54 / 39% / 22.5 | 70% / 0.6 / 25% / 56.2 |
| LINK | 85% / 0.52 / 34% / 12.7 | 85% / 0.51 / 38% / 9.2 | 78% / 0.54 / 24% / 32.6 |
| INJ | 86% / 0.51 / 35% / 25.3 | 92% / 0.52 / 39% / 37 | 87% / 0.55 / 40% / 36.9 |
| OP | 86% / 0.49 / 54% / 23.4 | 92% / 0.51 / 51% / 39 | 90% / 0.55 / 37% / 42.1 |
| ARB | 81% / 0.49 / 35% / 17.6 | 76% / 0.51 / 32% / 23.1 | 75% / 0.54 / 24% / 30.5 |
| DOGE | 85% / 0.5 / 68% / 22.3 | 83% / 0.51 / 72% / 26.5 | 67% / 0.54 / 57% / 34 |
| TIA | 86% / 0.48 / 50% / 23.9 | 93% / 0.5 / 46% / 22.9 | 94% / 0.55 / 22% / 34.2 |
| APT | 85% / 0.51 / 62% / 13.4 | 87% / 0.53 / 63% / 24.1 | 78% / 0.57 / 59% / 39.9 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
