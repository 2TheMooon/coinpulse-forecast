# CoinPulse Strategy Tournament — 2026-12-21

_Generated 2026-12-21T18:45:27.123Z · 14 coins · 300 samples/window · 12.4s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Momentum) does not beat the shipped engine by the required 3-point margin.

Overall best: **momentum** · by horizon: 7d→`momentum` · 14d→`momentum` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Momentum | 37.7 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 37.8 |
| 3 | EWMA vol, zero drift (t) | 44.2 |
| 4 | Ensemble (GBM-t + bootstraps) | 48.7 |
| 5 | GBM (normal) | 49.0 |
| 6 | GBM + Student-t | 51.2 |
| 7 | GARCH(1,1)-lite | 56.3 |
| 8 | Bootstrap (IID) | 63.4 |
| 9 | Block bootstrap | 65.2 |
| 10 | Mean-reversion (OU) | 100.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 50 | **79** | 88 | 0.49 | 59 | 26% | 15.5 |
| 2 | EWMA vol, zero drift (t) | 56 | **79** | 86 | 0.47 | 55 | 25% | 20.2 |
| 3 | GBM + Student-t | 53 | **80** | 86 | 0.46 | 48 | 25% | 21.7 |
| 4 | GBM (normal) | 55 | **81** | 87 | 0.45 | 45 | 26% | 22.6 |
| 5 | Ensemble (GBM-t + bootstraps) | 49 | **76** | 85 | 0.45 | 52 | 23% | 23.7 |
| 6 | GARCH(1,1)-lite | 50 | **77** | 85 | 0.44 | 45 | 24% | 23.9 |
| 7 | Block bootstrap | 46 | **75** | 84 | 0.45 | 56 | 22% | 26.9 |
| 8 | Bootstrap (IID) | 47 | **76** | 84 | 0.44 | 44 | 23% | 27.9 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 56 | **82** | 89 | 0.42 | 42 | — | 28.2 |
| 10 | Mean-reversion (OU) | 43 | **66** | 74 | 0.44 | 48 | 20% | 51.2 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 47 | **76** | 85 | 0.48 | 64 | 37% | 31.2 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 52 | **82** | 89 | 0.43 | 40 | — | 34.4 |
| 3 | EWMA vol, zero drift (t) | 46 | **73** | 82 | 0.45 | 59 | 35% | 35.6 |
| 4 | GBM (normal) | 47 | **73** | 82 | 0.44 | 47 | 37% | 37.8 |
| 5 | GBM + Student-t | 42 | **72** | 81 | 0.43 | 49 | 35% | 44.3 |
| 6 | GARCH(1,1)-lite | 39 | **69** | 81 | 0.43 | 51 | 33% | 49.1 |
| 7 | Ensemble (GBM-t + bootstraps) | 39 | **68** | 80 | 0.42 | 45 | 34% | 51.1 |
| 8 | Bootstrap (IID) | 37 | **67** | 80 | 0.41 | 43 | 32% | 54.7 |
| 9 | Block bootstrap | 38 | **65** | 76 | 0.42 | 55 | 33% | 57.9 |
| 10 | Mean-reversion (OU) | 26 | **49** | 61 | 0.43 | 41 | 28% | 99.9 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **74** | 87 | 0.45 | 39 | — | 50.8 |
| 2 | Momentum | 33 | **59** | 72 | 0.49 | 63 | 54% | 66.3 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **57** | 74 | 0.46 | 44 | 60% | 71.2 |
| 4 | EWMA vol, zero drift (t) | 30 | **55** | 68 | 0.50 | 54 | 51% | 76.6 |
| 5 | GBM (normal) | 27 | **52** | 66 | 0.47 | 44 | 53% | 86.5 |
| 6 | GBM + Student-t | 27 | **51** | 65 | 0.47 | 46 | 52% | 87.6 |
| 7 | GARCH(1,1)-lite | 23 | **47** | 64 | 0.46 | 45 | 47% | 95.9 |
| 8 | Bootstrap (IID) | 22 | **44** | 59 | 0.44 | 40 | 48% | 107.6 |
| 9 | Block bootstrap | 23 | **43** | 55 | 0.45 | 45 | 49% | 110.7 |
| 10 | Mean-reversion (OU) | 16 | **27** | 37 | 0.49 | 44 | 115% | 149.5 |

## Winner consistency — `momentum` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 76% / 0.43 / 58% / 27.6 | 62% / 0.4 / 53% / 66 | 43% / 0.41 / 67% / 122.5 |
| ETH | 82% / 0.47 / 64% / 20.9 | 77% / 0.44 / 66% / 22.2 | 46% / 0.42 / 67% / 106.3 |
| SOL | 76% / 0.48 / 62% / 10.8 | 64% / 0.45 / 66% / 60.3 | 46% / 0.45 / 60% / 89.5 |
| BNB | 80% / 0.51 / 66% / 10 | 72% / 0.47 / 72% / 32.3 | 51% / 0.41 / 71% / 90.5 |
| XRP | 84% / 0.44 / 62% / 19.9 | 72% / 0.42 / 55% / 46.6 | 51% / 0.46 / 60% / 77.5 |
| SUI | 84% / 0.5 / 56% / 12.9 | 77% / 0.5 / 60% / 14 | 62% / 0.54 / 54% / 60.5 |
| AVAX | 88% / 0.52 / 56% / 15.3 | 74% / 0.52 / 74% / 26.6 | 60% / 0.56 / 70% / 64.9 |
| LINK | 70% / 0.52 / 60% / 25.5 | 70% / 0.45 / 60% / 35.7 | 68% / 0.48 / 70% / 33.6 |
| INJ | 76% / 0.51 / 54% / 12.4 | 85% / 0.52 / 45% / 23 | 73% / 0.53 / 54% / 30.6 |
| OP | 84% / 0.52 / 64% / 10.3 | 89% / 0.53 / 70% / 27.3 | 78% / 0.55 / 62% / 35.5 |
| ARB | 78% / 0.52 / 56% / 15.5 | 79% / 0.54 / 77% / 28.5 | 60% / 0.55 / 65% / 62.4 |
| DOGE | 80% / 0.49 / 58% / 9.1 | 79% / 0.47 / 64% / 14.5 | 52% / 0.46 / 62% / 70 |
| TIA | 74% / 0.53 / 56% / 20.8 | 74% / 0.54 / 68% / 22.8 | 70% / 0.58 / 56% / 38.7 |
| APT | 76% / 0.5 / 50% / 6.3 | 85% / 0.51 / 62% / 17 | 70% / 0.5 / 59% / 45.5 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
