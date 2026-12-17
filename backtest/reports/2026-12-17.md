# CoinPulse Strategy Tournament — 2026-12-17

_Generated 2026-12-17T15:41:14.004Z · 14 coins · 300 samples/window · 11.2s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 33.5 |
| 2 | Momentum | 34.4 |
| 3 | Ensemble (GBM-t + bootstraps) | 39.4 |
| 4 | EWMA vol, zero drift (t) | 41.8 |
| 5 | GBM (normal) | 46.1 |
| 6 | GBM + Student-t | 47.1 |
| 7 | GARCH(1,1)-lite | 50.3 |
| 8 | Block bootstrap | 51.3 |
| 9 | Bootstrap (IID) | 51.7 |
| 10 | Mean-reversion (OU) | 96.3 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **79** | 84 | 0.48 | 63 | 26% | 16.6 |
| 2 | GBM + Student-t | 53 | **77** | 83 | 0.47 | 55 | 25% | 20.8 |
| 3 | EWMA vol, zero drift (t) | 54 | **77** | 83 | 0.46 | 58 | 25% | 21.7 |
| 4 | GBM (normal) | 56 | **78** | 84 | 0.47 | 56 | 26% | 23.1 |
| 5 | Ensemble (GBM-t + bootstraps) | 50 | **76** | 83 | 0.46 | 53 | 25% | 24.1 |
| 6 | GARCH(1,1)-lite | 51 | **76** | 83 | 0.46 | 53 | 24% | 25.2 |
| 7 | Bootstrap (IID) | 52 | **75** | 82 | 0.46 | 50 | 24% | 26.5 |
| 8 | Shipped engine (forecast.js) _(shipped)_ | 61 | **84** | 89 | 0.45 | 51 | — | 27.7 |
| 9 | Block bootstrap | 48 | **74** | 82 | 0.45 | 57 | 24% | 27.9 |
| 10 | Mean-reversion (OU) | 40 | **63** | 73 | 0.47 | 51 | 20% | 53.9 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 50 | **75** | 83 | 0.49 | 65 | 37% | 26.0 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 55 | **82** | 89 | 0.47 | 47 | — | 26.2 |
| 3 | GBM (normal) | 49 | **73** | 81 | 0.48 | 51 | 36% | 31.6 |
| 4 | EWMA vol, zero drift (t) | 46 | **72** | 82 | 0.47 | 55 | 35% | 32.0 |
| 5 | Ensemble (GBM-t + bootstraps) | 46 | **71** | 81 | 0.47 | 51 | 35% | 32.9 |
| 6 | GBM + Student-t | 45 | **70** | 80 | 0.48 | 51 | 35% | 34.5 |
| 7 | GARCH(1,1)-lite | 43 | **69** | 80 | 0.48 | 53 | 33% | 36.2 |
| 8 | Bootstrap (IID) | 43 | **70** | 80 | 0.46 | 48 | 34% | 36.4 |
| 9 | Block bootstrap | 44 | **69** | 79 | 0.46 | 52 | 36% | 39.1 |
| 10 | Mean-reversion (OU) | 27 | **51** | 62 | 0.48 | 48 | 25% | 91.2 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **73** | 85 | 0.50 | 30 | — | 46.6 |
| 2 | Momentum | 34 | **60** | 75 | 0.48 | 61 | 56% | 60.5 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **62** | 77 | 0.50 | 39 | 62% | 61.2 |
| 4 | EWMA vol, zero drift (t) | 31 | **56** | 69 | 0.50 | 52 | 52% | 71.8 |
| 5 | GBM (normal) | 27 | **52** | 67 | 0.51 | 42 | 52% | 83.6 |
| 6 | GBM + Student-t | 27 | **52** | 65 | 0.51 | 42 | 51% | 86.0 |
| 7 | Block bootstrap | 25 | **49** | 66 | 0.49 | 42 | 53% | 87.0 |
| 8 | GARCH(1,1)-lite | 23 | **50** | 66 | 0.50 | 40 | 48% | 89.4 |
| 9 | Bootstrap (IID) | 22 | **48** | 64 | 0.48 | 34 | 50% | 92.0 |
| 10 | Mean-reversion (OU) | 16 | **29** | 40 | 0.53 | 52 | 52% | 143.7 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.42 / 50% / 35.9 | 72% / 0.41 / 39% / 40.2 | 51% / 0.45 / 33% / 78.8 |
| ETH | 84% / 0.41 / 49% / 36.3 | 77% / 0.4 / 45% / 30.1 | 57% / 0.41 / 24% / 72.6 |
| SOL | 77% / 0.42 / 47% / 27.4 | 72% / 0.42 / 44% / 39.6 | 54% / 0.44 / 29% / 77.8 |
| BNB | 80% / 0.48 / 47% / 14.4 | 70% / 0.48 / 39% / 25.7 | 56% / 0.49 / 24% / 70.3 |
| XRP | 84% / 0.41 / 53% / 41.9 | 79% / 0.41 / 51% / 32 | 65% / 0.46 / 37% / 51.1 |
| SUI | 85% / 0.45 / 51% / 22.9 | 83% / 0.47 / 45% / 20.8 | 87% / 0.53 / 17% / 39.1 |
| AVAX | 85% / 0.48 / 50% / 26.6 | 82% / 0.51 / 38% / 14.2 | 73% / 0.56 / 19% / 45.7 |
| LINK | 84% / 0.45 / 36% / 25 | 82% / 0.44 / 38% / 16.9 | 83% / 0.48 / 27% / 24.5 |
| INJ | 85% / 0.48 / 46% / 18.6 | 89% / 0.53 / 44% / 28.1 | 81% / 0.58 / 22% / 28.8 |
| OP | 88% / 0.47 / 58% / 28.8 | 93% / 0.5 / 52% / 38.4 | 97% / 0.53 / 30% / 44 |
| ARB | 85% / 0.45 / 45% / 34.2 | 83% / 0.49 / 28% / 16.3 | 73% / 0.52 / 19% / 28.4 |
| DOGE | 81% / 0.46 / 70% / 31.4 | 85% / 0.47 / 69% / 18.4 | 70% / 0.49 / 60% / 21.3 |
| TIA | 88% / 0.45 / 51% / 20.9 | 90% / 0.48 / 52% / 26.7 | 97% / 0.52 / 25% / 40.5 |
| APT | 85% / 0.47 / 61% / 23.3 | 86% / 0.5 / 66% / 18.9 | 79% / 0.53 / 59% / 29.5 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
