# CoinPulse Strategy Tournament — 2027-01-01

_Generated 2027-01-01T17:12:45.146Z · 14 coins · 300 samples/window · 12.1s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 34.7 |
| 2 | Momentum | 37.7 |
| 3 | EWMA vol, zero drift (t) | 43.2 |
| 4 | GBM (normal) | 46.4 |
| 5 | Ensemble (GBM-t + bootstraps) | 46.6 |
| 6 | GBM + Student-t | 48.5 |
| 7 | GARCH(1,1)-lite | 54.8 |
| 8 | Bootstrap (IID) | 62.2 |
| 9 | Block bootstrap | 62.8 |
| 10 | Mean-reversion (OU) | 101.6 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **76** | 84 | 0.49 | 59 | 27% | 17.2 |
| 2 | GBM (normal) | 54 | **77** | 84 | 0.46 | 51 | 27% | 21.2 |
| 3 | EWMA vol, zero drift (t) | 54 | **77** | 83 | 0.47 | 61 | 26% | 21.8 |
| 4 | GBM + Student-t | 53 | **77** | 83 | 0.47 | 53 | 26% | 22.4 |
| 5 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 90 | 0.46 | 43 | — | 26.2 |
| 6 | Ensemble (GBM-t + bootstraps) | 50 | **74** | 82 | 0.46 | 56 | 24% | 26.4 |
| 7 | GARCH(1,1)-lite | 49 | **74** | 82 | 0.46 | 48 | 24% | 26.5 |
| 8 | Bootstrap (IID) | 49 | **73** | 80 | 0.45 | 51 | 23% | 31.1 |
| 9 | Block bootstrap | 46 | **71** | 80 | 0.46 | 57 | 23% | 32.8 |
| 10 | Mean-reversion (OU) | 39 | **63** | 71 | 0.47 | 44 | 21% | 58.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 55 | **80** | 87 | 0.46 | 40 | — | 28.7 |
| 2 | Momentum | 44 | **74** | 82 | 0.52 | 61 | 38% | 31.7 |
| 3 | EWMA vol, zero drift (t) | 47 | **71** | 80 | 0.49 | 59 | 36% | 33.1 |
| 4 | GBM (normal) | 48 | **72** | 80 | 0.48 | 43 | 38% | 33.5 |
| 5 | GBM + Student-t | 47 | **70** | 79 | 0.48 | 44 | 37% | 36.3 |
| 6 | Ensemble (GBM-t + bootstraps) | 43 | **68** | 78 | 0.47 | 49 | 34% | 41.7 |
| 7 | GARCH(1,1)-lite | 43 | **67** | 79 | 0.47 | 47 | 34% | 41.9 |
| 8 | Bootstrap (IID) | 40 | **66** | 78 | 0.46 | 45 | 33% | 46.1 |
| 9 | Block bootstrap | 42 | **65** | 75 | 0.47 | 54 | 34% | 46.5 |
| 10 | Mean-reversion (OU) | 29 | **49** | 61 | 0.49 | 40 | 29% | 89.7 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **73** | 86 | 0.43 | 37 | — | 49.3 |
| 2 | Momentum | 34 | **61** | 75 | 0.47 | 67 | 55% | 64.3 |
| 3 | Ensemble (GBM-t + bootstraps) | 30 | **59** | 75 | 0.43 | 43 | 62% | 71.6 |
| 4 | EWMA vol, zero drift (t) | 29 | **59** | 70 | 0.45 | 60 | 52% | 74.8 |
| 5 | GBM (normal) | 27 | **55** | 68 | 0.44 | 46 | 54% | 84.7 |
| 6 | GBM + Student-t | 27 | **55** | 66 | 0.44 | 48 | 53% | 86.7 |
| 7 | GARCH(1,1)-lite | 24 | **49** | 66 | 0.43 | 44 | 48% | 96.1 |
| 8 | Block bootstrap | 24 | **44** | 59 | 0.41 | 47 | 51% | 109.3 |
| 9 | Bootstrap (IID) | 23 | **45** | 61 | 0.41 | 37 | 49% | 109.5 |
| 10 | Mean-reversion (OU) | 13 | **27** | 38 | 0.45 | 39 | 184% | 156.5 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.43 / 39% / 33.8 | 69% / 0.41 / 32% / 49.7 | 54% / 0.36 / 41% / 101.8 |
| ETH | 82% / 0.43 / 46% / 33.9 | 75% / 0.4 / 44% / 33.7 | 56% / 0.35 / 52% / 86.2 |
| SOL | 78% / 0.44 / 41% / 23 | 69% / 0.42 / 41% / 46.8 | 52% / 0.37 / 51% / 91.6 |
| BNB | 80% / 0.46 / 45% / 21 | 68% / 0.43 / 42% / 43.6 | 60% / 0.37 / 41% / 80.6 |
| XRP | 84% / 0.44 / 46% / 37.3 | 80% / 0.42 / 37% / 32.4 | 65% / 0.39 / 43% / 59.3 |
| SUI | 91% / 0.47 / 36% / 29.6 | 85% / 0.47 / 35% / 20.2 | 86% / 0.48 / 22% / 37.5 |
| AVAX | 88% / 0.46 / 39% / 38.3 | 82% / 0.47 / 42% / 11.1 | 79% / 0.48 / 35% / 30.2 |
| LINK | 85% / 0.48 / 38% / 10.2 | 80% / 0.45 / 37% / 13.6 | 81% / 0.4 / 35% / 29.6 |
| INJ | 85% / 0.5 / 36% / 25.1 | 90% / 0.51 / 34% / 29 | 79% / 0.52 / 24% / 16.1 |
| OP | 86% / 0.49 / 45% / 27.5 | 89% / 0.5 / 38% / 35.4 | 90% / 0.5 / 30% / 29.8 |
| ARB | 82% / 0.46 / 36% / 17.2 | 79% / 0.48 / 34% / 14 | 73% / 0.47 / 22% / 38.7 |
| DOGE | 82% / 0.47 / 50% / 24.3 | 79% / 0.46 / 49% / 22.6 | 71% / 0.42 / 56% / 34.5 |
| TIA | 85% / 0.5 / 46% / 24.4 | 89% / 0.5 / 41% / 17 | 90% / 0.5 / 29% / 30 |
| APT | 84% / 0.47 / 53% / 20.5 | 87% / 0.47 / 49% / 32.6 | 81% / 0.47 / 35% / 24.1 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
