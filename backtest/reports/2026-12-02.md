# CoinPulse Strategy Tournament — 2026-12-02

_Generated 2026-12-02T06:41:55.113Z · 14 coins · 300 samples/window · 10.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (Ensemble (GBM-t + bootstraps)) does not beat the shipped engine by the required 3-point margin.

Overall best: **ensemble** · by horizon: 7d→`momentum` · 14d→`ensemble` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 30.3 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 32.0 |
| 3 | Momentum | 32.7 |
| 4 | EWMA vol, zero drift (t) | 33.8 |
| 5 | Block bootstrap | 37.5 |
| 6 | Bootstrap (IID) | 38.5 |
| 7 | GBM (normal) | 39.1 |
| 8 | GBM + Student-t | 39.4 |
| 9 | GARCH(1,1)-lite | 40.4 |
| 10 | Mean-reversion (OU) | 64.8 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 51 | **80** | 86 | 0.50 | 58 | 25% | 14.3 |
| 2 | GBM + Student-t | 52 | **79** | 86 | 0.51 | 52 | 24% | 15.5 |
| 3 | Ensemble (GBM-t + bootstraps) | 51 | **78** | 85 | 0.50 | 53 | 23% | 16.1 |
| 4 | GARCH(1,1)-lite | 51 | **78** | 84 | 0.50 | 50 | 23% | 17.2 |
| 5 | GBM (normal) | 55 | **79** | 85 | 0.50 | 54 | 25% | 17.4 |
| 6 | EWMA vol, zero drift (t) | 52 | **80** | 85 | 0.49 | 60 | 24% | 18.0 |
| 7 | Block bootstrap | 50 | **76** | 86 | 0.48 | 54 | 23% | 19.0 |
| 8 | Bootstrap (IID) | 53 | **77** | 84 | 0.49 | 46 | 23% | 20.5 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 65 | **86** | 91 | 0.51 | 44 | — | 26.8 |
| 10 | Mean-reversion (OU) | 48 | **73** | 80 | 0.50 | 53 | 20% | 29.4 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 48 | **74** | 83 | 0.51 | 47 | 33% | 23.7 |
| 2 | Momentum | 48 | **74** | 83 | 0.50 | 59 | 36% | 24.2 |
| 3 | Bootstrap (IID) | 49 | **73** | 83 | 0.51 | 48 | 33% | 24.5 |
| 4 | Shipped engine (forecast.js) _(shipped)_ | 60 | **83** | 89 | 0.51 | 44 | — | 25.6 |
| 5 | Block bootstrap | 50 | **72** | 82 | 0.50 | 54 | 34% | 26.0 |
| 6 | EWMA vol, zero drift (t) | 49 | **75** | 84 | 0.51 | 55 | 33% | 26.1 |
| 7 | GBM (normal) | 51 | **74** | 82 | 0.53 | 50 | 35% | 28.1 |
| 8 | GARCH(1,1)-lite | 48 | **73** | 82 | 0.53 | 52 | 32% | 28.3 |
| 9 | GBM + Student-t | 49 | **72** | 82 | 0.53 | 49 | 33% | 30.1 |
| 10 | Mean-reversion (OU) | 40 | **65** | 74 | 0.53 | 57 | 25% | 49.4 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 44 | **76** | 84 | 0.56 | 34 | — | 43.6 |
| 2 | Ensemble (GBM-t + bootstraps) | 38 | **67** | 79 | 0.55 | 39 | 59% | 51.0 |
| 3 | EWMA vol, zero drift (t) | 37 | **65** | 74 | 0.55 | 52 | 49% | 57.2 |
| 4 | Momentum | 34 | **60** | 75 | 0.50 | 54 | 55% | 59.7 |
| 5 | Block bootstrap | 32 | **59** | 71 | 0.54 | 40 | 51% | 67.6 |
| 6 | Bootstrap (IID) | 30 | **59** | 71 | 0.54 | 35 | 48% | 70.5 |
| 7 | GBM (normal) | 32 | **61** | 71 | 0.58 | 38 | 49% | 71.8 |
| 8 | GBM + Student-t | 32 | **60** | 71 | 0.57 | 42 | 48% | 72.5 |
| 9 | GARCH(1,1)-lite | 30 | **58** | 71 | 0.57 | 42 | 46% | 75.5 |
| 10 | Mean-reversion (OU) | 24 | **43** | 54 | 0.58 | 56 | 30% | 115.7 |

## Winner consistency — `ensemble` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.51 / 56% / 11.7 | 77% / 0.52 / 36% / 18.1 | 62% / 0.57 / 27% / 59.1 |
| ETH | 80% / 0.48 / 58% / 17.2 | 79% / 0.49 / 36% / 19.3 | 57% / 0.52 / 30% / 62.5 |
| SOL | 78% / 0.48 / 50% / 15 | 66% / 0.46 / 40% / 33.5 | 56% / 0.5 / 38% / 63.5 |
| BNB | 82% / 0.51 / 40% / 12.1 | 77% / 0.53 / 32% / 17.9 | 60% / 0.55 / 19% / 55.7 |
| XRP | 82% / 0.48 / 62% / 17.2 | 77% / 0.48 / 74% / 20.7 | 59% / 0.52 / 54% / 48.2 |
| SUI | 76% / 0.5 / 52% / 14.3 | 74% / 0.52 / 57% / 16.8 | 73% / 0.58 / 49% / 53.4 |
| AVAX | 80% / 0.47 / 62% / 11.2 | 68% / 0.52 / 49% / 26.8 | 65% / 0.6 / 46% / 72.9 |
| LINK | 74% / 0.53 / 40% / 22.6 | 72% / 0.54 / 40% / 39.6 | 67% / 0.57 / 27% / 58.7 |
| INJ | 80% / 0.51 / 50% / 5.9 | 85% / 0.54 / 49% / 18.3 | 89% / 0.57 / 41% / 40.8 |
| OP | 76% / 0.49 / 48% / 12.7 | 72% / 0.5 / 51% / 9.4 | 79% / 0.54 / 46% / 23.7 |
| ARB | 70% / 0.52 / 56% / 29.9 | 62% / 0.56 / 43% / 57.7 | 71% / 0.58 / 24% / 51 |
| DOGE | 74% / 0.49 / 60% / 21.1 | 74% / 0.52 / 64% / 16.7 | 63% / 0.55 / 57% / 57.1 |
| TIA | 80% / 0.48 / 54% / 12.3 | 74% / 0.51 / 36% / 18.3 | 79% / 0.54 / 25% / 20.4 |
| APT | 78% / 0.49 / 54% / 22.5 | 72% / 0.51 / 55% / 19 | 60% / 0.55 / 59% / 46.6 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
