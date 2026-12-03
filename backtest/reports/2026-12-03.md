# CoinPulse Strategy Tournament — 2026-12-03

_Generated 2026-12-03T11:06:34.578Z · 14 coins · 300 samples/window · 9.6s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Ensemble (GBM-t + bootstraps)) does not beat the shipped engine by the required 3-point margin.

Overall best: **ensemble** · by horizon: 7d→`garch` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 29.0 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 31.0 |
| 3 | Momentum | 33.4 |
| 4 | Block bootstrap | 34.3 |
| 5 | EWMA vol, zero drift (t) | 34.4 |
| 6 | Bootstrap (IID) | 36.4 |
| 7 | GBM (normal) | 37.4 |
| 8 | GBM + Student-t | 37.4 |
| 9 | GARCH(1,1)-lite | 38.1 |
| 10 | Mean-reversion (OU) | 62.9 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GARCH(1,1)-lite | 53 | **81** | 87 | 0.49 | 51 | 23% | 15.9 |
| 2 | Ensemble (GBM-t + bootstraps) | 55 | **81** | 88 | 0.48 | 58 | 24% | 16.2 |
| 3 | Block bootstrap | 52 | **80** | 88 | 0.48 | 57 | 23% | 16.4 |
| 4 | Bootstrap (IID) | 54 | **80** | 88 | 0.48 | 52 | 23% | 16.6 |
| 5 | Momentum | 55 | **82** | 89 | 0.49 | 59 | 25% | 17.2 |
| 6 | GBM + Student-t | 56 | **82** | 88 | 0.50 | 55 | 24% | 17.5 |
| 7 | GBM (normal) | 58 | **82** | 89 | 0.50 | 54 | 25% | 18.5 |
| 8 | EWMA vol, zero drift (t) | 59 | **83** | 88 | 0.48 | 63 | 24% | 22.5 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 64 | **86** | 91 | 0.48 | 50 | — | 26.6 |
| 10 | Mean-reversion (OU) | 53 | **77** | 83 | 0.49 | 55 | 21% | 27.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 50 | **76** | 85 | 0.50 | 48 | 33% | 20.1 |
| 2 | Block bootstrap | 50 | **75** | 84 | 0.49 | 53 | 35% | 20.1 |
| 3 | GBM + Student-t | 51 | **76** | 84 | 0.51 | 51 | 34% | 23.3 |
| 4 | Bootstrap (IID) | 50 | **74** | 85 | 0.49 | 48 | 33% | 23.8 |
| 5 | GARCH(1,1)-lite | 49 | **76** | 85 | 0.51 | 54 | 32% | 23.9 |
| 6 | Momentum | 51 | **78** | 86 | 0.48 | 59 | 36% | 24.0 |
| 7 | GBM (normal) | 54 | **77** | 85 | 0.51 | 50 | 35% | 24.0 |
| 8 | EWMA vol, zero drift (t) | 52 | **77** | 85 | 0.49 | 57 | 34% | 24.1 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 60 | **84** | 89 | 0.51 | 45 | — | 24.4 |
| 10 | Mean-reversion (OU) | 40 | **67** | 75 | 0.52 | 56 | 26% | 46.6 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 46 | **75** | 85 | 0.56 | 35 | — | 42.1 |
| 2 | Ensemble (GBM-t + bootstraps) | 38 | **67** | 80 | 0.55 | 39 | 59% | 50.8 |
| 3 | EWMA vol, zero drift (t) | 38 | **64** | 74 | 0.54 | 51 | 49% | 56.5 |
| 4 | Momentum | 34 | **61** | 75 | 0.49 | 55 | 55% | 59.1 |
| 5 | Block bootstrap | 34 | **57** | 71 | 0.54 | 40 | 51% | 66.4 |
| 6 | Bootstrap (IID) | 32 | **57** | 71 | 0.54 | 37 | 48% | 68.8 |
| 7 | GBM (normal) | 35 | **60** | 72 | 0.57 | 39 | 49% | 69.6 |
| 8 | GBM + Student-t | 34 | **59** | 71 | 0.57 | 42 | 48% | 71.5 |
| 9 | GARCH(1,1)-lite | 32 | **57** | 70 | 0.57 | 43 | 46% | 74.4 |
| 10 | Mean-reversion (OU) | 26 | **42** | 53 | 0.58 | 56 | 30% | 114.9 |

## Winner consistency — `ensemble` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 86% / 0.47 / 64% / 25.5 | 74% / 0.49 / 43% / 20.3 | 60% / 0.56 / 29% / 68.4 |
| ETH | 82% / 0.47 / 46% / 24.4 | 79% / 0.47 / 40% / 16.6 | 60% / 0.51 / 24% / 53.3 |
| SOL | 82% / 0.45 / 58% / 23.8 | 66% / 0.44 / 43% / 42 | 56% / 0.5 / 33% / 65.3 |
| BNB | 82% / 0.5 / 48% / 4.6 | 77% / 0.51 / 34% / 14.4 | 60% / 0.54 / 21% / 51.1 |
| XRP | 84% / 0.45 / 68% / 27.8 | 79% / 0.46 / 68% / 22.4 | 59% / 0.51 / 59% / 45.3 |
| SUI | 88% / 0.49 / 62% / 21.9 | 81% / 0.5 / 57% / 7.2 | 73% / 0.58 / 49% / 54 |
| AVAX | 82% / 0.5 / 62% / 14.4 | 79% / 0.53 / 51% / 17.1 | 65% / 0.6 / 41% / 69.2 |
| LINK | 78% / 0.52 / 58% / 8.8 | 72% / 0.51 / 28% / 25.5 | 62% / 0.56 / 24% / 60.4 |
| INJ | 84% / 0.51 / 46% / 12.5 | 83% / 0.55 / 36% / 21.2 | 84% / 0.58 / 38% / 41.1 |
| OP | 82% / 0.48 / 58% / 8.3 | 79% / 0.48 / 51% / 13.7 | 76% / 0.54 / 48% / 31.7 |
| ARB | 72% / 0.5 / 60% / 22.5 | 64% / 0.53 / 53% / 38 | 73% / 0.59 / 32% / 51.3 |
| DOGE | 82% / 0.48 / 70% / 11.9 | 79% / 0.49 / 70% / 11.7 | 60% / 0.54 / 60% / 49.6 |
| TIA | 80% / 0.49 / 48% / 8.9 | 85% / 0.5 / 40% / 16.3 | 84% / 0.54 / 27% / 22.6 |
| APT | 76% / 0.47 / 58% / 11.3 | 72% / 0.5 / 57% / 14.4 | 63% / 0.54 / 59% / 47.6 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
