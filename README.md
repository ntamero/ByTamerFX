<p align="center">
  <img src="screenshots/bytamerfx-logo.png" width="110" alt="BytamerFX logo">
</p>

<h1 align="center">BYTAMERFX <sup>V2.1.4</sup></h1>

<p align="center">
  <b>MetaTrader 5 Expert Advisor · Desktop Pro Terminal · Android App</b><br>
  <a href="https://www.bytamer.com">www.bytamer.com</a> · <a href="https://bytamer.com/forex">bytamer.com/forex</a>
</p>

<p align="center">
  <a href="https://bytamer.com/forex"><img alt="EA" src="https://img.shields.io/badge/MT5%20EA-V2.1.4-f7b955?style=for-the-badge&logo=metafilter"></a>
  <a href="https://bytamer.com/download/bytamerfx-terminal-setup.exe"><img alt="Windows" src="https://img.shields.io/badge/Pro%20Terminal-v4.3.0-e8590c?style=for-the-badge&logo=windows"></a>
  <a href="https://bytamer.com/download/bytamerfx.apk"><img alt="Android" src="https://img.shields.io/badge/Android%20App-v3.0.1-3ddc84?style=for-the-badge&logo=android"></a>
  <a href="https://bytamer.com/forex"><img alt="Web" src="https://img.shields.io/badge/Web-bytamer.com%2Fforex-0d1424?style=for-the-badge&logo=googlechrome"></a>
</p>

