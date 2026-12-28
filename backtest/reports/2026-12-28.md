# CoinPulse Strategy Tournament — 2026-12-28

_Generated 2026-12-28T19:54:08.401Z · 14 coins · 300 samples/window · 11.6s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 35.8 |
| 2 | Momentum | 40.7 |
| 3 | EWMA vol, zero drift (t) | 45.0 |
| 4 | GBM (normal) | 50.4 |
| 5 | GBM + Student-t | 51.1 |
| 6 | Ensemble (GBM-t + bootstraps) | 53.1 |
| 7 | GARCH(1,1)-lite | 59.6 |
| 8 | Bootstrap (IID) | 68.0 |
| 9 | Block bootstrap | 69.6 |
| 10 | Mean-reversion (OU) | 107.0 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **76** | 86 | 0.47 | 62 | 26% | 19.3 |
| 2 | EWMA vol, zero drift (t) | 52 | **78** | 85 | 0.45 | 57 | 25% | 21.7 |
| 3 | GBM + Student-t | 49 | **77** | 85 | 0.44 | 49 | 26% | 25.7 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 62 | **84** | 90 | 0.46 | 39 | — | 26.0 |
| 5 | GBM (normal) | 52 | **78** | 84 | 0.44 | 50 | 27% | 27.6 |
| 6 | GARCH(1,1)-lite | 45 | **75** | 84 | 0.43 | 41 | 24% | 31.7 |
| 7 | Ensemble (GBM-t + bootstraps) | 45 | **75** | 83 | 0.44 | 57 | 24% | 32.0 |
| 8 | Bootstrap (IID) | 43 | **72** | 82 | 0.43 | 51 | 23% | 38.4 |
| 9 | Block bootstrap | 42 | **71** | 80 | 0.44 | 55 | 23% | 39.6 |
| 10 | Mean-reversion (OU) | 38 | **62** | 71 | 0.45 | 44 | 21% | 62.7 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 54 | **81** | 87 | 0.45 | 40 | — | 31.6 |
| 2 | Momentum | 45 | **72** | 82 | 0.48 | 62 | 38% | 32.9 |
| 3 | EWMA vol, zero drift (t) | 43 | **70** | 81 | 0.46 | 61 | 36% | 38.6 |
| 4 | GBM (normal) | 44 | **71** | 80 | 0.45 | 50 | 38% | 41.5 |
| 5 | GBM + Student-t | 42 | **69** | 80 | 0.44 | 51 | 36% | 43.7 |
| 6 | GARCH(1,1)-lite | 38 | **66** | 79 | 0.44 | 51 | 34% | 50.6 |
| 7 | Ensemble (GBM-t + bootstraps) | 37 | **65** | 78 | 0.44 | 51 | 34% | 53.3 |
| 8 | Bootstrap (IID) | 37 | **66** | 76 | 0.42 | 46 | 33% | 56.7 |
| 9 | Block bootstrap | 37 | **63** | 74 | 0.43 | 62 | 34% | 59.6 |
| 10 | Mean-reversion (OU) | 23 | **49** | 59 | 0.44 | 40 | 27% | 101.4 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 39 | **72** | 86 | 0.44 | 37 | — | 49.8 |
| 2 | Momentum | 31 | **59** | 73 | 0.49 | 66 | 55% | 69.9 |
| 3 | Ensemble (GBM-t + bootstraps) | 28 | **58** | 73 | 0.44 | 43 | 61% | 73.9 |
| 4 | EWMA vol, zero drift (t) | 29 | **58** | 70 | 0.47 | 57 | 52% | 74.7 |
| 5 | GBM (normal) | 28 | **55** | 67 | 0.45 | 45 | 54% | 82.1 |
| 6 | GBM + Student-t | 28 | **54** | 66 | 0.45 | 45 | 53% | 83.9 |
| 7 | GARCH(1,1)-lite | 23 | **49** | 64 | 0.44 | 44 | 48% | 96.4 |
| 8 | Bootstrap (IID) | 24 | **45** | 59 | 0.42 | 39 | 49% | 108.7 |
| 9 | Block bootstrap | 25 | **44** | 56 | 0.43 | 44 | 51% | 109.5 |
| 10 | Mean-reversion (OU) | 13 | **27** | 36 | 0.45 | 42 | 162% | 156.9 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.43 / 36% / 34.9 | 69% / 0.4 / 38% / 53.7 | 51% / 0.38 / 46% / 98.1 |
| ETH | 84% / 0.41 / 38% / 38.1 | 72% / 0.38 / 37% / 39.4 | 56% / 0.35 / 44% / 84.5 |
| SOL | 78% / 0.43 / 41% / 26.8 | 68% / 0.4 / 39% / 51.8 | 49% / 0.38 / 43% / 95.1 |
| BNB | 80% / 0.47 / 42% / 16.2 | 66% / 0.44 / 42% / 39.3 | 57% / 0.4 / 38% / 81.7 |
| XRP | 84% / 0.43 / 43% / 31.5 | 79% / 0.4 / 37% / 34 | 60% / 0.4 / 38% / 67.9 |
| SUI | 91% / 0.47 / 28% / 27.1 | 85% / 0.47 / 39% / 20.6 | 87% / 0.48 / 25% / 38.7 |
| AVAX | 88% / 0.46 / 30% / 38.9 | 83% / 0.47 / 34% / 12.2 | 81% / 0.48 / 29% / 28.2 |
| LINK | 85% / 0.48 / 39% / 10.7 | 82% / 0.44 / 41% / 19.4 | 76% / 0.41 / 43% / 32.8 |
| INJ | 85% / 0.5 / 31% / 25.1 | 93% / 0.5 / 35% / 31.2 | 83% / 0.51 / 27% / 17.8 |
| OP | 86% / 0.49 / 41% / 28.7 | 93% / 0.49 / 39% / 43.2 | 97% / 0.48 / 30% / 30.9 |
| ARB | 82% / 0.47 / 38% / 15.9 | 80% / 0.48 / 37% / 12.6 | 73% / 0.48 / 24% / 34.3 |
| DOGE | 82% / 0.47 / 47% / 23.3 | 79% / 0.46 / 51% / 23.1 | 67% / 0.44 / 49% / 35 |
| TIA | 85% / 0.48 / 35% / 23.6 | 93% / 0.47 / 44% / 27.7 | 94% / 0.47 / 44% / 30.1 |
| APT | 84% / 0.47 / 51% / 22.9 | 89% / 0.46 / 51% / 34.2 | 81% / 0.46 / 35% / 22.7 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
