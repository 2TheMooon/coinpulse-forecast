# CoinPulse Strategy Tournament — 2026-12-30

_Generated 2026-12-30T16:53:10.091Z · 14 coins · 300 samples/window · 8.0s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 35.0 |
| 2 | Momentum | 37.4 |
| 3 | EWMA vol, zero drift (t) | 41.7 |
| 4 | GBM (normal) | 44.3 |
| 5 | Ensemble (GBM-t + bootstraps) | 44.6 |
| 6 | GBM + Student-t | 46.6 |
| 7 | GARCH(1,1)-lite | 52.3 |
| 8 | Bootstrap (IID) | 59.0 |
| 9 | Block bootstrap | 60.1 |
| 10 | Mean-reversion (OU) | 99.8 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **80** | 88 | 0.51 | 57 | 27% | 14.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 51 | **79** | 86 | 0.47 | 55 | 24% | 17.0 |
| 3 | GARCH(1,1)-lite | 52 | **78** | 86 | 0.47 | 43 | 25% | 17.9 |
| 4 | GBM + Student-t | 53 | **80** | 87 | 0.48 | 48 | 26% | 17.9 |
| 5 | EWMA vol, zero drift (t) | 57 | **81** | 87 | 0.49 | 56 | 26% | 19.4 |
| 6 | GBM (normal) | 57 | **81** | 87 | 0.47 | 46 | 27% | 19.5 |
| 7 | Block bootstrap | 48 | **76** | 84 | 0.47 | 58 | 23% | 20.4 |
| 8 | Bootstrap (IID) | 50 | **77** | 85 | 0.46 | 47 | 23% | 20.9 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 90 | 0.47 | 42 | — | 25.9 |
| 10 | Mean-reversion (OU) | 43 | **66** | 73 | 0.48 | 47 | 21% | 49.6 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 55 | **80** | 87 | 0.46 | 41 | — | 29.5 |
| 2 | Momentum | 46 | **76** | 86 | 0.51 | 61 | 38% | 30.3 |
| 3 | GBM (normal) | 47 | **74** | 81 | 0.46 | 45 | 38% | 31.1 |
| 4 | EWMA vol, zero drift (t) | 48 | **73** | 81 | 0.47 | 60 | 37% | 31.7 |
| 5 | GBM + Student-t | 45 | **72** | 81 | 0.46 | 46 | 37% | 35.9 |
| 6 | GARCH(1,1)-lite | 40 | **70** | 81 | 0.46 | 46 | 34% | 40.9 |
| 7 | Ensemble (GBM-t + bootstraps) | 40 | **69** | 79 | 0.46 | 47 | 34% | 43.6 |
| 8 | Bootstrap (IID) | 38 | **68** | 80 | 0.45 | 44 | 33% | 45.9 |
| 9 | Block bootstrap | 41 | **66** | 76 | 0.46 | 59 | 34% | 49.9 |
| 10 | Mean-reversion (OU) | 26 | **50** | 59 | 0.48 | 42 | 29% | 95.0 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **73** | 85 | 0.44 | 37 | — | 49.5 |
| 2 | Momentum | 32 | **61** | 74 | 0.48 | 66 | 55% | 67.2 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **58** | 73 | 0.44 | 43 | 61% | 73.2 |
| 4 | EWMA vol, zero drift (t) | 30 | **59** | 70 | 0.46 | 58 | 52% | 73.9 |
| 5 | GBM (normal) | 27 | **55** | 68 | 0.45 | 45 | 54% | 82.1 |
| 6 | GBM + Student-t | 27 | **54** | 66 | 0.44 | 46 | 53% | 85.9 |
| 7 | GARCH(1,1)-lite | 22 | **49** | 65 | 0.44 | 43 | 48% | 98.1 |
| 8 | Block bootstrap | 24 | **45** | 57 | 0.42 | 46 | 51% | 109.9 |
| 9 | Bootstrap (IID) | 23 | **45** | 59 | 0.42 | 39 | 49% | 110.3 |
| 10 | Mean-reversion (OU) | 13 | **27** | 37 | 0.45 | 41 | 170% | 154.8 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.43 / 39% / 33.4 | 69% / 0.41 / 34% / 48.8 | 52% / 0.37 / 40% / 103.8 |
| ETH | 82% / 0.42 / 43% / 35.4 | 75% / 0.39 / 41% / 37.1 | 56% / 0.35 / 49% / 83.5 |
| SOL | 78% / 0.44 / 43% / 23.7 | 69% / 0.41 / 45% / 47.9 | 51% / 0.38 / 51% / 95.3 |
| BNB | 78% / 0.47 / 41% / 19.1 | 66% / 0.44 / 39% / 41.7 | 60% / 0.39 / 37% / 78.4 |
| XRP | 84% / 0.44 / 46% / 35.8 | 80% / 0.41 / 37% / 33.6 | 62% / 0.4 / 41% / 62.8 |
| SUI | 91% / 0.48 / 36% / 28.7 | 85% / 0.48 / 34% / 19.6 | 84% / 0.49 / 19% / 35.5 |
| AVAX | 88% / 0.46 / 38% / 38.9 | 82% / 0.47 / 42% / 11.2 | 81% / 0.48 / 33% / 29.8 |
| LINK | 85% / 0.48 / 38% / 10.1 | 80% / 0.45 / 38% / 13.4 | 79% / 0.4 / 38% / 28.9 |
| INJ | 85% / 0.5 / 35% / 25.2 | 93% / 0.5 / 34% / 31.6 | 83% / 0.51 / 25% / 18.7 |
| OP | 86% / 0.49 / 45% / 27.1 | 89% / 0.5 / 39% / 35 | 90% / 0.5 / 29% / 29.3 |
| ARB | 82% / 0.46 / 36% / 17.2 | 79% / 0.48 / 35% / 13.6 | 75% / 0.48 / 22% / 32.4 |
| DOGE | 82% / 0.47 / 51% / 27 | 79% / 0.46 / 51% / 21.6 | 70% / 0.43 / 52% / 38 |
| TIA | 85% / 0.48 / 43% / 23.9 | 93% / 0.48 / 49% / 26.3 | 94% / 0.48 / 41% / 34.5 |
| APT | 84% / 0.48 / 51% / 17.5 | 87% / 0.47 / 49% / 31.7 | 81% / 0.47 / 35% / 21.6 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
