# CoinPulse Strategy Tournament — 2026-12-09

_Generated 2026-12-09T23:57:37.155Z · 14 coins · 300 samples/window · 9.8s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Shipped engine is already the best-calibrated overall.

Overall best: **live_engine** · by horizon: 7d→`ensemble` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 30.7 |
| 2 | Ensemble (GBM-t + bootstraps) | 31.8 |
| 3 | Momentum | 36.1 |
| 4 | EWMA vol, zero drift (t) | 37.0 |
| 5 | Block bootstrap | 39.8 |
| 6 | GBM (normal) | 40.2 |
| 7 | GBM + Student-t | 40.4 |
| 8 | Bootstrap (IID) | 41.6 |
| 9 | GARCH(1,1)-lite | 41.7 |
| 10 | Mean-reversion (OU) | 72.4 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Ensemble (GBM-t + bootstraps) | 54 | **80** | 87 | 0.47 | 58 | 24% | 16.8 |
| 2 | GARCH(1,1)-lite | 52 | **79** | 86 | 0.48 | 50 | 23% | 17.7 |
| 3 | Block bootstrap | 51 | **78** | 87 | 0.46 | 58 | 24% | 18.2 |
| 4 | GBM (normal) | 55 | **80** | 86 | 0.48 | 54 | 25% | 18.3 |
| 5 | GBM + Student-t | 55 | **80** | 86 | 0.49 | 51 | 24% | 18.5 |
| 6 | Momentum | 53 | **82** | 88 | 0.48 | 59 | 25% | 18.9 |
| 7 | Bootstrap (IID) | 55 | **80** | 86 | 0.47 | 58 | 24% | 19.6 |
| 8 | EWMA vol, zero drift (t) | 57 | **81** | 87 | 0.47 | 55 | 24% | 21.4 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 61 | **84** | 90 | 0.47 | 52 | — | 24.9 |
| 10 | Mean-reversion (OU) | 49 | **73** | 80 | 0.48 | 52 | 21% | 31.0 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 58 | **83** | 89 | 0.49 | 47 | — | 22.8 |
| 2 | Ensemble (GBM-t + bootstraps) | 49 | **75** | 84 | 0.48 | 52 | 35% | 24.2 |
| 3 | Momentum | 52 | **78** | 86 | 0.48 | 62 | 36% | 24.2 |
| 4 | GBM + Student-t | 49 | **75** | 84 | 0.49 | 52 | 34% | 24.4 |
| 5 | EWMA vol, zero drift (t) | 50 | **76** | 85 | 0.47 | 56 | 34% | 24.5 |
| 6 | GBM (normal) | 52 | **77** | 84 | 0.50 | 53 | 36% | 24.7 |
| 7 | Block bootstrap | 47 | **74** | 83 | 0.47 | 56 | 35% | 24.9 |
| 8 | GARCH(1,1)-lite | 47 | **75** | 84 | 0.49 | 54 | 33% | 25.7 |
| 9 | Bootstrap (IID) | 48 | **74** | 84 | 0.47 | 48 | 33% | 27.2 |
| 10 | Mean-reversion (OU) | 35 | **61** | 70 | 0.50 | 56 | 26% | 61.2 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 42 | **73** | 84 | 0.53 | 35 | — | 44.6 |
| 2 | Ensemble (GBM-t + bootstraps) | 34 | **63** | 79 | 0.52 | 39 | 60% | 54.5 |
| 3 | Momentum | 33 | **59** | 73 | 0.48 | 58 | 55% | 65.1 |
| 4 | EWMA vol, zero drift (t) | 35 | **59** | 70 | 0.52 | 52 | 49% | 65.1 |
| 5 | Block bootstrap | 29 | **53** | 68 | 0.51 | 41 | 53% | 76.2 |
| 6 | GBM (normal) | 31 | **55** | 68 | 0.55 | 40 | 50% | 77.5 |
| 7 | Bootstrap (IID) | 28 | **53** | 68 | 0.51 | 35 | 49% | 78.0 |
| 8 | GBM + Student-t | 31 | **54** | 67 | 0.54 | 43 | 49% | 78.3 |
| 9 | GARCH(1,1)-lite | 28 | **53** | 67 | 0.54 | 42 | 46% | 81.8 |
| 10 | Mean-reversion (OU) | 21 | **37** | 49 | 0.56 | 55 | 34% | 124.9 |

## Winner consistency — `live_engine` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 82% / 0.46 / 53% / 31.8 | 76% / 0.47 / 39% / 24.3 | 57% / 0.52 / 33% / 62.6 |
| ETH | 82% / 0.43 / 46% / 33.5 | 77% / 0.44 / 41% / 24.7 | 57% / 0.46 / 21% / 64.1 |
| SOL | 78% / 0.43 / 49% / 22.5 | 77% / 0.45 / 44% / 20.4 | 54% / 0.48 / 30% / 61.6 |
| BNB | 81% / 0.48 / 47% / 14.9 | 75% / 0.5 / 37% / 13 | 59% / 0.52 / 19% / 57.9 |
| XRP | 84% / 0.43 / 59% / 39.6 | 80% / 0.44 / 58% / 27.4 | 65% / 0.49 / 48% / 37.2 |
| SUI | 85% / 0.48 / 57% / 16.8 | 82% / 0.52 / 56% / 21.3 | 81% / 0.59 / 38% / 44.9 |
| AVAX | 85% / 0.5 / 54% / 24.5 | 82% / 0.53 / 39% / 20.3 | 68% / 0.6 / 25% / 58 |
| LINK | 85% / 0.48 / 36% / 19.4 | 83% / 0.49 / 38% / 13.1 | 78% / 0.53 / 27% / 30.2 |
| INJ | 84% / 0.47 / 34% / 21.8 | 93% / 0.51 / 44% / 35.4 | 89% / 0.54 / 44% / 42.4 |
| OP | 88% / 0.47 / 58% / 29.1 | 92% / 0.5 / 52% / 37.8 | 95% / 0.54 / 30% / 40.9 |
| ARB | 85% / 0.46 / 47% / 31.1 | 80% / 0.5 / 32% / 15.4 | 73% / 0.54 / 24% / 31.4 |
| DOGE | 82% / 0.48 / 70% / 27 | 86% / 0.5 / 66% / 18.1 | 70% / 0.53 / 60% / 26.6 |
| TIA | 89% / 0.46 / 50% / 22.6 | 94% / 0.49 / 51% / 28.2 | 97% / 0.54 / 25% / 36.3 |
| APT | 84% / 0.48 / 61% / 13.2 | 86% / 0.52 / 63% / 19.8 | 79% / 0.56 / 59% / 30.1 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
