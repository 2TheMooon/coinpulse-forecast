# CoinPulse Strategy Tournament — 2026-12-20

_Generated 2026-12-20T15:09:07.507Z · 14 coins · 300 samples/window · 11.9s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 34.9 |
| 2 | Momentum | 36.4 |
| 3 | EWMA vol, zero drift (t) | 43.2 |
| 4 | GBM (normal) | 45.7 |
| 5 | Ensemble (GBM-t + bootstraps) | 46.7 |
| 6 | GBM + Student-t | 47.7 |
| 7 | GARCH(1,1)-lite | 53.2 |
| 8 | Bootstrap (IID) | 58.5 |
| 9 | Block bootstrap | 63.1 |
| 10 | Mean-reversion (OU) | 99.7 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **77** | 85 | 0.48 | 60 | 26% | 18.0 |
| 2 | EWMA vol, zero drift (t) | 54 | **77** | 83 | 0.47 | 54 | 26% | 23.1 |
| 3 | GBM (normal) | 55 | **78** | 83 | 0.45 | 52 | 26% | 24.1 |
| 4 | GBM + Student-t | 53 | **76** | 83 | 0.46 | 49 | 26% | 24.3 |
| 5 | GARCH(1,1)-lite | 51 | **75** | 83 | 0.45 | 50 | 24% | 27.3 |
| 6 | Shipped engine (forecast.js) _(shipped)_ | 64 | **84** | 90 | 0.46 | 43 | — | 28.3 |
| 7 | Ensemble (GBM-t + bootstraps) | 50 | **74** | 81 | 0.45 | 50 | 24% | 30.5 |
| 8 | Bootstrap (IID) | 50 | **74** | 82 | 0.44 | 53 | 23% | 30.6 |
| 9 | Block bootstrap | 47 | **72** | 81 | 0.45 | 57 | 23% | 32.2 |
| 10 | Mean-reversion (OU) | 39 | **64** | 71 | 0.46 | 47 | 20% | 58.6 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 48 | **75** | 83 | 0.50 | 63 | 37% | 26.7 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 55 | **82** | 88 | 0.45 | 43 | — | 31.5 |
| 3 | GBM (normal) | 49 | **73** | 80 | 0.47 | 47 | 37% | 31.5 |
| 4 | EWMA vol, zero drift (t) | 47 | **72** | 82 | 0.47 | 57 | 36% | 33.1 |
| 5 | GBM + Student-t | 47 | **70** | 81 | 0.46 | 49 | 36% | 34.6 |
| 6 | GARCH(1,1)-lite | 44 | **68** | 80 | 0.46 | 50 | 34% | 39.7 |
| 7 | Ensemble (GBM-t + bootstraps) | 44 | **68** | 80 | 0.45 | 48 | 34% | 39.8 |
| 8 | Bootstrap (IID) | 42 | **68** | 78 | 0.44 | 44 | 33% | 44.7 |
| 9 | Block bootstrap | 40 | **65** | 75 | 0.45 | 51 | 33% | 51.5 |
| 10 | Mean-reversion (OU) | 27 | **51** | 62 | 0.46 | 44 | 27% | 92.6 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **73** | 87 | 0.47 | 35 | — | 44.9 |
| 2 | Momentum | 33 | **60** | 74 | 0.49 | 62 | 56% | 64.5 |
| 3 | Ensemble (GBM-t + bootstraps) | 28 | **57** | 74 | 0.47 | 41 | 61% | 69.9 |
| 4 | EWMA vol, zero drift (t) | 29 | **57** | 69 | 0.50 | 52 | 52% | 73.3 |
| 5 | GBM (normal) | 27 | **54** | 67 | 0.48 | 41 | 54% | 81.4 |
| 6 | GBM + Student-t | 26 | **54** | 65 | 0.48 | 44 | 53% | 84.3 |
| 7 | GARCH(1,1)-lite | 22 | **49** | 65 | 0.48 | 41 | 48% | 92.7 |
| 8 | Bootstrap (IID) | 22 | **46** | 61 | 0.46 | 38 | 49% | 100.4 |
| 9 | Block bootstrap | 22 | **44** | 57 | 0.46 | 42 | 49% | 105.6 |
| 10 | Mean-reversion (OU) | 15 | **28** | 37 | 0.50 | 47 | 107% | 148.0 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.41 / 38% / 38.6 | 69% / 0.39 / 39% / 53.5 | 49% / 0.42 / 43% / 87.3 |
| ETH | 82% / 0.42 / 46% / 38.8 | 75% / 0.38 / 46% / 33.3 | 62% / 0.38 / 51% / 72.9 |
| SOL | 78% / 0.42 / 41% / 28.7 | 69% / 0.39 / 42% / 49.9 | 51% / 0.41 / 51% / 82.7 |
| BNB | 80% / 0.47 / 43% / 16.9 | 69% / 0.44 / 42% / 35.7 | 59% / 0.44 / 32% / 72.5 |
| XRP | 84% / 0.42 / 47% / 35.7 | 80% / 0.4 / 41% / 36.9 | 57% / 0.44 / 33% / 62.9 |
| SUI | 91% / 0.46 / 30% / 34.1 | 87% / 0.46 / 38% / 28.4 | 87% / 0.49 / 21% / 33.6 |
| AVAX | 88% / 0.48 / 35% / 36.3 | 86% / 0.49 / 28% / 15.3 | 81% / 0.52 / 11% / 31.8 |
| LINK | 85% / 0.47 / 39% / 14.6 | 82% / 0.43 / 41% / 17.6 | 83% / 0.45 / 49% / 28.9 |
| INJ | 85% / 0.49 / 41% / 25.6 | 93% / 0.49 / 41% / 29.2 | 83% / 0.53 / 30% / 19.7 |
| OP | 86% / 0.48 / 51% / 27.9 | 93% / 0.49 / 51% / 42.7 | 95% / 0.51 / 25% / 34 |
| ARB | 82% / 0.46 / 38% / 19.8 | 80% / 0.48 / 34% / 13.7 | 75% / 0.5 / 22% / 25 |
| DOGE | 82% / 0.47 / 53% / 31.3 | 79% / 0.45 / 56% / 23.6 | 68% / 0.46 / 46% / 33.5 |
| TIA | 85% / 0.47 / 41% / 25.1 | 93% / 0.46 / 48% / 29.6 | 94% / 0.49 / 37% / 25.8 |
| APT | 86% / 0.48 / 55% / 23.1 | 87% / 0.48 / 58% / 30.8 | 79% / 0.49 / 37% / 18.3 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