> ⚠️ **This repository is a product showcase.** It contains documentation and screenshots
> only — **no source code and no .ex5/.mq5/.mqh files are distributed here.**
> Licensing and access: [bytamer.com/forex](https://bytamer.com/forex).

---

## Risk warning — read first

Trading leveraged CFDs on crypto and metals carries a **high risk of losing money**.
BytamerFX trades **without a stop-loss** and closes losing trades only through FIFO, paid from
profit already banked; during strong one-way moves the floating drawdown can become large and
**an account can be liquidated**. Past results are not a guarantee of future results. Only trade
with capital you can afford to lose. Nothing in this repository is investment advice.

---

## What it is

BytamerFX is a MetaTrader 5 Expert Advisor that trades with the H4 trend, scores the market on
M15 and confirms with M5 and M30. Winning trades are locked in near their peak; losing trades are
never sold at a loss with a stop-loss. A Windows Pro Terminal and an Android app show the same
account live.

| Component | Current version | Download |
|---|---|---|
| MT5 Expert Advisor | **V2.1.4** | licensed — [bytamer.com/forex](https://bytamer.com/forex) |
| Desktop Pro Terminal (Windows) | **v4.3.0** | [bytamerfx-terminal-setup.exe](https://bytamer.com/download/bytamerfx-terminal-setup.exe) |
| Android App | **v3.0.1** | [bytamerfx.apk](https://bytamer.com/download/bytamerfx.apk) |

<p align="center">
  <img src="screenshots/v430-komuta.jpg" alt="BytamerFX Pro Terminal command screen with the Watch desk" width="100%"><br>
  <sub>Pro Terminal command screen with the Watch desk (v4.3.0, EA V2.1.4) — demo account, 22 Dec 2026, open losses included, account details masked. One moment, not a forecast.</sub>
</p>

---

## The Expert Advisor — V2.1.4

Every rule was added after it was measured on live and demo account logs — nothing is tuned on a backtest.

### Signal and gates
- **Score:** EMA, MACD, ADX with ±DI, RSI, Stochastic, Bollinger Bands and ATR on M15. A main trade needs 55/100 or more, M5 pointing the same way and M30 not against it.
- **H4 trend gate:** when the last closed H4 candle is on the other side of its 50 EMA, no trade of any kind opens against it. On BTCUSD and USTEC the gate steps aside only while the H4 close is within 0.4 H4-ATR of the EMA (no trend set yet); on XAUUSD there is no exception.
- **D1 trend gate:** on BTCUSD, XAUUSD, GBPUSD and USTEC nothing opens against the last closed daily candle's side of its 50 EMA; recovery-reversal trades never open against it.
- **M30 trend confirmation:** main, follow and momentum entries on BTCUSD, XAUUSD and USTEC open only while M30 runs in the trade direction.
- **Late-entry gates:** on BTCUSD and XAUUSD a main or follow trade does not open when price has already moved 1.5 M30 ATRs in the trade direction within two hours and RSI is stretched (65+) or price is at the very end of its 12-hour range. GBPUSD main trades wait for a pull-back when H4 is 4 ATRs or more from its 50 EMA and price is in the outer 10 % of its 12-hour range (XAUUSD from 2 ATRs; XAUUSD momentum jumps at the range edge are skipped). On GBPUSD no follow trade opens while another GBPUSD trade in the same direction is in loss.
- **Three-timeframe gate:** nothing opens while M15, M30 or M5 clearly points the other way (pull-back entries in the H4 direction are exempt). No trade against a strong M30 trend.
- **Entry types:** main · strong-trend continuation · opportunity (band touch, Parabolic SAR turn) · momentum jump (M5 body ≥ 2× ATR; on gold and silver with M30 confirmation) · trend add (one same-lot trade beside an H4-direction trade that is $25 in loss, when the SAR turns back its way).
- **News mode:** for high-impact events that measurably moved each symbol over 14 months (Fed decisions, CPI, payrolls and PPI for all symbols; GDP, PCE, PMI and similar only where they moved it), profitable trades are closed 30 minutes before, trades down to a $20 loss are settled from the symbol's vault, and no new trade opens from 30 minutes before to 30 minutes after. On GBPUSD every high-impact USD and GBP event counts.

### Exits and recovery
- **Peak protection:** closable from $5 profit (≥ 3× spread); after a $15+ peak it closes when 20 % is given back, and always after a one- to two-ATR pull-back.
- **Gold and silver main trades:** fixed target of $12.50 per 0.02 lot — not closed before it, closed at the target on a pull-back after it.
- **Recovery layers (SPM):** up to five, same lot as the main trade, never doubled, only on full confirmation.
- **Zigzag recovery:** when a losing trade is against the H4 trend and price has moved two M30 ATRs against it, a leg opens in the H4 direction. A leg closes only after showing half an ATR of profit and giving one ATR back — never at a loss — and its profit goes to the vault that pays the loser's FIFO. On GBPUSD a leg can also open when the losing trade follows the H4 trend, but only with M30 confirmation (last M30 close on the leg's side of a sloping 20 EMA). ETHUSD opens no new legs.
- **FIFO only:** only the oldest trade can be closed in loss, and only when profit already banked on the **same symbol** covers it; if the vault covers part of it, that part of the lot is closed (never less than the broker's minimum lot). One FIFO per symbol per candle, none in the first hour after a market opens.

### Symbols and balance tiers
| Balance | Lot multiplier | FIFO minimum | Symbols that open new trades |
|---|---|---|---|
| below $100 | ×0.15 | $7.50 | BTCUSD |
| $100 – $500 | ×1.0 | $50 | BTCUSD, XAUUSD |
| $500 – $1,000 | ×1.2 | $75 ($125 for GBPUSD) | BTCUSD, XAUUSD, GBPUSD |
| $1,000 + | ×1.5 (while equity ≥ $1,000); ×2.0 from $2,000 equity | $200 | BTCUSD, XAUUSD, GBPUSD, USTEC (Nasdaq 100); from $1,500 + XAGUSD |

The base lot is automatic: each symbol's daily ATR in dollars is matched to 0.02 lot of XAUUSD.
GBPUSD pauses again only below $475, USTEC only below $950 and XAGUSD only below $1,425, so no symbol switches on and off around its threshold.
ETHUSD opens no new trades at any balance since V2.0.8; an open ETHUSD position is still managed to the end.
Existing positions are always managed, whatever the balance. On USTEC only opportunity, momentum and recovery entries are used.
New trades need a spread no wider than the broker's normal spread (3-day median) + 15 %.

### Built-in rules
- No stop-loss, no close-all, no lot doubling.
- **License:** issued only at bytamer.com, bound to one MT5 account and verified every 5 minutes. Without a valid license no new trade opens (open trades are still managed until they close); if the server cannot be reached the EA keeps working for up to 24 hours.
- License number (masked), start and end dates are shown at the bottom right of the chart; 3 days before expiry the panel turns orange with a renewal warning.

---

## Measured win rate — demo account

A high win rate by number of trades is only half the picture, so both are shown. "By money" is the share of all closed-trade profit and loss that was profit.

| Period | Closed trades | Win rate by trades | Win rate by money | Profit factor | Average win / loss |
|---|---|---|---|---|---|
| 8 Nov – 21 Dec 2026 (all) | 2,416 | 88 % | 50 % | 1.01 | $13.00 / $96.50 |
| 8 Nov – 5 Dec 2026 | 1,794 | 89 % | 52 % | 1.09 | $11.70 / $88.80 |
| 6 Dec – 21 Dec 2026 | 622 | 85 % | 47 % | 0.87 | $16.90 / $112.80 |

<sub>Demo account, MT5 history, every closed EA trade including manual and broker stop-out closes; all EA versions in each period. Not a forecast.</sub>

---

## 🖥 Desktop Pro Terminal (Windows) — v4.3.0

- **Opens only with an active license**; license number, start and end dates at the bottom right, orange warning 3 days before expiry, checked every 5 minutes

- Command screen: equity and balance curve, today since midnight, peak and deepest drawdown, success rings by trades and by money
- **Watch desk (4.3.0):** one card, left of the equity curve, for the open symbols, most urgent on top
  - M5, M15, M30, H1 and H4 arrows: the arrow is where price is heading on that timeframe, the color says whether that helps the open trade (green = same direction, red = against)
  - how much of the FIFO limit is used, how far price has to move to reach it, the balance left if FIFO closes the trade, and whether the symbol's vault can pay for it
  - equity now, distance from today's peak, today's low and high
  - it informs only: it opens and closes nothing, and a green arrow is not a promise
- **Risk pulse (4.1.0):** which way the open trades lean against the US dollar, how far each symbol alone would have to move against them to wipe the equity, and how close the FIFO-candidate trade is to its threshold compared with the symbol's vault
- **Profit map (4.2.0):** closed trades by symbol × entry type for today, 7 or 30 days — each cell shows the net result and winners / losers, with the best and the worst cell marked
- **WR page:** win rate by trades and by money, break-even win rate, average win vs average loss, profit factor, cumulative lines, day-by-day table
- Symbol cards with the EA's live score and M5 / M15 / M30 direction; hover for the radar card, click for the chart
- Analysis: daily P/L, day-and-hour heat map, results by symbol and entry type
- Signal radar, economic calendar with high-impact news alert, EA journal; automatic updates

<p align="center">
  <img src="screenshots/v430-komuta-alt.jpg" alt="Pro Terminal open trades, risk pulse and profit map" width="49%">
  <img src="screenshots/v430-analiz.jpg" alt="Pro Terminal analysis" width="49%"><br>
  <img src="screenshots/v430-wr.jpg" alt="Pro Terminal win rate page" width="49%">
  <img src="screenshots/v430-radar.jpg" alt="Pro Terminal signal radar" width="49%"><br>
  <sub>v4.3.0, demo account, 22 Dec 2026. Analysis and WR show every closed trade from 14 to 22 Dec, losing days included, across all EA versions of the period. Past results are not a guarantee of future results.</sub>
</p>

## 📱 Android App — v3.0.1

<p align="center">
  <img src="screenshots/v301-android.jpg" alt="BytamerFX Android app command screen" width="260">
  <img src="screenshots/v301-android-wr.jpg" alt="BytamerFX Android app win rate section" width="260"><br>
  <sub>v3.0.1, app screens with recorded demo-account data, 22 Dec 2026, account details masked. The 7-day period on the right won 89 % of its trades and still lost money.</sub>
</p>

- The same command screen with success rings by trades and by money, symbol cards with the H4 gate
- WR section: win rate by trades and by money, break-even rate, average win and loss, profit factor
- Open trades with their role (main, recovery, trend add, zigzag), closed-trade feed, analysis and signals
- Market watch, charts, news and calendar
- Biometric login and in-app updates
- **Opens only with an active license**; license badge at the bottom right, orange warning 3 days before expiry

---

## Security

- **Sealed desktop app.** The Pro Terminal loads only from its own integrity-checked package; Node mode, inspector and `NODE_OPTIONS` switches are disabled.
- **Server-side permanent block on tampering.** When the terminal or the Android app detects tampering (modified package, debug build, developer tools), the installation **and** the logged-in account are blocked on the server; every authenticated endpoint refuses the client, so reinstalling does not help.
- **Local data wipe and lock.** A blocked client deletes its local session, cache and stored data and shows a permanent lock screen.
- **Warning in the user's own language.** The locked app shows, in 13 languages, that the IP address, IP-based location and device details were recorded and sent to the owner, and that legal action will follow ([License Agreement](https://bytamer.com/terms)).
- **License enforced on the server.** Accounts without an active license get no data, so old or copied app versions do not work either.
- **Owner alert.** Each event — tampering or unlicensed use — is reported to the owner in real time.
- **Private by design.** Users see only the MT5 accounts linked to them; public pages show market prices only.

---

## Licensing and support

The EA, the terminal and the app are proprietary. Information and sales: [t.me/ByTamer](https://t.me/ByTamer) · [info@bytamer.com](mailto:info@bytamer.com)

Licenses, access and support:
**[bytamer.com/forex](https://bytamer.com/forex)** · **[License Agreement](https://bytamer.com/terms)** · **[www.bytamer.com](https://www.bytamer.com)**

<p align="center"><sub>© 2026 By T@MER — BytamerFX. All rights reserved.</sub></p>
