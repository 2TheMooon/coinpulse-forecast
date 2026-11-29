# CoinPulse Strategy Tournament — 2026-11-29

_Generated 2026-11-29T17:32:13.211Z · 14 coins · 300 samples/window · 14.9s_

## 🏆 Recommendation: **KEEP → `live_engine`**

> Best challenger (EWMA vol, zero drift (t)) does not beat the shipped engine by the required 3-point margin.

Overall best: **ewma_t_zero** · by horizon: 7d→`momentum` · 14d→`live_engine` · 30d→`live_engine`

> Calibration target: 80% band contains ~80% of realized prices, mean PIT ~0.50.
> `score` = |cov50−50| + |cov80−80| + |cov90−90| + 200·|PIT−0.5|  (lower = better).

## Overall ranking (mean score across horizons)

| Rank | Strategy | mean score |
|---|---|---|
| 1 | EWMA vol, zero drift (t) | 31.8 |
| 2 | Shipped engine (forecast.js) _(shipped)_ | 32.1 |
| 3 | Momentum | 33.2 |
| 4 | Ensemble (GBM-t + bootstraps) | 35.0 |
| 5 | Block bootstrap | 38.9 |
| 6 | Bootstrap (IID) | 43.2 |
| 7 | GBM (normal) | 44.0 |
| 8 | GBM + Student-t | 44.4 |
| 9 | GARCH(1,1)-lite | 46.1 |
| 10 | Mean-reversion (OU) | 70.2 |

## 7-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Momentum | 52 | **78** | 85 | 0.50 | 57 | 25% | 16.2 |
| 2 | Ensemble (GBM-t + bootstraps) | 49 | **77** | 84 | 0.51 | 47 | 23% | 16.7 |
| 3 | Block bootstrap | 50 | **75** | 84 | 0.50 | 53 | 23% | 17.7 |
| 4 | EWMA vol, zero drift (t) | 51 | **78** | 85 | 0.50 | 54 | 24% | 18.5 |
| 5 | GBM + Student-t | 51 | **77** | 84 | 0.52 | 51 | 24% | 20.2 |
| 6 | GBM (normal) | 55 | **78** | 85 | 0.52 | 52 | 24% | 20.8 |
| 7 | GARCH(1,1)-lite | 49 | **75** | 84 | 0.51 | 48 | 23% | 20.9 |
| 8 | Bootstrap (IID) | 51 | **76** | 83 | 0.51 | 52 | 23% | 21.6 |
| 9 | Shipped engine (forecast.js) _(shipped)_ | 62 | **85** | 90 | 0.50 | 51 | — | 22.8 |
| 10 | Mean-reversion (OU) | 46 | **70** | 80 | 0.52 | 54 | 20% | 33.1 |

## 14-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 58 | **82** | 89 | 0.53 | 47 | — | 25.4 |
| 2 | Momentum | 47 | **73** | 83 | 0.51 | 57 | 36% | 26.2 |
| 3 | EWMA vol, zero drift (t) | 49 | **74** | 83 | 0.52 | 52 | 33% | 26.5 |
| 4 | Block bootstrap | 47 | **73** | 81 | 0.53 | 53 | 34% | 30.1 |
| 5 | Bootstrap (IID) | 47 | **72** | 82 | 0.53 | 47 | 33% | 31.0 |
| 6 | Ensemble (GBM-t + bootstraps) | 47 | **71** | 82 | 0.54 | 50 | 33% | 32.6 |
| 7 | GBM (normal) | 48 | **73** | 82 | 0.55 | 48 | 34% | 32.6 |
| 8 | GBM + Student-t | 48 | **72** | 81 | 0.55 | 50 | 33% | 35.1 |
| 9 | GARCH(1,1)-lite | 45 | **72** | 81 | 0.55 | 54 | 32% | 36.2 |
| 10 | Mean-reversion (OU) | 40 | **63** | 72 | 0.56 | 57 | 24% | 58.8 |

## 30-day horizon

