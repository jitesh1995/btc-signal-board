# BTC 15m Signal Board

A live Bitcoin signal board on 15-minute candles, with an honest accuracy scorecard.
**Study project only: no money involved, not financial advice.**

**Live site:** https://jitesh1995.github.io/btc-signal-board/

## What it does
- Every 2 seconds it reads BTC/USD candles from Coinbase's free public market data (Binance and Kraken as backups). No account or API key needed.
- A big call at the top always says **UP**, **DOWN** or **DON'T ENTER**, with the reason and a stop/target.
- Four setups are watched too: EMA cross, RSI dip, breakout and pullback.
- **100-candle scorecard:** for every past 15-minute candle, what the board said at the open versus what BTC actually did, so you can see whether it beats a coin flip.

## The rules (all public, nothing hidden)
- **Trend:** 1-hour close vs its 21 EMA, and whether that EMA is rising.
- **UP:** trend up, 9 EMA above 21 EMA on 15-minute candles, RSI between 50 and 75, price no more than 2 ATR above the 21 EMA. **DOWN** is the mirror image. Anything else: **DON'T ENTER**.
- Stop = 2 × ATR(14), target = 4 × ATR(14).
- Predictions only use candles that had already closed, so the scorecard can't peek at the future.

It's a single `index.html` file, hosted free on GitHub Pages.
