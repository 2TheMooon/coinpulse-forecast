# CoinPulse Strategy Tournament — 2026-12-18

_Generated 2026-12-18T15:40:09.756Z · 14 coins · 300 samples/window · 8.1s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 34.9 |
| 2 | Momentum | 36.9 |
| 3 | Ensemble (GBM-t + bootstraps) | 43.5 |
| 4 | EWMA vol, zero drift (t) | 44.5 |
| 5 | GBM (normal) | 48.0 |
| 6 | GBM + Student-t | 48.7 |
| 7 | GARCH(1,1)-lite | 52.1 |
| 8 | Bootstrap (IID) | 55.3 |
| 9 | Block bootstrap | 56.6 |
| 10 | Mean-reversion (OU) | 96.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 52 | **80** | 87 | 0.48 | 61 | 26% | 15.1 |
| 2 | GBM + Student-t | 54 | **80** | 87 | 0.47 | 53 | 25% | 19.6 |
| 3 | Bootstrap (IID) | 52 | **79** | 86 | 0.45 | 51 | 24% | 20.5 |
| 4 | EWMA vol, zero drift (t) | 57 | **81** | 87 | 0.47 | 57 | 25% | 20.6 |
| 5 | Ensemble (GBM-t + bootstraps) | 52 | **80** | 86 | 0.45 | 53 | 24% | 20.8 |
| 6 | GARCH(1,1)-lite | 53 | **79** | 85 | 0.46 | 52 | 24% | 20.9 |
| 7 | Block bootstrap | 50 | **76** | 86 | 0.45 | 61 | 23% | 21.2 |
| 8 | GBM (normal) | 57 | **81** | 86 | 0.46 | 54 | 26% | 22.1 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 63 | **84** | 90 | 0.46 | 44 | — | 26.5 |
| 10 | Mean-reversion (OU) | 44 | **68** | 75 | 0.47 | 50 | 20% | 45.5 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 50 | **76** | 86 | 0.47 | 66 | 36% | 28.6 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 55 | **81** | 88 | 0.46 | 43 | — | 28.7 |
| 3 | EWMA vol, zero drift (t) | 46 | **74** | 82 | 0.44 | 57 | 35% | 35.3 |
| 4 | GBM (normal) | 47 | **75** | 82 | 0.45 | 51 | 36% | 35.5 |
| 5 | GBM + Student-t | 44 | **72** | 82 | 0.45 | 51 | 35% | 38.4 |
| 6 | GARCH(1,1)-lite | 42 | **70** | 81 | 0.44 | 54 | 33% | 42.1 |
| 7 | Ensemble (GBM-t + bootstraps) | 42 | **69** | 82 | 0.44 | 53 | 34% | 42.4 |
| 8 | Bootstrap (IID) | 40 | **69** | 81 | 0.43 | 46 | 34% | 47.0 |
| 9 | Block bootstrap | 41 | **69** | 78 | 0.43 | 56 | 34% | 47.9 |
| 10 | Mean-reversion (OU) | 25 | **50** | 61 | 0.46 | 45 | 27% | 96.6 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 35 | **70** | 83 | 0.49 | 32 | — | 49.6 |
| 2 | Momentum | 32 | **58** | 72 | 0.49 | 62 | 55% | 67.1 |
| 3 | Ensemble (GBM-t + bootstraps) | 28 | **58** | 74 | 0.48 | 39 | 60% | 67.4 |
| 4 | EWMA vol, zero drift (t) | 27 | **56** | 67 | 0.50 | 53 | 50% | 77.6 |
| 5 | GBM (normal) | 25 | **53** | 65 | 0.50 | 41 | 52% | 86.5 |
| 6 | GBM + Student-t | 26 | **52** | 63 | 0.50 | 43 | 51% | 88.1 |
| 7 | GARCH(1,1)-lite | 21 | **49** | 64 | 0.49 | 40 | 47% | 93.3 |
| 8 | Bootstrap (IID) | 23 | **46** | 61 | 0.47 | 35 | 49% | 98.3 |
| 9 | Block bootstrap | 22 | **45** | 59 | 0.47 | 41 | 51% | 100.8 |
| 10 | Mean-reversion (OU) | 15 | **28** | 37 | 0.51 | 48 | 82% | 148.5 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.42 / 42% / 39.1 | 69% / 0.4 / 41% / 51.3 | 51% / 0.44 / 33% / 81.8 |
| ETH | 82% / 0.42 / 49% / 38.8 | 75% / 0.39 / 49% / 33.1 | 51% / 0.4 / 52% / 88.6 |
| SOL | 78% / 0.43 / 38% / 27.1 | 72% / 0.4 / 42% / 46.1 | 48% / 0.43 / 46% / 90.9 |
| BNB | 80% / 0.49 / 42% / 10.6 | 70% / 0.47 / 38% / 27.8 | 56% / 0.47 / 27% / 74.2 |
| XRP | 84% / 0.43 / 49% / 39.1 | 80% / 0.4 / 44% / 37.8 | 59% / 0.45 / 35% / 65.7 |
| SUI | 89% / 0.46 / 41% / 29.9 | 85% / 0.46 / 38% / 20.4 | 87% / 0.51 / 16% / 39 |
| AVAX | 88% / 0.49 / 41% / 33.6 | 80% / 0.5 / 28% / 8.2 | 75% / 0.55 / 10% / 46.3 |
| LINK | 85% / 0.47 / 34% / 15.6 | 80% / 0.44 / 34% / 16.3 | 75% / 0.47 / 40% / 31.1 |
| INJ | 86% / 0.51 / 42% / 25.9 | 89% / 0.52 / 39% / 30.4 | 81% / 0.57 / 19% / 21.7 |
| OP | 86% / 0.48 / 53% / 25.1 | 92% / 0.49 / 54% / 39.1 | 94% / 0.52 / 29% / 39.6 |
| ARB | 82% / 0.46 / 35% / 18.3 | 80% / 0.48 / 31% / 15.3 | 73% / 0.51 / 21% / 25.8 |
| DOGE | 82% / 0.47 / 61% / 27.4 | 79% / 0.46 / 61% / 21.6 | 67% / 0.48 / 44% / 32.9 |
| TIA | 85% / 0.47 / 41% / 24.2 | 93% / 0.47 / 46% / 30.2 | 94% / 0.51 / 25% / 27.7 |
| APT | 86% / 0.49 / 54% / 16.4 | 87% / 0.49 / 58% / 23.6 | 76% / 0.51 / 49% / 28.4 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
