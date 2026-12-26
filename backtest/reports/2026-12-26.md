# CoinPulse Strategy Tournament — 2026-12-26

_Generated 2026-12-26T15:35:42.508Z · 14 coins · 300 samples/window · 10.1s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 36.8 |
| 2 | Momentum | 38.6 |
| 3 | EWMA vol, zero drift (t) | 42.8 |
| 4 | GBM (normal) | 46.6 |
| 5 | Ensemble (GBM-t + bootstraps) | 48.4 |
| 6 | GBM + Student-t | 48.8 |
| 7 | GARCH(1,1)-lite | 56.0 |
| 8 | Block bootstrap | 64.2 |
| 9 | Bootstrap (IID) | 65.6 |
| 10 | Mean-reversion (OU) | 103.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 49 | **77** | 84 | 0.49 | 60 | 26% | 17.1 |
| 2 | EWMA vol, zero drift (t) | 55 | **78** | 83 | 0.47 | 50 | 25% | 21.7 |
| 3 | GBM + Student-t | 51 | **77** | 83 | 0.46 | 48 | 26% | 24.4 |
| 4 | GBM (normal) | 54 | **77** | 84 | 0.45 | 47 | 27% | 24.8 |
| 5 | Shipped engine (forecast.js) _(shipped)_ | 62 | **84** | 90 | 0.45 | 39 | — | 27.9 |
| 6 | Ensemble (GBM-t + bootstraps) | 49 | **74** | 81 | 0.45 | 51 | 24% | 28.6 |
| 7 | GARCH(1,1)-lite | 49 | **75** | 81 | 0.45 | 44 | 24% | 29.2 |
| 8 | Bootstrap (IID) | 48 | **71** | 81 | 0.44 | 47 | 23% | 33.7 |
| 9 | Block bootstrap | 46 | **70** | 80 | 0.45 | 54 | 23% | 35.2 |
| 10 | Mean-reversion (OU) | 38 | **62** | 71 | 0.45 | 46 | 21% | 62.0 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 47 | **74** | 82 | 0.51 | 63 | 37% | 28.1 |
| 2 | GBM (normal) | 49 | **72** | 81 | 0.46 | 47 | 38% | 32.6 |
| 3 | EWMA vol, zero drift (t) | 48 | **72** | 81 | 0.48 | 55 | 36% | 32.6 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 53 | **81** | 88 | 0.44 | 41 | — | 33.3 |
| 5 | GBM + Student-t | 47 | **69** | 80 | 0.46 | 47 | 36% | 37.3 |
| 6 | GARCH(1,1)-lite | 43 | **68** | 79 | 0.45 | 49 | 34% | 41.8 |
| 7 | Ensemble (GBM-t + bootstraps) | 43 | **67** | 79 | 0.45 | 49 | 35% | 43.6 |
| 8 | Block bootstrap | 42 | **66** | 76 | 0.45 | 59 | 34% | 49.0 |
| 9 | Bootstrap (IID) | 40 | **66** | 77 | 0.43 | 46 | 33% | 50.8 |
| 10 | Mean-reversion (OU) | 28 | **50** | 61 | 0.45 | 41 | 28% | 93.3 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 39 | **73** | 87 | 0.44 | 41 | — | 49.2 |
| 2 | Momentum | 31 | **58** | 73 | 0.50 | 65 | 55% | 70.5 |
| 3 | Ensemble (GBM-t + bootstraps) | 30 | **57** | 73 | 0.45 | 46 | 61% | 73.0 |
| 4 | EWMA vol, zero drift (t) | 29 | **57** | 69 | 0.48 | 56 | 52% | 74.2 |
| 5 | GBM (normal) | 28 | **54** | 67 | 0.46 | 44 | 55% | 82.4 |
| 6 | GBM + Student-t | 28 | **53** | 66 | 0.45 | 47 | 54% | 84.8 |
| 7 | GARCH(1,1)-lite | 24 | **48** | 64 | 0.45 | 45 | 48% | 96.9 |
| 8 | Block bootstrap | 26 | **44** | 57 | 0.43 | 48 | 51% | 108.3 |
| 9 | Bootstrap (IID) | 24 | **43** | 57 | 0.42 | 41 | 48% | 112.2 |
| 10 | Mean-reversion (OU) | 14 | **27** | 36 | 0.45 | 43 | 122% | 156.4 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.41 / 42% / 37.3 | 69% / 0.39 / 42% / 55.5 | 49% / 0.38 / 52% / 96.2 |
| ETH | 82% / 0.41 / 34% / 38.1 | 72% / 0.37 / 34% / 42.3 | 57% / 0.35 / 44% / 82.5 |
| SOL | 78% / 0.42 / 41% / 29 | 66% / 0.39 / 41% / 56.7 | 49% / 0.38 / 44% / 84.5 |
| BNB | 81% / 0.46 / 51% / 20 | 68% / 0.43 / 52% / 36.4 | 59% / 0.4 / 48% / 78 |
| XRP | 84% / 0.42 / 42% / 33 | 79% / 0.39 / 35% / 35.6 | 59% / 0.41 / 37% / 65.2 |
| SUI | 91% / 0.47 / 32% / 29.7 | 85% / 0.46 / 41% / 24.9 | 87% / 0.48 / 29% / 35.9 |
| AVAX | 88% / 0.46 / 30% / 38.7 | 83% / 0.46 / 35% / 12.1 | 81% / 0.48 / 38% / 28.4 |
| LINK | 86% / 0.47 / 38% / 14.8 | 82% / 0.43 / 42% / 20 | 78% / 0.41 / 44% / 30.5 |
| INJ | 86% / 0.49 / 32% / 27.5 | 94% / 0.49 / 39% / 34.4 | 89% / 0.51 / 33% / 25.4 |
| OP | 86% / 0.47 / 39% / 32 | 93% / 0.47 / 44% / 46.2 | 97% / 0.47 / 38% / 33.2 |
| ARB | 82% / 0.46 / 34% / 18.1 | 80% / 0.47 / 34% / 13.2 | 73% / 0.48 / 37% / 36.5 |
| DOGE | 82% / 0.47 / 45% / 26.2 | 79% / 0.45 / 49% / 26 | 67% / 0.44 / 48% / 36.3 |
| TIA | 85% / 0.47 / 38% / 23.5 | 92% / 0.46 / 42% / 27.9 | 94% / 0.47 / 51% / 33.7 |
| APT | 84% / 0.47 / 43% / 23.1 | 87% / 0.45 / 49% / 34.4 | 79% / 0.45 / 35% / 22.1 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
