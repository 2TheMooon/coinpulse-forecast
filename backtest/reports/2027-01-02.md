# CoinPulse Strategy Tournament — 2027-01-02

_Generated 2027-01-02T16:02:56.380Z · 14 coins · 300 samples/window · 11.0s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Momentum) does not beat the shipped engine by the required 3-point margin.

Overall best: **momentum** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Momentum | 34.4 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 35.4 |
| 3 | EWMA vol, zero drift (t) | 41.3 |
| 4 | Ensemble (GBM-t + bootstraps) | 45.4 |
| 5 | GBM (normal) | 46.3 |
| 6 | GBM + Student-t | 47.4 |
| 7 | GARCH(1,1)-lite | 53.3 |
| 8 | Bootstrap (IID) | 61.7 |
| 9 | Block bootstrap | 64.8 |
| 10 | Mean-reversion (OU) | 100.5 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 50 | **80** | 88 | 0.50 | 57 | 27% | 15.6 |
| 2 | EWMA vol, zero drift (t) | 56 | **81** | 88 | 0.48 | 59 | 26% | 17.9 |
| 3 | GBM + Student-t | 54 | **81** | 87 | 0.47 | 49 | 26% | 18.0 |
| 4 | GARCH(1,1)-lite | 50 | **79** | 86 | 0.46 | 45 | 25% | 19.8 |
| 5 | GBM (normal) | 56 | **81** | 86 | 0.47 | 45 | 27% | 20.7 |
| 6 | Ensemble (GBM-t + bootstraps) | 49 | **77** | 85 | 0.46 | 52 | 24% | 21.9 |
| 7 | Bootstrap (IID) | 47 | **77** | 85 | 0.45 | 45 | 24% | 22.7 |
| 8 | Block bootstrap | 46 | **73** | 85 | 0.47 | 56 | 23% | 24.2 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.44 | 44 | — | 24.7 |
| 10 | Mean-reversion (OU) | 43 | **66** | 73 | 0.48 | 47 | 21% | 48.8 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 54 | **82** | 89 | 0.45 | 41 | — | 29.1 |
| 2 | Momentum | 46 | **76** | 85 | 0.51 | 61 | 38% | 30.2 |
| 3 | EWMA vol, zero drift (t) | 48 | **74** | 82 | 0.47 | 62 | 37% | 31.1 |
| 4 | GBM (normal) | 47 | **74** | 82 | 0.46 | 43 | 39% | 32.2 |
| 5 | GBM + Student-t | 44 | **73** | 81 | 0.46 | 45 | 37% | 35.8 |
| 6 | GARCH(1,1)-lite | 40 | **70** | 81 | 0.46 | 46 | 35% | 41.4 |
| 7 | Ensemble (GBM-t + bootstraps) | 40 | **70** | 81 | 0.46 | 51 | 35% | 41.5 |
| 8 | Bootstrap (IID) | 38 | **68** | 78 | 0.45 | 46 | 33% | 48.3 |
| 9 | Block bootstrap | 37 | **66** | 75 | 0.46 | 51 | 34% | 53.6 |
| 10 | Mean-reversion (OU) | 26 | **51** | 59 | 0.48 | 40 | 30% | 93.3 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 38 | **76** | 87 | 0.42 | 38 | — | 52.3 |
| 2 | Momentum | 36 | **64** | 76 | 0.46 | 69 | 55% | 57.4 |
| 3 | Ensemble (GBM-t + bootstraps) | 29 | **59** | 77 | 0.42 | 46 | 62% | 72.9 |
| 4 | EWMA vol, zero drift (t) | 30 | **58** | 71 | 0.44 | 60 | 52% | 75.0 |
| 5 | GBM (normal) | 27 | **54** | 70 | 0.43 | 46 | 55% | 85.9 |
| 6 | GBM + Student-t | 27 | **53** | 68 | 0.42 | 48 | 54% | 88.4 |
| 7 | GARCH(1,1)-lite | 24 | **50** | 66 | 0.41 | 45 | 49% | 98.8 |
| 8 | Bootstrap (IID) | 21 | **46** | 60 | 0.39 | 38 | 50% | 114.2 |
| 9 | Block bootstrap | 22 | **43** | 58 | 0.40 | 48 | 51% | 116.5 |
| 10 | Mean-reversion (OU) | 13 | **27** | 37 | 0.43 | 37 | 141% | 159.6 |

## Winner consistency — `momentum` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 76% / 0.46 / 58% / 22.4 | 62% / 0.43 / 55% / 65.1 | 49% / 0.36 / 73% / 112.2 |
| ETH | 82% / 0.48 / 64% / 21.2 | 70% / 0.48 / 62% / 30.4 | 54% / 0.4 / 67% / 90.8 |
| SOL | 78% / 0.5 / 56% / 6.7 | 64% / 0.47 / 57% / 50.7 | 56% / 0.39 / 70% / 86.7 |
| BNB | 80% / 0.5 / 66% / 2.2 | 72% / 0.47 / 74% / 31.1 | 62% / 0.36 / 79% / 73.6 |
| XRP | 80% / 0.45 / 60% / 15.2 | 72% / 0.47 / 55% / 39.3 | 52% / 0.4 / 67% / 72.6 |
| SUI | 92% / 0.51 / 62% / 18.2 | 79% / 0.53 / 55% / 18.1 | 67% / 0.52 / 63% / 43.7 |
| AVAX | 88% / 0.5 / 56% / 14.5 | 74% / 0.54 / 68% / 23.6 | 65% / 0.54 / 73% / 50.9 |
| LINK | 70% / 0.53 / 52% / 31.9 | 72% / 0.51 / 62% / 31.7 | 78% / 0.43 / 70% / 25.1 |
| INJ | 76% / 0.52 / 48% / 7.8 | 85% / 0.57 / 49% / 22.4 | 70% / 0.53 / 60% / 27 |
| OP | 82% / 0.53 / 54% / 18.8 | 89% / 0.55 / 64% / 33.2 | 71% / 0.53 / 71% / 29.3 |
| ARB | 80% / 0.51 / 58% / 12.1 | 79% / 0.57 / 74% / 31.7 | 65% / 0.54 / 75% / 53.4 |
| DOGE | 78% / 0.49 / 52% / 13.2 | 79% / 0.5 / 53% / 12.2 | 68% / 0.41 / 67% / 55.1 |
| TIA | 78% / 0.53 / 52% / 22.5 | 81% / 0.56 / 64% / 14.4 | 71% / 0.53 / 63% / 28.2 |
| APT | 78% / 0.51 / 58% / 11.4 | 87% / 0.53 / 57% / 18.5 | 67% / 0.52 / 63% / 55 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