| Rank | Strategy | cov50 | cov80 | cov90 | mean PIT | dir % | width | score |
|---|---|---|---|---|---|---|---|---|
| 1 | Shipped engine (forecast.js) _(shipped)_ | 46 | **76** | 85 | 0.59 | 35 | — | 48.0 |
| 2 | EWMA vol, zero drift (t) | 42 | **66** | 76 | 0.56 | 50 | 49% | 50.4 |
| 3 | Ensemble (GBM-t + bootstraps) | 38 | **68** | 80 | 0.58 | 37 | 58% | 55.5 |
| 4 | Momentum | 34 | **62** | 75 | 0.51 | 53 | 55% | 57.2 |
| 5 | Block bootstrap | 34 | **60** | 72 | 0.58 | 40 | 50% | 69.0 |
| 6 | Bootstrap (IID) | 32 | **59** | 70 | 0.58 | 37 | 47% | 77.1 |
| 7 | GBM + Student-t | 34 | **60** | 71 | 0.61 | 41 | 48% | 77.9 |
| 8 | GBM (normal) | 34 | **59** | 71 | 0.61 | 38 | 49% | 78.6 |
| 9 | GARCH(1,1)-lite | 31 | **59** | 71 | 0.60 | 43 | 45% | 81.1 |
| 10 | Mean-reversion (OU) | 26 | **44** | 53 | 0.61 | 57 | 27% | 118.7 |

## Winner consistency — `ewma_t_zero` per coin (cov80 / PIT / dir / score)

| Coin | 7d | 14d | 30d |
|---|---|---|---|
| BTC | 80% / 0.5 / 52% / 14.2 | 72% / 0.52 / 55% / 21.3 | 60% / 0.57 / 48% / 66.4 |
| ETH | 78% / 0.5 / 50% / 20.1 | 70% / 0.51 / 45% / 28.9 | 54% / 0.54 / 44% / 75 |
| SOL | 72% / 0.48 / 44% / 25 | 62% / 0.48 / 55% / 41.6 | 57% / 0.54 / 49% / 78.5 |
| BNB | 80% / 0.52 / 46% / 6.8 | 77% / 0.55 / 53% / 28.4 | 59% / 0.59 / 43% / 81.1 |
| XRP | 82% / 0.46 / 58% / 18.3 | 77% / 0.45 / 60% / 26.5 | 59% / 0.49 / 62% / 48.5 |
| SUI | 76% / 0.49 / 56% / 13 | 72% / 0.5 / 57% / 14.2 | 71% / 0.56 / 52% / 28 |
| AVAX | 84% / 0.48 / 64% / 18.9 | 72% / 0.51 / 53% / 29 | 65% / 0.6 / 56% / 56.6 |
| LINK | 72% / 0.55 / 56% / 22.4 | 72% / 0.57 / 51% / 29 | 63% / 0.61 / 40% / 71.7 |
| INJ | 80% / 0.54 / 50% / 11.5 | 79% / 0.6 / 36% / 25.4 | 76% / 0.64 / 38% / 44.8 |
| OP | 78% / 0.48 / 54% / 17.6 | 79% / 0.5 / 57% / 8.7 | 81% / 0.53 / 52% / 22.2 |
| ARB | 72% / 0.53 / 54% / 29.4 | 66% / 0.57 / 53% / 51.9 | 70% / 0.61 / 49% / 49.1 |
| DOGE | 78% / 0.45 / 58% / 20.6 | 74% / 0.45 / 55% / 25.3 | 67% / 0.49 / 62% / 36.4 |
| TIA | 84% / 0.5 / 58% / 14.5 | 83% / 0.53 / 49% / 22.7 | 78% / 0.58 / 48% / 20.7 |
| APT | 74% / 0.47 / 52% / 26.1 | 81% / 0.47 / 47% / 17.7 | 67% / 0.5 / 59% / 26.7 |

Coins: BTC (coinbase), ETH (coinbase), SOL (coinbase), BNB (coinbase), XRP (coinbase), SUI (coinbase), AVAX (coinbase), LINK (coinbase), INJ (coinbase), OP (coinbase), ARB (coinbase), DOGE (coinbase), TIA (coinbase), APT (coinbase)
