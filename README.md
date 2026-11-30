# TradingView Indicators

These are free open-source TradingView indicators by [tiprolin](https://www.tradingview.com/u/tiprolin/).

## TPO Untapped nPOCs

TPO Untapped nPOCs calculates TPO profiles from 30-minute blocks and displays Point of Control levels that have not yet been revisited. It includes three profile time spans (1D, 1W, and 1M by default), tick-based row sizing, and alerts for new and tapped levels. Profiles are reconstructed from 30-minute ranges, so they can differ slightly from other Market Profile tools.

- TradingView: https://www.tradingview.com/script/lGY6gmHZ-TPO-Untapped-nPOCs/
- Source: `indicators/tpo-untapped-npocs.pine`

## Candle Volume POC

Candle Volume POC estimates the point of control of each candle from lower-timeframe volume. It builds price bins inside the candle, distributes lower-timeframe volume across the bins those candles touch, and marks the price area with the most volume. The default lower timeframe is 15 seconds. This is an approximation, because Pine Script does not provide tick-level volume-at-price data.

- TradingView: https://www.tradingview.com/script/MdpNoAsR-Candle-Volume-POC/
- Source: `indicators/candle-volume-poc.pine`

## EURUSD Swing High/Low Projection

EURUSD Swing High/Low Projection is a custom projection tool for tops and bottoms. The published description calls it Bikini Bottom, and the source indicator title is "Bikini Bottom Levels." The author says to use it only if you understand how the projection works.

- TradingView: https://www.tradingview.com/script/qP7TM1bl-EURUSD-Swing-High-Low-Projection/
- Source: `indicators/eurusd-swing-high-low-projection.pine`

## Average Price / Time

Average Price / Time calculates an anchored time-at-price average from a selected starting candle. It treats time as evenly spread across each bin candle's high-low range (1-hour candles by default) and plots the average with standard-deviation bands. It is a time-at-price measure of where price spent time.

- TradingView: https://www.tradingview.com/script/4XEXD1mQ-Average-Price-Time/
- Source: `indicators/average-price-time.pine`

## Volume Z-Score

Volume Z-Score highlights candles with statistically unusual volume. It compares each candle's volume with the average over a rolling lookback (60 candles by default) and colors candles by how many standard deviations that volume sits above or below the average, with alerts at the +1, +2, +3, -1, -2, and -3 thresholds.

- TradingView: https://www.tradingview.com/script/7WXAIH2K-Volume-Z-Score/
- Source: `indicators/volume-z-score.pine`

## Weekend High/Low Magnet

Weekend High/Low Magnet marks qualifying weekend extremes on standard time-based charts for 24/7 markets. A weekend high or low is shown only when it is also the extreme since Tuesday 00:00 UTC. The weekend window runs from Saturday 00:00 UTC until just before Sunday 17:00 America/New_York, confirmed levels extend until price touches them, and live levels can move until the FX open.

- TradingView: https://www.tradingview.com/script/epUUwyYG-Weekend-High-Low-Magnet/
- Source: `indicators/weekend-high-low-magnet.pine`

## License

The Weekend High/Low Magnet source states that it is subject to the Mozilla Public License 2.0 at https://mozilla.org/MPL/2.0/, which is TradingView's default license for open scripts. The license text is in [LICENSE](LICENSE). The other five published sources do not include a license header.
