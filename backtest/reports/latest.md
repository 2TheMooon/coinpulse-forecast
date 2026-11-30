# CoinPulse Strategy Tournament — 2026-11-30

_Generated 2026-11-30T22:13:07.327Z · 14 coins · 300 samples/window · 10.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Ensemble (GBM-t + bootstraps)) does not beat the shipped engine by the required 3-point margin.

Overall best: **ensemble** · by horizon: 7d→`ensemble` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 30.5 |
| 2 | EWMA vol, zero drift (t) | 32.5 |
| 3 | Shipped engine (forecast.js) _(shipped)_ | 32.5 |
| 4 | Momentum | 33.7 |
| 5 | Block bootstrap | 36.3 |
| 6 | Bootstrap (IID) | 38.8 |
| 7 | GBM (normal) | 40.1 |
| 8 | GARCH(1,1)-lite | 40.3 |
| 9 | GBM + Student-t | 40.4 |
| 10 | Mean-reversion (OU) | 65.5 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 55 | **81** | 88 | 0.50 | 54 | 23% | 15.2 |
| 2 | GARCH(1,1)-lite | 54 | **80** | 87 | 0.51 | 49 | 23% | 15.2 |
| 3 | Block bootstrap | 54 | **79** | 87 | 0.49 | 57 | 23% | 15.4 |
| 4 | Momentum | 54 | **82** | 89 | 0.50 | 55 | 25% | 16.0 |
| 5 | Bootstrap (IID) | 54 | **81** | 87 | 0.49 | 50 | 23% | 16.4 |
| 6 | GBM (normal) | 58 | **82** | 89 | 0.51 | 55 | 25% | 18.5 |
| 7 | GBM + Student-t | 56 | **81** | 88 | 0.52 | 53 | 24% | 18.5 |
| 8 | EWMA vol, zero drift (t) | 57 | **82** | 88 | 0.49 | 58 | 24% | 18.9 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 64 | **86** | 91 | 0.52 | 45 | — | 26.0 |
| 10 | Mean-reversion (OU) | 53 | **75** | 83 | 0.51 | 56 | 20% | 28.7 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 49 | **76** | 85 | 0.51 | 50 | 33% | 22.2 |
| 2 | Block bootstrap | 51 | **74** | 83 | 0.50 | 57 | 34% | 22.9 |
| 3 | Bootstrap (IID) | 49 | **76** | 83 | 0.50 | 45 | 33% | 23.9 |
| 4 | EWMA vol, zero drift (t) | 54 | **78** | 85 | 0.49 | 53 | 34% | 24.4 |
| 5 | Momentum | 48 | **77** | 86 | 0.49 | 57 | 36% | 24.4 |
| 6 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 88 | 0.52 | 45 | — | 25.3 |
| 7 | GARCH(1,1)-lite | 49 | **76** | 84 | 0.53 | 54 | 32% | 25.6 |
| 8 | GBM + Student-t | 50 | **75** | 83 | 0.53 | 52 | 33% | 26.0 |
| 9 | GBM (normal) | 53 | **77** | 84 | 0.53 | 50 | 35% | 26.1 |
| 10 | Mean-reversion (OU) | 40 | **66** | 75 | 0.53 | 59 | 25% | 48.2 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 44 | **75** | 84 | 0.58 | 34 | — | 46.3 |
| 2 | Ensemble (GBM-t + bootstraps) | 37 | **68** | 79 | 0.57 | 37 | 58% | 54.2 |
| 3 | EWMA vol, zero drift (t) | 38 | **66** | 75 | 0.55 | 51 | 49% | 54.3 |
| 4 | Momentum | 33 | **60** | 74 | 0.51 | 54 | 55% | 60.7 |
| 5 | Block bootstrap | 33 | **59** | 70 | 0.56 | 42 | 50% | 70.5 |
| 6 | GBM (normal) | 33 | **60** | 71 | 0.60 | 38 | 49% | 75.7 |
| 7 | Bootstrap (IID) | 30 | **57** | 72 | 0.56 | 36 | 47% | 76.2 |
| 8 | GBM + Student-t | 32 | **60** | 70 | 0.59 | 42 | 48% | 76.5 |
| 9 | GARCH(1,1)-lite | 30 | **57** | 71 | 0.59 | 42 | 45% | 80.0 |
| 10 | Mean-reversion (OU) | 24 | **42** | 53 | 0.60 | 56 | 28% | 119.5 |

## Winner consistency — `ensemble` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 84% / 0.5 / 50% / 16.8 | 74% / 0.51 / 49% / 17.3 | 63% / 0.59 / 22% / 61.4 |
| ETH | 80% / 0.49 / 42% / 22.3 | 68% / 0.49 / 43% / 23.3 | 56% / 0.55 / 25% / 73.8 |
| SOL | 82% / 0.47 / 48% / 13.9 | 68% / 0.46 / 43% / 26.4 | 54% / 0.53 / 30% / 71.1 |
| BNB | 86% / 0.53 / 40% / 14.1 | 79% / 0.54 / 40% / 23.3 | 63% / 0.57 / 22% / 59.6 |
| XRP | 84% / 0.46 / 68% / 29.7 | 79% / 0.47 / 70% / 17.8 | 62% / 0.54 / 48% / 50.9 |
| SUI | 82% / 0.5 / 62% / 10.9 | 83% / 0.52 / 60% / 13 | 75% / 0.6 / 48% / 51.7 |
| AVAX | 84% / 0.5 / 56% / 16.5 | 77% / 0.54 / 49% / 25.1 | 65% / 0.61 / 43% / 70.7 |
| LINK | 74% / 0.54 / 50% / 16.4 | 70% / 0.52 / 38% / 31.2 | 67% / 0.6 / 22% / 64.7 |
| INJ | 84% / 0.51 / 48% / 14.9 | 83% / 0.55 / 40% / 22.1 | 89% / 0.58 / 38% / 40.3 |
| OP | 80% / 0.49 / 60% / 6.7 | 79% / 0.49 / 55% / 9.5 | 78% / 0.55 / 43% / 29.7 |
| ARB | 72% / 0.52 / 56% / 31.5 | 62% / 0.54 / 51% / 52.1 | 71% / 0.6 / 25% / 58.1 |
| DOGE | 82% / 0.5 / 66% / 10.5 | 74% / 0.51 / 70% / 13.6 | 65% / 0.57 / 57% / 58.8 |
| TIA | 78% / 0.5 / 48% / 2.7 | 87% / 0.51 / 40% / 22 | 79% / 0.55 / 38% / 21.4 |
| APT | 80% / 0.49 / 58% / 5.3 | 74% / 0.51 / 55% / 14.2 | 65% / 0.56 / 57% / 47.2 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
