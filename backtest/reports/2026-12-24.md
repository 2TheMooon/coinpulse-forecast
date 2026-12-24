# CoinPulse Strategy Tournament — 2026-12-24

_Generated 2026-12-24T16:13:59.892Z · 14 coins · 300 samples/window · 7.7s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 35.6 |
| 2 | Momentum | 40.5 |
| 3 | EWMA vol, zero drift (t) | 44.0 |
| 4 | Ensemble (GBM-t + bootstraps) | 47.5 |
| 5 | GBM (normal) | 47.6 |
| 6 | GBM + Student-t | 48.4 |
| 7 | GARCH(1,1)-lite | 53.8 |
| 8 | Bootstrap (IID) | 61.4 |
| 9 | Block bootstrap | 64.3 |
| 10 | Mean-reversion (OU) | 101.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **79** | 87 | 0.51 | 56 | 26% | 16.7 |
| 2 | GBM + Student-t | 53 | **81** | 86 | 0.47 | 47 | 25% | 19.0 |
| 3 | EWMA vol, zero drift (t) | 56 | **81** | 87 | 0.48 | 54 | 25% | 19.4 |
| 4 | GBM (normal) | 55 | **81** | 87 | 0.47 | 43 | 26% | 20.4 |
| 5 | Ensemble (GBM-t + bootstraps) | 49 | **77** | 85 | 0.47 | 50 | 24% | 20.9 |
| 6 | GARCH(1,1)-lite | 49 | **79** | 86 | 0.46 | 43 | 24% | 21.2 |
| 7 | Bootstrap (IID) | 47 | **76** | 85 | 0.46 | 45 | 23% | 23.9 |
| 8 | Shipped engine (forecast.js) _(shipped)_ | 62 | **84** | 90 | 0.46 | 40 | — | 26.0 |
| 9 | Block bootstrap | 45 | **73** | 84 | 0.46 | 55 | 22% | 26.2 |
| 10 | Mean-reversion (OU) | 43 | **65** | 73 | 0.47 | 48 | 21% | 53.9 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 54 | **81** | 87 | 0.44 | 42 | — | 31.1 |
| 2 | Momentum | 48 | **76** | 84 | 0.49 | 64 | 37% | 32.7 |
| 3 | EWMA vol, zero drift (t) | 47 | **72** | 82 | 0.46 | 60 | 36% | 35.8 |
| 4 | GBM (normal) | 48 | **73** | 81 | 0.45 | 48 | 37% | 36.3 |
| 5 | GBM + Student-t | 45 | **71** | 81 | 0.44 | 50 | 36% | 40.4 |
| 6 | GARCH(1,1)-lite | 40 | **70** | 81 | 0.44 | 51 | 34% | 44.8 |
| 7 | Ensemble (GBM-t + bootstraps) | 41 | **69** | 80 | 0.44 | 48 | 34% | 45.8 |
| 8 | Bootstrap (IID) | 38 | **66** | 80 | 0.42 | 46 | 33% | 51.9 |
| 9 | Block bootstrap | 39 | **66** | 76 | 0.43 | 55 | 33% | 54.2 |
| 10 | Mean-reversion (OU) | 26 | **49** | 60 | 0.45 | 42 | 28% | 99.2 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **71** | 85 | 0.46 | 37 | — | 49.7 |
| 2 | Momentum | 31 | **57** | 72 | 0.50 | 63 | 55% | 72.1 |
| 3 | Ensemble (GBM-t + bootstraps) | 27 | **55** | 73 | 0.46 | 42 | 60% | 75.7 |
| 4 | EWMA vol, zero drift (t) | 28 | **56** | 68 | 0.49 | 54 | 51% | 76.9 |
| 5 | GBM + Student-t | 27 | **52** | 65 | 0.47 | 45 | 53% | 85.8 |
| 6 | GBM (normal) | 26 | **53** | 65 | 0.47 | 43 | 54% | 86.0 |
| 7 | GARCH(1,1)-lite | 22 | **49** | 64 | 0.47 | 43 | 47% | 95.3 |
| 8 | Bootstrap (IID) | 23 | **44** | 57 | 0.44 | 41 | 48% | 108.4 |
| 9 | Block bootstrap | 23 | **42** | 54 | 0.45 | 43 | 50% | 112.5 |
| 10 | Mean-reversion (OU) | 15 | **27** | 36 | 0.48 | 44 | 141% | 152.6 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.42 / 39% / 38.3 | 69% / 0.39 / 39% / 55.9 | 49% / 0.4 / 49% / 95.1 |
| ETH | 82% / 0.41 / 42% / 36.7 | 75% / 0.38 / 42% / 36.8 | 54% / 0.37 / 48% / 85.3 |
| SOL | 78% / 0.43 / 41% / 28.1 | 68% / 0.39 / 41% / 52.6 | 49% / 0.4 / 46% / 92.4 |
| BNB | 80% / 0.47 / 45% / 14.2 | 66% / 0.45 / 45% / 35.1 | 54% / 0.42 / 38% / 83 |
| XRP | 84% / 0.43 / 46% / 34.7 | 80% / 0.4 / 39% / 36.5 | 57% / 0.43 / 35% / 67 |
| SUI | 91% / 0.47 / 28% / 28.3 | 85% / 0.46 / 39% / 20 | 87% / 0.5 / 22% / 37.2 |
| AVAX | 88% / 0.47 / 35% / 36.5 | 82% / 0.47 / 42% / 11.1 | 81% / 0.5 / 29% / 29.6 |
| LINK | 85% / 0.48 / 38% / 10.8 | 80% / 0.44 / 41% / 17.4 | 75% / 0.44 / 46% / 29.3 |
| INJ | 85% / 0.5 / 38% / 24.9 | 93% / 0.5 / 37% / 28.3 | 79% / 0.54 / 24% / 19.7 |
| OP | 86% / 0.47 / 38% / 30.3 | 93% / 0.48 / 42% / 45.3 | 97% / 0.49 / 27% / 32.8 |
| ARB | 82% / 0.47 / 38% / 16.6 | 80% / 0.48 / 34% / 12.7 | 73% / 0.49 / 29% / 32.2 |
| DOGE | 82% / 0.47 / 49% / 23.3 | 79% / 0.46 / 52% / 22.9 | 63% / 0.46 / 48% / 40.9 |
| TIA | 85% / 0.47 / 36% / 23.6 | 92% / 0.46 / 39% / 27.3 | 94% / 0.48 / 51% / 31 |
| APT | 84% / 0.47 / 51% / 16.8 | 87% / 0.47 / 54% / 33.4 | 81% / 0.48 / 33% / 19.6 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
