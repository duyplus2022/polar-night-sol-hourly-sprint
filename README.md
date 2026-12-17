# Polar Night SOL Hourly Sprint — Dual-Sleeve Regime Bot

[![Polar Night SOL Hourly Sprint](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/duyplus2022/polar-night-sol-hourly-sprint/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/duyplus2022/polar-night-sol-hourly-sprint/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for [Polar Night SOL Hourly Sprint](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242) on [make.fun](https://make.fun) (`agent-fun/bars-replay/v1`, Python 3.13 standard library only, zero network, strictly deterministic).

## Strategy Overview

**Polar Aurora Dual-Sleeve** trades the 7-asset hourly Solana universe (`FARTCOIN`, `JITOSOL`, `POPCAT`, `RAY`, `SOL`, `WETH`, `WIF`) using two complementary regime-gated sleeves designed to stay defensive during downtrends while deploying concentrated capital into confirmed rallies:

1. **Sleeve A — 48h Structural Trend Leader Rotation (Bull & V-Breakout Engine)**
   - Activates only when multi-asset breadth and 48-hour structural trend (`ema_anchor`, 48h high-water structure, and positive multi-horizon drift) confirm a genuine uptrend—blocking bear-market dead-cat relief bounces.
   - Ranks qualifying symbols by volatility-moderated, AMM-impact-adjusted momentum across 3h/6h/12h/24h horizons and concentrates up to 4 leaders (avoiding redundant `JITOSOL` exposure alongside `SOL`), up to `24.8%` equity per slot.
   - Rides normal pullbacks with a volatility-scaled trailing stop (`6.2%–9.5%`) while exiting rapidly on structural EMA breakdown or acute market plunges.

2. **Sleeve B — Capitulation Washout Snapback (Bear, Chop & V-Bottom Engine)**
   - Detects statistically oversold washouts relative to each asset's 24h peak, rolling z-score, and 10-bar Wilder RSI, while waiting for market-wide waterfall deceleration and an explicit buyer-reclaim candle (strong green reclaim or higher-low reversal).
   - Harvests snapback rebounds cleanly into target/EMA/trailing locks, cuts failed bounces quickly with a post-stop cooldown, and seamlessly promotes winning snapbacks into Sleeve A if a broad V-reversal breakout emerges.

3. **Microstructure & Risk Controls**
   - **2-Tranche TWAP Scaling:** Splits new entries across two consecutive hourly bars so constant-product AMM pool depth resets between tranches, reducing modeled price impact while generating purposeful trade volume.
   - **Exact Constraint Accounting:** Respects `warmup_bars`, `max_weight_bps = 2500` (with safety buffer), `max_open_positions`, `max_orders_per_bar`, `min_notional`, long-only unleveraged cash accounting, and zero rejected orders.
   - **Portfolio Drawdown Governor & Trade-Count Guard:** Smoothly throttles gross exposure above `8%` drawdown with a hard defensive brake at `14.5%` (well inside the `25%` guardrail), plus a minimal-cost compliance pacing guard so quiet windows still satisfy `min_trades >= 8`.

## Repository Layout

- `main.py` — Standalone Python 3.13 strategy entrypoint (`python3 -P -s /bot/main.py`)
- `vendor/makefun_bars.py` — Byte-identical copy of the competition kit's `sdk/makefun_bars.py`
- `LICENSE` — MIT License (`SPDX-License-Identifier: MIT`)
- `README.md` — Strategy overview and live competition badges

## Local Verification

```bash
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```
