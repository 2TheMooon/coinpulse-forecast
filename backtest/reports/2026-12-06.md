# CoinPulse Strategy Tournament — 2026-12-06

_Generated 2026-12-06T17:43:58.746Z · 14 coins · 300 samples/window · 8.3s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Ensemble (GBM-t + bootstraps)) does not beat the shipped engine by the required 3-point margin.

Overall best: **ensemble** · by horizon: 7d→`garch` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 30.5 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 31.6 |
| 3 | Momentum | 35.2 |
| 4 | EWMA vol, zero drift (t) | 36.8 |
| 5 | Block bootstrap | 39.1 |
| 6 | Bootstrap (IID) | 39.2 |
| 7 | GBM (normal) | 39.5 |
| 8 | GARCH(1,1)-lite | 40.8 |
| 9 | GBM + Student-t | 41.1 |
| 10 | Mean-reversion (OU) | 69.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | GARCH(1,1)-lite | 53 | **80** | 86 | 0.49 | 51 | 23% | 16.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 54 | **80** | 87 | 0.48 | 59 | 24% | 17.0 |
| 3 | Bootstrap (IID) | 55 | **81** | 87 | 0.48 | 55 | 24% | 17.1 |
| 4 | Block bootstrap | 54 | **79** | 87 | 0.48 | 58 | 23% | 18.1 |
| 5 | GBM (normal) | 57 | **82** | 87 | 0.49 | 54 | 25% | 18.6 |
| 6 | Momentum | 54 | **82** | 88 | 0.48 | 59 | 25% | 18.7 |
| 7 | GBM + Student-t | 57 | **82** | 87 | 0.50 | 55 | 24% | 19.0 |
| 8 | EWMA vol, zero drift (t) | 59 | **82** | 88 | 0.48 | 56 | 24% | 23.0 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 65 | **85** | 90 | 0.50 | 46 | — | 25.1 |
| 10 | Mean-reversion (OU) | 52 | **74** | 81 | 0.49 | 54 | 20% | 29.5 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 49 | **76** | 84 | 0.49 | 54 | 34% | 20.5 |
| 2 | Momentum | 51 | **77** | 87 | 0.48 | 60 | 36% | 22.2 |
| 3 | GBM (normal) | 53 | **77** | 84 | 0.51 | 53 | 35% | 23.7 |
| 4 | EWMA vol, zero drift (t) | 52 | **77** | 85 | 0.48 | 58 | 34% | 24.2 |
| 5 | Shipped engine (forecast.js) _(shipped)_ | 59 | **83** | 89 | 0.50 | 46 | — | 24.6 |
| 6 | Bootstrap (IID) | 47 | **75** | 84 | 0.48 | 47 | 33% | 25.0 |
| 7 | GARCH(1,1)-lite | 48 | **76** | 83 | 0.50 | 57 | 33% | 25.0 |
| 8 | GBM + Student-t | 51 | **76** | 84 | 0.50 | 53 | 34% | 25.3 |
| 9 | Block bootstrap | 48 | **74** | 84 | 0.48 | 54 | 35% | 25.4 |
| 10 | Mean-reversion (OU) | 37 | **63** | 72 | 0.51 | 56 | 25% | 55.2 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 42 | **73** | 83 | 0.55 | 34 | — | 45.2 |
| 2 | Ensemble (GBM-t + bootstraps) | 35 | **65** | 77 | 0.54 | 40 | 59% | 54.0 |
| 3 | EWMA vol, zero drift (t) | 34 | **61** | 71 | 0.53 | 51 | 49% | 63.2 |
| 4 | Momentum | 33 | **60** | 72 | 0.48 | 57 | 55% | 64.6 |
| 5 | Block bootstrap | 30 | **56** | 67 | 0.53 | 39 | 51% | 73.9 |
| 6 | Bootstrap (IID) | 28 | **55** | 69 | 0.53 | 37 | 48% | 75.4 |
| 7 | GBM (normal) | 31 | **57** | 69 | 0.56 | 39 | 49% | 76.3 |
| 8 | GBM + Student-t | 30 | **56** | 68 | 0.56 | 43 | 48% | 79.0 |
| 9 | GARCH(1,1)-lite | 27 | **56** | 68 | 0.56 | 43 | 46% | 80.6 |
| 10 | Mean-reversion (OU) | 21 | **39** | 50 | 0.57 | 57 | 29% | 122.9 |

## Winner consistency — `ensemble` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.46 / 58% / 23.7 | 74% / 0.47 / 53% / 22.9 | 59% / 0.55 / 33% / 65.8 |
| ETH | 84% / 0.46 / 54% / 30 | 77% / 0.46 / 47% / 19.9 | 59% / 0.49 / 27% / 64.1 |
| SOL | 80% / 0.45 / 54% / 19.3 | 66% / 0.45 / 45% / 34.9 | 51% / 0.5 / 32% / 69.7 |
| BNB | 80% / 0.5 / 54% / 0.2 | 77% / 0.51 / 49% / 17 | 59% / 0.53 / 30% / 56.2 |
| XRP | 84% / 0.43 / 68% / 31.5 | 77% / 0.44 / 72% / 31.6 | 57% / 0.49 / 52% / 55.9 |
| SUI | 84% / 0.5 / 64% / 14.2 | 83% / 0.5 / 64% / 11.8 | 71% / 0.58 / 51% / 66 |
| AVAX | 82% / 0.49 / 60% / 15.7 | 72% / 0.53 / 51% / 20.9 | 60% / 0.59 / 46% / 77.1 |
| LINK | 74% / 0.51 / 58% / 18.8 | 74% / 0.5 / 43% / 18.7 | 67% / 0.55 / 30% / 58.9 |
| INJ | 84% / 0.51 / 52% / 12.9 | 79% / 0.53 / 36% / 12.6 | 76% / 0.57 / 38% / 28.3 |
| OP | 80% / 0.47 / 60% / 7.3 | 79% / 0.48 / 62% / 16.2 | 78% / 0.53 / 46% / 30.4 |
| ARB | 72% / 0.51 / 62% / 23.3 | 70% / 0.51 / 53% / 26.3 | 70% / 0.56 / 32% / 46.3 |
| DOGE | 84% / 0.48 / 68% / 14.1 | 72% / 0.48 / 70% / 19.3 | 63% / 0.53 / 56% / 55.6 |
| TIA | 76% / 0.48 / 52% / 13.1 | 83% / 0.5 / 49% / 21.2 | 81% / 0.54 / 30% / 23.5 |
| APT | 76% / 0.48 / 60% / 14.2 | 74% / 0.49 / 62% / 13.6 | 57% / 0.54 / 57% / 58 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
