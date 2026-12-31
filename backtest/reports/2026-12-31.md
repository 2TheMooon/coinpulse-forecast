# CoinPulse Strategy Tournament — 2026-12-31

_Generated 2026-12-31T17:02:38.180Z · 14 coins · 300 samples/window · 8.3s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 34.9 |
| 2 | Momentum | 37.9 |
| 3 | EWMA vol, zero drift (t) | 45.8 |
| 4 | GBM (normal) | 48.8 |
| 5 | GBM + Student-t | 51.5 |
| 6 | Ensemble (GBM-t + bootstraps) | 53.0 |
| 7 | GARCH(1,1)-lite | 59.1 |
| 8 | Bootstrap (IID) | 68.0 |
| 9 | Block bootstrap | 68.4 |
| 10 | Mean-reversion (OU) | 105.3 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 47 | **78** | 87 | 0.47 | 60 | 27% | 19.3 |
| 2 | EWMA vol, zero drift (t) | 53 | **77** | 85 | 0.45 | 61 | 26% | 23.7 |
| 3 | GBM (normal) | 53 | **79** | 85 | 0.44 | 50 | 27% | 24.6 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.45 | 43 | — | 24.6 |
| 5 | GBM + Student-t | 51 | **78** | 85 | 0.45 | 52 | 26% | 25.2 |
| 6 | GARCH(1,1)-lite | 47 | **75** | 84 | 0.44 | 46 | 24% | 29.9 |
| 7 | Ensemble (GBM-t + bootstraps) | 44 | **75** | 83 | 0.44 | 55 | 24% | 32.4 |
| 8 | Block bootstrap | 42 | **73** | 80 | 0.44 | 61 | 23% | 36.3 |
| 9 | Bootstrap (IID) | 43 | **73** | 82 | 0.43 | 52 | 23% | 37.2 |
| 10 | Mean-reversion (OU) | 37 | **61** | 71 | 0.46 | 44 | 21% | 63.7 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 55 | **81** | 89 | 0.45 | 40 | — | 27.9 |
| 2 | Momentum | 43 | **71** | 83 | 0.49 | 62 | 38% | 32.5 |
| 3 | GBM (normal) | 44 | **70** | 81 | 0.46 | 47 | 38% | 38.7 |
| 4 | EWMA vol, zero drift (t) | 43 | **70** | 81 | 0.46 | 64 | 36% | 38.8 |
| 5 | GBM + Student-t | 42 | **68** | 80 | 0.45 | 50 | 36% | 42.2 |
| 6 | GARCH(1,1)-lite | 38 | **66** | 78 | 0.45 | 51 | 34% | 49.0 |
| 7 | Ensemble (GBM-t + bootstraps) | 37 | **65** | 78 | 0.45 | 50 | 34% | 52.8 |
| 8 | Bootstrap (IID) | 37 | **64** | 76 | 0.43 | 46 | 33% | 56.1 |
| 9 | Block bootstrap | 36 | **64** | 73 | 0.45 | 57 | 34% | 57.4 |
| 10 | Mean-reversion (OU) | 23 | **49** | 60 | 0.46 | 42 | 27% | 98.7 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **76** | 86 | 0.43 | 36 | — | 52.1 |
| 2 | Momentum | 34 | **62** | 75 | 0.47 | 68 | 55% | 62.0 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **58** | 76 | 0.43 | 44 | 61% | 73.8 |
| 4 | EWMA vol, zero drift (t) | 31 | **57** | 70 | 0.45 | 60 | 52% | 74.8 |
| 5 | GBM (normal) | 28 | **54** | 69 | 0.44 | 46 | 54% | 83.2 |
| 6 | GBM + Student-t | 27 | **53** | 67 | 0.43 | 46 | 53% | 87.2 |
| 7 | GARCH(1,1)-lite | 23 | **49** | 65 | 0.43 | 43 | 48% | 98.4 |
| 8 | Bootstrap (IID) | 22 | **45** | 61 | 0.41 | 37 | 49% | 110.8 |
| 9 | Block bootstrap | 23 | **44** | 59 | 0.41 | 46 | 51% | 111.4 |
| 10 | Mean-reversion (OU) | 13 | **28** | 37 | 0.45 | 39 | 131% | 153.6 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.43 / 46% / 30.3 | 72% / 0.4 / 35% / 42.4 | 54% / 0.36 / 41% / 104.5 |
| ETH | 82% / 0.41 / 42% / 32.3 | 75% / 0.39 / 45% / 34.1 | 57% / 0.35 / 46% / 82.4 |
| SOL | 77% / 0.42 / 42% / 22.2 | 66% / 0.41 / 45% / 46.1 | 56% / 0.37 / 48% / 92.1 |
| BNB | 80% / 0.46 / 45% / 23.6 | 72% / 0.43 / 42% / 28.8 | 59% / 0.38 / 35% / 77.2 |
| XRP | 84% / 0.41 / 47% / 38.4 | 79% / 0.42 / 41% / 31.3 | 68% / 0.39 / 38% / 55.8 |
| SUI | 84% / 0.46 / 38% / 20 | 85% / 0.47 / 37% / 21.8 | 89% / 0.48 / 24% / 39.4 |
| AVAX | 85% / 0.45 / 41% / 27 | 79% / 0.47 / 35% / 15.9 | 84% / 0.48 / 33% / 33.5 |
| LINK | 81% / 0.45 / 35% / 13.7 | 82% / 0.44 / 28% / 17.9 | 86% / 0.39 / 32% / 45.9 |
| INJ | 82% / 0.47 / 41% / 18.3 | 92% / 0.51 / 38% / 27.2 | 89% / 0.52 / 25% / 24.5 |
| OP | 88% / 0.48 / 42% / 23.5 | 93% / 0.5 / 37% / 38.5 | 97% / 0.49 / 29% / 33.9 |
| ARB | 85% / 0.45 / 43% / 28.5 | 82% / 0.48 / 34% / 11.8 | 73% / 0.47 / 24% / 31.5 |
| DOGE | 81% / 0.46 / 51% / 27 | 83% / 0.46 / 48% / 21 | 70% / 0.42 / 57% / 35.9 |
| TIA | 86% / 0.47 / 41% / 19.1 | 93% / 0.48 / 45% / 26.7 | 97% / 0.48 / 33% / 45.7 |
| APT | 80% / 0.46 / 51% / 20.6 | 86% / 0.47 / 51% / 26.7 | 81% / 0.47 / 35% / 27.7 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
