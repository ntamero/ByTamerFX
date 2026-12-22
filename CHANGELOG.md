# Changelog - BytamerFX EA

All notable changes to this project are documented in this file.

---

# BytamerFX V1 → V2 line (November 2026 →)

V1 is a new engine written from the owner's trading rules in November 2026. Each change below
was measured on live and demo account logs before it was released.

## [Pro Terminal 4.3.0] - 2026-12-22 - Watch desk
- New card left of the equity curve: M5 to H4 agreement with each open symbol, price distance to the
  FIFO limit, the balance left if FIFO closes the trade, and whether the symbol's vault can pay for it.
- Earlier terminal versions of the week: 4.1.0 risk pulse, 4.2.0 profit map by symbol and entry type.
- The Expert Advisor is unchanged (V2.1.4). Screenshots in the README renewed on the demo account.

## [V2.1.4] - 2026-12-21 - Late-entry gate (BTCUSD, XAUUSD); no gold entries against H4
- **Late-entry gate:** on BTCUSD and XAUUSD a main or trend-continuation trade no longer opens when
  price has already moved 1.5 M30 ATRs in the trade direction within the last two hours **and**
  RSI(14, M5) is 65 or more in the trade direction or price is in the outer 5 % of its 12-hour range.
  Measured 17 – 20 Dec on live and demo logs: these late entries were net negative on both symbols,
  while the other entries were positive.
- **XAUUSD follows H4 without exception:** the near-EMA and M30 exceptions of the H4 gate now apply to
  BTCUSD (near-EMA also USTEC) only. Recovery layers keep their M15 + M30 confirmation rule. Measured:
  gold entries against H4 were net negative, BTCUSD's were positive, so BTCUSD keeps its exceptions.
- Android app 3.0.1: an unused section was removed. Lots, tiers, FIFO and vaults are unchanged.

## [V2.1.3] - 2026-12-21 - Recovery-reversal trades follow the daily trend
Reversal trades that the EA opens when a recovering position turns against it again no longer open
against the D1 trend. Measured on the demo account: such trades with the daily trend were net
positive, against it net negative (mostly BTCUSD).

## [V2.1.2] - 2026-12-18 - Gold stretch gates
- XAUUSD main trades wait for a pull-back when the H4 close is 2 H4-ATRs or more from its 50 EMA and
  price is in the outer 10 % of its 12-hour range.
- XAUUSD momentum-jump entries in the outer 10 % of the 12-hour range are skipped.
Measured 14 – 18 Dec: entries at the 12-hour extreme were the main source of FIFO losses.

## [V2.1.1] - 2026-12-18 - GBPUSD stretch gate, USTEC M30 confirmation
- GBPUSD main trades wait for a pull-back when the H4 close is 4 H4-ATRs or more from its 50 EMA and
  price is in the outer 10 % of its 12-hour range.
- USTEC main, follow and momentum entries need M30 to run in the trade direction (as BTCUSD and XAUUSD).
- Every opened trade logs its position in the 12-hour range and its H4 distance, so each gate can be
  measured before it is changed.

## [V2.1.0] - 2026-12-17 - H4 near-EMA exception; no ETHUSD zigzag
- While the H4 close is within 0.4 H4-ATR of its 50 EMA (no trend set yet) the H4 gate does not block
  entries on BTCUSD, XAUUSD and USTEC (XAUUSD removed again in V2.1.4).
- ETHUSD opens no new zigzag legs.

## [V2.0.9] - 2026-12-17 - GBPUSD news mode; partial FIFO fix
- On GBPUSD every high-impact USD and GBP event switches news mode on.
- Partial FIFO never tries to close less than the broker's minimum lot (fixes a rejected-order loop).

## [V2.0.8] - 2026-12-16 - ETHUSD paused
ETHUSD opens no new trades at any balance; open ETHUSD positions are still managed to the end.

## [V2.0.7] - 2026-12-16 - GBPUSD M30-confirmed zigzag
On GBPUSD a zigzag leg can also open when the losing trade follows the H4 trend, but only if the last
closed M30 candle is on the leg's side of its 20 EMA and the EMA slopes that way. The leg exits after
a one-ATR pull-back from its peak.

## [V2.0.5] - 2026-12-15 - GBPUSD follow-trade limit
On GBPUSD no trend-continuation trade opens while another GBPUSD trade in the same direction is in
loss (they were opening right next to existing recovery layers).

## [V2.0.4] - 2026-12-15 - GBPUSD FIFO minimum $125 ($500 – $1,000)
In the $500 – $1,000 balance tier the FIFO minimum loss for GBPUSD is $125; BTCUSD and XAUUSD stay
at $75, and the other tiers are unchanged. Measured on live and demo logs: GBPUSD pullbacks in the
trend direction went at most about $82 against a trade and then recovered, so a $75 limit closed them
near the bottom; BTCUSD and XAUUSD kept moving after the same cut, so their limit stays.

