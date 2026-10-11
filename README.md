<p align="center">
  <img src="screenshots/bytamerfx-logo.png" width="110" alt="BytamerFX logo">
</p>

<h1 align="center">BYTAMERFX <sup>PRO</sup></h1>

<p align="center">
  <b>MetaTrader 5 Expert Advisor · Desktop Pro Terminal · Android App</b><br>
  <a href="https://www.bytamer.com">www.bytamer.com</a> · <a href="https://bytamer.com/forex">bytamer.com/forex</a>
</p>

<p align="center">
  <a href="https://bytamer.com/forex"><img alt="EA" src="https://img.shields.io/badge/MT5%20EA-v8.0.9-f7b955?style=for-the-badge&logo=metafilter"></a>
  <a href="https://bytamer.com/download/bytamerfx-terminal-setup.exe"><img alt="Windows" src="https://img.shields.io/badge/Desktop%20Terminal-v2.3.0-e8590c?style=for-the-badge&logo=windows"></a>
  <a href="https://bytamer.com/download/bytamerfx.apk"><img alt="Android" src="https://img.shields.io/badge/Android%20App-v1.8.8-3ddc84?style=for-the-badge&logo=android"></a>
  <a href="https://bytamer.com/forex"><img alt="Web" src="https://img.shields.io/badge/Web-bytamer.com%2Fforex-0d1424?style=for-the-badge&logo=googlechrome"></a>
</p>

> ⚠️ **This repository is a product showcase.** It contains documentation and screenshots
> only — **no source code and no .ex5/.mq5/.mqh files are distributed here.**
> Licensing and access: [bytamer.com/forex](https://bytamer.com/forex).

---

## Risk warning — read first

Trading leveraged CFDs, crypto, metals and indices carries a **high risk of losing money**.
BytamerFX trades **without a stop-loss** and manages losing positions with recovery layers;
during strong one-way moves the floating drawdown can become large and **an account can be
liquidated**. Past results are not a guarantee of future results. Only trade with capital you
can afford to lose. Nothing in this repository is investment advice.

---

## What it is

BytamerFX is a grid-and-recovery Expert Advisor for MetaTrader 5 (M15), with a Windows desktop
terminal and an Android app that show the same account live.

| Component | Current version | Download |
|---|---|---|
| MT5 Expert Advisor | **v8.0.9** | licensed — [bytamer.com/forex](https://bytamer.com/forex) |
| Desktop Pro Terminal (Windows) | **v2.3.0** | [bytamerfx-terminal-setup.exe](https://bytamer.com/download/bytamerfx-terminal-setup.exe) |
| Android App | **v1.8.8** | [bytamerfx.apk](https://bytamer.com/download/bytamerfx.apk) |

---

## The Expert Advisor (v8.x)

The v8 line is built on the proven v7.9.38 core, with changes driven by live-account
observation (no backtest-tuned parameters).

### Symbols and balance tiers
| Symbol | Opens new trades |
|---|---|
| BTCUSD · ETHUSD · XAUUSD | at every balance |
| USTEC | balance ≥ $500 |
| GBPUSD **or** USOIL | balance ≥ $1,000 — the one with the better 30-day account result trades |

Below a symbol's tier the EA does not open new entries on it, but **existing positions are always managed**.

### How a trade cycle works
1. **Main position (ANA)** — opened by the multi-layer signal engine (trend, momentum, RSI,
   Bollinger, ADX, candle structure, news filter, spread filter).
2. **Recovery layers (SPM)** — when the main position reaches its loss trigger, recovery layers
   are opened. **Lot sizing is a fixed, controlled sequence:** layer 1 ×1.0, layer 2 ×1.1,
   layer 3 ×1.2 … capped at ×1.5 — no martingale doubling. The same sequence applies to every
   recovery mechanism (rescue hedge, recovery boost).
3. **Opposite-direction recovery** — if all positions are on one side, or the direction vote is
   undecided, the next recovery layer opens **against** the main position to break one-sided
   accumulation. The volume cap and the high-drawdown brake never block a recovery that reduces
   net exposure; adding to the heavy side stays capped.
4. **Profit runner** — an opposite-direction recovery position is **not** closed on a
   spread-sized profit. It must clear max(profile target, 3 × its own spread cost); after that it
   is held while price keeps moving its way and closed on a 25 % pull-back from its peak
   (15 % if the candle turns against it).
5. **FIFO net settlement** — realized recovery profits accumulate in a cycle vault; when
   vault + main-position loss reaches the net target, the main position is closed and the cycle
   restarts. Losing positions are never closed in bulk.
6. **Drawdown scalp (DDS)** — an isolated small-lot scalp engine (separate magic number) that
   trades strong moves during drawdown.

### Built-in rules
- No stop-loss; no "close all" button; no automatic close-all on margin.
- Per-symbol profiles (lot tiers, triggers, targets) for crypto, metals, indices, forex, energy.
- News filter (high-impact events), live spread filter, license and account verification.
- Live sync to the BytamerFX servers for the desktop terminal and the Android app.

---

## 🖥 Desktop Pro Terminal (Windows) — v2.3.0

<p align="center">
  <img src="screenshots/pro-terminal.png" alt="BytamerFX Pro Terminal" width="100%">
</p>

- Live account, equity curve, open positions with their EA role (main / recovery / hedge / scalp)
- Broker-fed candles with the last candle updated in real time, signal and recovery panels
- Secure login (JWT); each user sees only the MT5 accounts linked to them
- Automatic updates via a version manifest
- Security: package integrity check, tamper detection and server-side blocking (see below)

## 📱 Android App — v1.8.8

<img src="screenshots/mobile_app_icon.png" width="96" align="left" style="margin-right:16px" alt="BytamerFX app icon" />

The account in your pocket: live equity and balance, open positions, closed-trade feed,
per-symbol charts, watchlist, economic calendar, news and alerts, biometric login and
in-app updates. Trade open/close notifications are verified against the server's closed-trade
history — no notification is shown for a trade that did not actually close.

<br clear="left" />

---

## Security

- **Server-side permanent block on tampering.** When the desktop terminal or the Android app
  detects tampering (modified package, debug build, developer tools), the device installation
  **and** the logged-in account are blocked on the server. Every authenticated endpoint then
  refuses the client, so reinstalling does not help.
- **Local data wipe and lock.** A blocked client deletes its local session, cache and stored
  data and shows a permanent lock screen.
- **Owner alert.** Each event is reported to the owner with device, IP and location details.
- New installations and emulators only raise an alert — they are not blocked, to avoid false
  positives for real customers.

---

## Screenshots

### MetaTrader 5 — EA dashboard overlay
<p align="center">
  <img src="screenshots/mt5_ea_dashboard.png" alt="EA dashboard on MT5" width="90%">
</p>

---

## Licensing and support

The EA, the terminal and the app are proprietary. Licenses, access and support:
**[bytamer.com/forex](https://bytamer.com/forex)** · **[www.bytamer.com](https://www.bytamer.com)**

<p align="center"><sub>© 2026 By T@MER — BytamerFX. All rights reserved.</sub></p>