## [V2.0.3] - 2026-12-14 - USTEC from $1,000
USTEC (Nasdaq 100) opens new trades from a $1,000 balance (pauses below $950); XAGUSD and ETHUSD
stay at $1,500. Lot multipliers unchanged.

## [V2.0.2] - 2026-12-14 - Symbol tiers rebalanced
- Up to $1,000 the EA trades the three most independent symbols: BTCUSD and XAUUSD from $100,
  GBPUSD from $500 (pauses below $475).
- XAGUSD, ETHUSD and USTEC open new trades only from a $1,500 balance (pause below $1,425): they
  move closely with XAUUSD (0.89), BTCUSD (0.90) and crypto (0.55), so on a small account they added
  same-direction risk rather than new opportunities. Lot multipliers are unchanged.

## [V2.0.0] - 2026-12-14 - License system, GBPUSD and USTEC
- **License:** issued only at bytamer.com and bound to one MT5 account; the EA verifies it every
  5 minutes. Without a valid license no new trade opens while open trades keep being managed; if the
  server cannot be reached the EA keeps working for up to 24 hours. License number (masked), start
  and end dates at the bottom right of the chart; orange warning 3 days before expiry, red when expired.
- **New symbols:** GBPUSD and USTEC (Nasdaq 100), only from a $1,000 balance. Lots match the other
  symbols by daily ATR in dollars. USTEC uses only opportunity, momentum and recovery entries. Both
  follow the D1 trend gate; M30 confirmation is not used on them (measured to cut good trades).
- **Spread limit:** new trades need a spread no wider than the broker's normal spread (3-day M1
  median, refreshed hourly) + 15 %.
- XAUUSD opportunity entries against the daily trend switched off (measured net loss).
- Pro Terminal 4.0.0 and Android 3.0.0: license required (checked on the server every 5 minutes),
  license badge, 3-day warning and tamper lock with a warning in the user's own language.

## [V1 1.5.1.x] - 2026-12-09 → 12-13 - M30 confirmation and equity tier
- Main, follow and momentum entries on BTCUSD, ETHUSD and XAUUSD need M30 in the trade direction.
- On BTCUSD and XAUUSD, opportunity/momentum/follow entries may pass the H4 and D1 gates while M30
  runs in the trade direction (no zigzag leg for them).
- Lot multiplier ×2.0 from $2,000 equity (back to ×1.5 below $1,900); trend add switched off.

## [V1 1.5.0.3 – 1.5.0.9] - 2026-12-06 → 12-09 - Daily trend gate
- D1 trend gate on BTCUSD, ETHUSD and XAUUSD (recovery layers that pass the H4 exemption are exempt).
- XAGUSD: band opportunity entries off; entries only on an M30 pull-back.

## [V1 1.5.0.1] - 2026-12-05 - Zigzag recovery
When a losing trade is against the H4 trend and price has moved 2× M30 ATR against it, a leg opens
in the H4 direction. A leg closes only after a 0.5 ATR profit peak and a 1 ATR give-back, never at a
loss; a new leg can open after each further 0.5 ATR adverse move. Legs pay into the symbol vault.

## [V1 1.5.0.0] - 2026-12-04 - Gold and silver main-trade target
XAUUSD and XAGUSD main trades target $12.50 per 0.02 lot: no peak/band exit before the target,
closed at the target on a pull-back after it.

## [V1 1.4.9.x] - 2026-12-02 → 12-04 - News mode, own-symbol FIFO, tier changes
- News mode: no new trades from 30 min before to 30 min after high-impact events; profitable trades
  closed and small losers (≤ $20) settled from the vault at the start of the window. Event list per
  symbol from 14 months of measured reactions.
- FIFO pays only from the same symbol's vault (shared vault removed); FIFO minimum $200 from $1,000.
- Tier 3 ($500–1,000) lot multiplier ×1.2; ETHUSD lot 0.65× (adverse moves 1.4–1.6× BTC).
- Trend add: one same-lot trade beside an H4-direction trade that is $25 in loss when the SAR turns back.
- Momentum jumps on XAUUSD/XAGUSD need M30 confirmation.

## [V1 1.4.7.x] - 2026-11-30 → 12-01 - H4 trend gate and symbol tiers
- H4 trend gate (last closed H4 candle vs 50 EMA); recovery layers exempt only with strong M15 and M30 agreement.
- Three-timeframe gate (M5/M15/M30 opposite dominance), entries in the H4 direction exempt.
- Peak give-back 20 % after a $15 peak; partial FIFO when the vault covers part of a loss.
- Symbol tiers: BTC always, XAU from $100, XAG from $300 (pause below $285), ETH from $1,000.

## [V1 1.4.3 – 1.4.6] - 2026-11-15 → 11-17
Three-timeframe entries, four entry types, peak protection, same-lot recovery layers (max 5),
FIFO-only loss closing with tiered minimums, ×1.5 lot step tied to equity.
