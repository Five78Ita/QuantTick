# QuantTick

> **Status: Work In Progress (WIP)** — Application is currently under active development. Documentation, examples, and NuGet packages will be published here soon.

**QuantTick** is a **100% AI Friendly** multi-exchange algorithmic trading SDK for **.NET 10** (`net10.0-windows`) designed for quantitative traders and C# developers.
Built over 5 years of R&D, **QuantTick** is a real-time algorithmic trading engine and native WinForms desktop workstation.

---

## Contents

- [4+ Years of 24/7 Live Production & High-Throughput Architecture](#-4-years-of-247-live-production--high-throughput-architecture)
  - [Best Orders Filters Optimizer (Included in Free & Pro)](#-best-orders-filters-optimizer-included-in-free--pro)
- [Core Innovations](#core-innovations)
- [Key Features](#key-features)
- [Editions](#editions)
- [Developer Experience & C# Strategy API](#developer-experience--c-strategy-api)
- [Built-in Technical Indicators (100 Native Indicators)](#built-in-technical-indicators-100-native-indicators)
- [Streaming Order Book (20 Levels @ 1000ms or 100ms)](#streaming-order-book-20-levels--1000ms-or-100ms)
- [Quick Preview (Upcoming API)](#quick-preview-upcoming-api)
- [Security & Zero-Trust Network Isolation](#security--zero-trust-network-isolation)

## 🛡️ 4+ Years of 24/7 Live Production & High-Throughput Architecture

While the public SDK packaging and modern UI are currently being finalized, QuantTick's core execution engine has been running continuously 24/7 in live production for over 4 years. Every architectural safeguard—from massive stream multiplexing to order book synchronization—was forged under real market volatility:

- **Dynamic Market-Wide Coverage (~500 Pairs) & Continuous Auto-Rotation (Up to 1024 Real-Time Streams):** Engineered to handle up to 1024 simultaneous real-time WebSocket streams with near-zero CPU overhead. Rather than locking you into a static watchlist, QuantTick scans ~350+ dormant pairs in lightweight Raw Mode alongside your active Real-Time Streaming slots (e.g., 142 pairs across 6 timeframes + live 20-level Order Books):

  - **Staggered Multi-Timeframe Raw Evaluation:** Each dormant Raw pair runs on its own independent 1-hour internal timer—preventing synchronized API request spikes—and refreshes its historical klines across all active timeframes before being scored via your custom C# ranking logic (CalculateSymbolAverage()).

  - **Real-Time Streaming & Instant Demotion:** Active Streaming pairs are evaluated continuously in real time. The exact moment a coin loses its qualifying score, it is immediately demoted back to Raw Mode (starting a fresh 1-hour timer cycle), freeing up its WebSocket slot for surging pairs. If all Streaming slots are full, incoming high-scoring coins automatically displace the lowest-ranked active pair.

  - **Order-Aware Lifecycle Protection:** QuantTick never demotes a Streaming pair while an order is open—guaranteeing uninterrupted 500ms position management (ManageOpenOrdersAsync()) until exit, after which the coin is immediately routed to Raw Mode if it no longer qualifies.

  - **Instant Golden & Blocked Overrides:** You retain full manual control at all times. Flagging any coin as Golden immediately pins it to permanent Real-Time Streaming (bypassing ranking thresholds), while flagging a coin as Blocked instantly locks it out of Streaming (keeping it in lightweight hourly Raw data sync)—with state transitions applied immediately at runtime without restarting the engine.

  - **Self-Tuning AutoAverage Mode:** Optionally enable AutoAverage to let the engine dynamically recalibrate the qualifying Average threshold every minute based on live market activity—automatically loosening the filter during quiet markets so your Streaming slots never sit idle, and tightening it during high-volatility surges to maintain an optimal number of active streams within your safe bandwidth margin.

---

### ⚡ Best Orders Filters Optimizer (Included in Free & Pro)
Best Filters is a high-speed companion utility bundled with both the Free and Pro editions of QuantTick. It scans ~1.8 billion filter combinations across your historical orders in under 30 minutes to find the exact settings that maximize net profit—featuring hardware-calibrated time estimates, full pause/resume persistence, and real-time sync that automatically updates QuantTick's order report as new best results are found.

---

## Core Innovations

1. **Dual-Instance Adaptive Sync**: Run two synchronized instances (Shadow Simulation and Execution Engine) to test strategies with zero capital risk and automatically update filters based on market conditions.
2. **MAE Stop Loss & Filter Optimizer**: Utilize Maximum Adverse Excursion metrics and multidimensional filters to calculate optimal stop-loss percentages and apply it with one click.
3. **24/7 Unattended Reliability**: Features a dedicated WatchDog process for ordered state recovery (active orders, golden coins, raw watchlists, and blocked coins), automatic dual-internet failover, and multi-layer safety guards.
4. **Emergency Panic Close (Kill Switch)**: Thread-safe global liquidation method (`PanicClose()`) that immediately closes all open positions across active bots in case of market anomalies or sudden crashes.

---

## Key Features

- **Multi-Exchange Connectivity:** Native support for **Binance**, **Kraken**, **OKX**, **Crypto.com** and **Nexo** real-time market streams and order execution.
- **Built-in WinForms Dashboard:** Ready-to-use desktop interface with live charts, multi-timeframe monitoring, strategy controls, and execution logs.
- **Zero-Friction Strategy API:** Define your own technique `enum`, inherit from `TradingStrategy`, and implement clean C# logic with full IntelliSense support.
- **Built-in Technical Indicators:** Fast, null-safe access to klines, multi-timeframe EMAs, and standard technical indicators directly inside your strategy.
- **Debug & Paper Trading Mode:** Test strategies locally with single-thread debug mode or full multi-exchange simulation before going live.

## Editions

| Feature | Free Edition | Pro Edition |
| :--- | :---: | :---: |
| Built-in WinForms UI & Live Charts | Yes | Yes |
| Custom C# Strategy Development & Debug | Yes | Yes |
| Paper Trading / Simulation | Yes | Yes |
| Live Order Execution (`Buy` / `Sell`) | — | Yes |
| Best Orders Filters Optimizer (~1.8B combinations) | Yes | Yes |
| Geometric Trend Slope Analytics (`Slope()` on Klines & EMAs) | Yes | Yes |
| Crossover Detection & Angle Analytics (`CrossIndex()`) | Yes | Yes |
| Emergency Global Kill Switch (`PanicClose`) | Yes | Yes |
| 100 Native Technical Indicators | Yes | Yes |
| Real-Time WebSocket Streaming (Klines & 20-Level Order Book) | BTC Only | All Coins |

> **Free vs. Pro Market Data Feed:** In the **Free Edition**, live real-time WebSocket streaming (klines and 20-level Order Book) is active exclusively for **BTC**, while all other symbols run on a **simulated 1-minute kline feed with a 24-hour delay**—ideal for strategy prototyping, backtesting, and paper simulation. Upgrading to the **Pro Edition** unlocks full real-time WebSocket streaming, live Order Book depth, and live order execution across all supported symbols and Exchanges.

## Developer Experience & C# Strategy API

- **Zero-Friction Architecture**: Inherit from `TradingStrategy` and implement core override methods (`CalculateSymbolAverage`, `Analyze`, and `ManageOpenOrdersAsync`).
- **Null-Safe by Design & Fluent Syntax**: Out-of-range Kline queries return `EmptyKline` safely; chain indicators fluently (e.g., `GetKline(index).Ema(EmaPeriod.Ema60)`).
- **100% AI-Friendly Strategy Architecture**: Designed from the ground up so LLMs (ChatGPT, Claude, Gemini) can generate valid, compile-ready C# strategies on the first try—thanks to self-contained `TradingStrategy` overrides, sensible default parameters on all 100 indicators, zero boilerplate, and null-safe `EmptyKline` / `IndicatorSeries` returns.
- **Multi-Exchange Connectivity**: Real-time streams and Spot Market execution for Binance, Kraken, OKX, and Crypto.com & Nexo.
- **Geometric Trend & Crossover Analytics**: Zero-allocation extension methods returning real degrees—measure outlier-filtered trend angles (`Slope()` in `[-90°, +90°]`) and detect timeframe-validated crossovers with exact intersection angles (`CrossIndex(...)` in `[0°, 90°]`).
- **Dynamic Live Order Adjustments**: Combine percentage-based (`IncrementTakeProfitAndStopLossPercent`) and fixed-price (`IncrementTakeProfitAndStopLossPrice`) TP/SL steps infinitely on open positions without cumulative rounding drift.
- **Market & Limit Order Execution (`RequestBuyMarket` / `RequestBuyLimit`)**: Submit immediate Market entries or precision-rounded Limit orders with mandatory expiration timeouts, optional per-order position sizing (`size`), and automatic exchange filter/capability verification—cleaning up unfilled expired Limit orders safely without polluting trade reports.  
- **Unified Multi-Exchange Order Execution & Partial-Fill Reconciliation (`Buy` & `Sell`):** Deterministic order lifecycle management across **Binance**, **Kraken**, **OKX**, **Crypto.com**, and **Nexo** (`Filled`, `PartiallyFilled`, and `Rejected` states). Automatically verifies post-trade execution fills, cancels unfilled Limit remainders on partial buys, handles sub-minimum dust residuals on partial exits while scaling active positions proportionally across memory and SQLite persistence, and triggers single-shot critical email alerts on failed liquidations.

---

## Built-in Technical Indicators (100 Native Indicators)

QuantTick ships with **100 zero-dependency, on-demand cached technical indicators** engineered in native C# (`decimal` precision). Indicators are computed lazily only when queried and cached per kline tick—delivering near-zero CPU overhead across dozens of concurrent bots.

> **Mathematically Verified Precision:** All 100 native indicators (plus dynamic EMAs) are certified via an automated C# validation suite across 1,000-kline OHLCV datasets against **TradingView (Pine Script)** standard formulas and the **Skender.Stock.Indicators** quantitative reference library achieving **< 0.001%** (`0.00000%` on standard series) maximum deviation, strict domain bound enforcement, and zero repainting guarantees on closed klines, while keeping the distributed runtime 100% dependency-free.

| Category | Included Indicators (100 Total) |
| :--- | :--- |
| **Trend & Moving Averages (17)** | `EMA`, `SMA`, `WMA`, `HMA` (Hull), `DEMA`, `TEMA`, `KAMA` (Kaufman Adaptive), `VWMA`, `LinearRegression` (`.Value`, `.Slope`), `ALMA` (Arnaud Legoux), `McGinleyDynamic`, `ZLEMA` (Zero-Lag), `FRAMA` (Fractal Adaptive), `VIDYA` (Chande Variable Index), `T3` (Tillson), `SMMA` (Smoothed), `JMA` (Jurik) |
| **Directional Trend & Structure (8)** | `SuperTrend` (`.Value`, `.Direction`, `.IsBullish`), `SuperTrendRsi` (`.Value`, `.Direction`, `.IsBullish`), `ADX` (`.Adx`, `.PlusDi`, `.MinusDi`), `Ichimoku` (`.Tenkan`, `.Kijun`, `.SenkouA`, `.SenkouB`, `.Chikou`), `ParabolicSar`, `Aroon` (`.Up`, `.Down`, `.Oscillator`), `Vortex` (`.ViPlus`, `.ViMinus`, `.IsBullish`), `ElderImpulse` (`-1` bearish, `0` neutral, `+1` bullish) |
| **Momentum & Oscillators (21)** | `RSI`, `ConnorsRsi`, `Stochastic` (`.K`, `.D`), `StochRsi` (`.K`, `.D`), `MACD` (`.Macd`, `.Signal`, `.Histogram`), `CCI`, `WilliamsR`, `ROC`, `MFI`, `UltimateOscillator`, `AwesomeOscillator`, `TRIX` (`.Trix`, `.Signal`), `TSI` (`.Tsi`, `.Signal`), `ChoppinessIndex`, `SchaffTrendCycle`, `KST` (`.Kst`, `.Signal`, `.Histogram`), `CoppockCurve`, `DPO` (Detrended Price Oscillator), `BalanceOfPower`, `ElderRay` (`.BullPower`, `.BearPower`), `RVI` (`.Rvi`, `.Signal`) |
| **Volatility, Bands & Stops (17)** | `StdDev`, `TrueRange`, `ATR`, `NATR` (Normalized ATR %), `HistoricalVolatility`, `ChaikinVolatility`, `UlcerIndex`, `BollingerBands` (`.Upper`, `.Middle`, `.Lower`, `.Bandwidth`, `.PercentB`), `KeltnerChannels`, `DonchianChannels`, `AtrBands` (`.Upper`, `.Middle`, `.Lower`), `AccelerationBands` (`.Upper`, `.Middle`, `.Lower`), `PriceChannelWidth`, `StandardError`, `StarBands` (`.StarcUpper`, `.StarcLower`), `ChandelierExit` (`.LongStop`, `.ShortStop`), `MassIndex` |
| **Volume & Liquidity Flow (16)** | `VolumeSma`, `RelativeVolume`, `RollingVwap`, `SessionVwap` (00:00 UTC daily reset), `AnchoredVwap`, `VwapBands` (`.Upper`, `.Vwap`, `.Lower`), `OBV`, `CMF` (Chaikin Money Flow), `TwiggsMoneyFlow`, `ADL` (Accumulation/Distribution), `ChaikinOscillator`, `KlingerOscillator` (`.Kvo`, `.Signal`, `.Histogram`), `EaseOfMovement`, `VolumeOscillator`, `PriceVolumeTrend`, `NegativeVolumeIndex`, `PositiveVolumeIndex`, `ForceIndex`, `VolumeDelta`, `CumulativeVolumeDelta` |
| **Levels, Market Structure & Statistical (21)** | `HighestHigh`, `LowestLow`, `ZScore`, `PivotPoints` (`.Pivot`, `.R1..R3`, `.S1..S3`), `CamarillaPivots` (`.Pivot`, `.R1..R4`, `.S1..S4`), `FibonacciPivots` (`.Pivot`, `.R1..R3`, `.S1..S3`), `WoodiePivots` (`.Pivot`, `.R1..R2`, `.S1..S2`), `MarketFacilitationIndex` (`.Bwmfi`, `.State`), `FractalDimensionIndex`, `HurstExponent`, `LinearRegressionRSquared`, `LinearRegressionForecast`, `PercentRank`, `PriceTypes` (`.Median`, `.Typical`, `.Weighted`), `HeikinAshi` (`.Open`, `.High`, `.Low`, `.Close`, `.IsBullish`), `ZigZag` (`.PivotValue`, `.Direction`, `.LastPivotPrice`) |

> **Operational Notes:**
> * **Ichimoku Cloud:** `SenkouA` and `SenkouB` are aligned to the calculation kline index. To read the cloud plotted above the current price, query `idx - 26`.
> * **ZigZag:** The active last pivot updates dynamically until price reverses by at least `deviationPercent`, while confirmed prior pivots remain fixed.
> * **AnchoredVwap:** `anchorIndex` references the absolute kline index within the underlying timeframe snapshot (`0` = oldest kline in buffer), ensuring identical output across `GetAnchoredVwap(idx, anchorIndex)`, `GetAnchoredVwapRange(...)`, and `GetLatestKlines(count).AnchoredVwap(anchorIndex)`.
> * **Discrete / Multi-Level Indicators:** Pure multi-level structures (`PivotPoints`, `CamarillaPivots`, `FibonacciPivots`, `WoodiePivots`, `PriceTypes`, `HeikinAshi`, `ZigZag`) and discrete state classifiers (`ElderImpulse`) return single-kline values/structs and intentionally do not expose `.Range`, `.Slope()`, or `.CrossIndex()` series overloads.

## Streaming Order Book (20 Levels @ 1000ms or 100ms)

Every streaming bot automatically maintains a lock-free, real-time **20-level Partial Order Book snapshot** (`Bids` & `Asks`) pushed every **1000ms** (default value; adjustable to 100ms) with **zero REST API weight overhead** available for both the active strategy symbol and **`BtcData`**.

| Method / Property | Description |
| :--- | :--- |
| `GetOrderBook()` | Returns the atomic `OrderBookSnapshot` (`.Bids`, `.Asks`, `.HasData`, `.UpdatedAtUtc`, `.MidPrice`). |
| `GetOrderBookBids()` / `GetOrderBookAsks()` | Direct access to the 20 sorted `OrderBookLevel` entries (`.Price`, `.Quantity`, `.TotalUsd`). |
| `GetBestBid()` / `GetBestAsk()` | Top-of-book highest bid and lowest ask prices. |
| `GetSpread()` / `GetSpreadPercent()` | Real-time bid-ask spread in quote currency and percentage (ideal for illiquidity filters). |
| `GetOrderBookImbalance(levels = 5)` | Buy vs. sell pressure ratio in `[-1..+1]` (`> 0` bullish pressure, `< 0` bearish pressure). |
| `GetBidVolume(levels = 10)` / `GetAskVolume(levels = 10)` | Cumulative USD liquidity across the top $N$ bid/ask levels. |
| `GetBidWall(levels = 20)` / `GetAskWall(levels = 20)` | Detects the single `OrderBookLevel` with the largest USD liquidity wall. |

### 3 Interchangeable Query Styles (Active Symbol & `BtcData` Multi-Timeframe)
1. **Direct Strategy / `BtcData` Methods:** `GetRsi(idx)`, `GetRsiRange(count: 10)`, `BtcData.GetSuperTrend(TimeFrame.TF_1Hour, idx)`
2. **Fluent on a Single Kline:** `GetKline(idx).Rsi(14)`, `BtcData.GetKline(TimeFrame.TF_1Hour, idx).BollingerBands()`
3. **Fluent on Kline Lists (Chainable with `.Slope()` & `.CrossIndex()`):** `GetLatestKlines(20).Rsi(14).Slope()`, `BtcData.GetLatestKlines(TimeFrame.TF_15Mins, 100).VolumeSma().Slope()`

## Quick Preview (Upcoming API)

```csharp
//============================================================================
//QuantTick SDK - QUICK START TEMPLATE
//============================================================================

using Binance.Net.Interfaces;
using QuantTick;
using static QuantTick.StrategyKline;

namespace MyCustomBot
{
    // 1. Define your custom technique identifiers.
    //    Each enum member is automatically synchronized with the QuantTick UI and database.
    public enum CustomTechniques
    {
        DemoTechniqueA = 1,
        DemoTechniqueB = 2
    }

    internal static class Program
    {
        [STAThread]
        private static void Main()
        {
            // 2. Start the QuantTick engine binding your strategy class and your techniques enum.
            //    Use licenseKey: null for Free mode (paper/simulation), or provide your Pro key.

            /////////////////////////////////////////////////////////////////////////////////////
            //                                                                                 //
            //                                VERY IMPORTANT!!!                                //
            //                                                                                 //
            /////////////////////////////////////////////////////////////////////////////////////

            // Optional parameter 'debugMode' (default: false):
            // When set to 'true', QuantTick enters single-threaded Debug Mode to make breakpoint navigation easy and predictable:
            //   1. Disables multi-threading and streams ONLY BTC (no other symbols are downloaded from Binance).
            //   2. Bypasses overall Market health and BTC stability checks.
            //   3. Immediately triggers your strategy methods so you can step through Analyze() and ManageOpenOrdersAsync() right away.
            // Always keep 'debugMode: false' (or omit it) for normal simulation or real live trading.

            QuantTickEngine.Run<MyStrategy, CustomTechniques>(debugMode: true);
        }
    }

    // 3. Implement your strategy by inheriting from TradingStrategy.
    //    NOTE ON LIFECYCLE: A fresh instance of this class is executed on each evaluation cycle.
    //    Do NOT rely on private instance fields to store state across ticks or restarts.
    public class MyStrategy : TradingStrategy
    {
        // ====================================================================
        // A. OPTIONAL - CUSTOM SYMBOL SCORE (RAW <-> STREAMING FILTER)
        // ====================================================================
        // Executed when "Custom Symbol Average" is enabled in the UI parameters.
        // Default active timeframe here is TimeFrame.TF_1Hour (can inspect parallel timeframes via optional parameter).
        // Determines whether the symbol can remain in streaming mode
        public override decimal CalculateSymbolAverage()
        {
            // Read-only access to symbol name, current price, average and daily percentage:
            string symbolName = Data.Symbol;
            decimal lastPrice = Data.CurrentPrice;
            decimal symbolAvg = Data.Average;
            decimal dailyPercentage = Data.Daily;

            // Retrieve the last 20 closed 1-hour klines (set includeOpenKline: true to include the live bar):
            IReadOnlyList<IBinanceKline> recentKlines = GetLatestKlines(count: 20, includeOpenKline: false);
            if (recentKlines.Count < 20)
            {
                return 0m;
            }

            // Write your code here to calculate the symbol average as you prefer.

            /////////////////////////////////////////////////////////////////////////////////////
            //                                                                                 //
            //                                VERY IMPORTANT!!!                                //
            //                                                                                 //
            /////////////////////////////////////////////////////////////////////////////////////

            decimal average = 1.2m; //Just an example

            // Return a numeric score (min 0.5m, max 2.5m) evaluated against the global threshold
            // to route the coin into real-time Streaming (when met) or Raw mode.

            return average;
        }

        // ====================================================================
        // B. OPTIONAL EVALUATION TRIGGERING
        // ====================================================================
        // Executed on each market update for the active symbol and timeframe.
        public override bool CanTrigger()
        {
            //Add your custom logic here to check global conditions before allowing triggers. 
            return true;
        }

        // ====================================================================
        // C. ENTRY SIGNAL EVALUATION
        // ====================================================================
        // Executed on each market update for the active symbol and timeframe.
        public override void Analyze()
        {
```

<details>
<summary><b>Click to expand 100 Native Technical Indicators C# Examples</b></summary>

```csharp
#region TECHNICAL INDICATORS EXAMPLES (100 NATIVES + RANGE, SLOPE & CROSSOVER)

            int idx = GetKlinesIndexMax() - 2;                             // Last closed kline (use GetKlinesIndexMax() - 1 for the current open kline)
            if (idx >= 0)
            {
                var priceRange = GetKlinesRange(10, 10);                   // Base klines close series for crossover & slope checks

                                                                           // --- 1. TREND & MOVING AVERAGES (Continuous series for Slope & CrossIndex) ---

                var emaRange = GetEmaRange(EmaPeriod.Ema14, count: 10);                                                               // 1. EMA series (requires period enabled in ActiveEmas)
                var smaRange = GetSmaRange(count: 10, period: 20);                                                                    // 2. Simple Moving Average series
                var wmaRange = GetWmaRange(count: 10, period: 20);                                                                    // 3. Weighted Moving Average series
                var hmaRange = GetHmaRange(count: 10, period: 20);                                                                    // 4. Hull Moving Average series (low lag)
                var demaRange = GetDemaRange(count: 10, period: 20);                                                                  // 5. Double Exponential Moving Average series
                var temaRange = GetTemaRange(count: 10, period: 20);                                                                  // 6. Triple Exponential Moving Average series
                var kamaRange = GetKamaRange(count: 10, period: 10, fastPeriod: 2, slowPeriod: 30);                                   // 7. Kaufman Adaptive Moving Average series
                var vwmaRange = GetVwmaRange(count: 10, period: 20);                                                                  // 8. Volume Weighted Moving Average series
                var linRegRange = GetLinearRegressionRange(count: 10, period: 14);                                                    // 9. Linear Regression series (also GetLinearRegression(idx).Slope)

                decimal hmaAngle = hmaRange.Slope();                                                                                  // Trend angle in degrees [-90°, +90°]
                int maCrossIdx = temaRange.CrossIndex(smaRange, out decimal maCrossAngle, CrossDirection.Above);                      // Bullish crossover index & angle

                                                                           // --- 2. DIRECTIONAL TREND & STRUCTURE ---
                var superTrend = GetSuperTrend(idx, atrPeriod: 10, multiplier: 3m);                                                   // 10. SuperTrend point value (.Value, .Direction, .IsBullish)
                var superTrendRange = GetSuperTrendRange(count: 10, atrPeriod: 10, multiplier: 3m);
                int stFlipIdx = priceRange.CrossIndex(superTrendRange, out decimal stCrossAngle, CrossDirection.Above);               // Price crossing above SuperTrend

                var adx = GetAdx(idx, period: 14);                                                                                    // 11. ADX point value (.Adx, .PlusDi, .MinusDi)
                var plusDiRange = GetPlusDiRange(count: 10, period: 14);
                var minusDiRange = GetMinusDiRange(count: 10, period: 14);
                int diCrossIdx = plusDiRange.CrossIndex(minusDiRange, out decimal diCrossAngle, CrossDirection.Above);                // +DI crossing above -DI

                                                                                                                                      // 12. Ichimoku Cloud (.Tenkan, .Kijun, .SenkouA, .SenkouB, .Chikou).
                                                                                                                                      // NOTE: SenkouA/B are aligned to the calculation kline; for the cloud plotted above current price, read idx - 26.
                var ichimoku = GetIchimoku(idx, tenkanPeriod: 9, kijunPeriod: 26, senkouBPeriod: 52);
                var tenkanRange = GetIchimokuTenkanRange(count: 10);
                var kijunRange = GetIchimokuKijunRange(count: 10);
                int tkCrossIdx = tenkanRange.CrossIndex(kijunRange, out decimal tkCrossAngle, CrossDirection.Above);                  // Bullish TK Cross

                var psar = GetParabolicSar(idx, step: 0.02m, maxStep: 0.2m);                                                          // 13. Parabolic SAR point value (.Value, .Direction, .IsBullish)
                var psarRange = GetParabolicSarRange(count: 10);

                var aroon = GetAroon(idx, period: 14);                                                                                // 14. Aroon point value (.Up, .Down, .Oscillator)
                var aroonUpRange = GetAroonUpRange(count: 10, period: 14);
                var aroonDownRange = GetAroonDownRange(count: 10, period: 14);
                int aroonCrossIdx = aroonUpRange.CrossIndex(aroonDownRange, out decimal aroonCrossAngle, CrossDirection.Above);

                                                                           // --- 3. MOMENTUM & OSCILLATORS ---
                var rsiRange = GetRsiRange(count: 10, period: 14);                                                                    // 15. Relative Strength Index series (0..100)
                decimal rsiSlope = rsiRange.Slope();                                                                                  // RSI momentum angle in degrees

                var stoch = GetStochastic(idx, kPeriod: 14, smoothK: 3, dPeriod: 3);                                                  // 16. Stochastic point value (.K, .D)
                var stochKRange = GetStochKRange(count: 10);
                var stochDRange = GetStochDRange(count: 10);
                int stochCrossIdx = stochKRange.CrossIndex(stochDRange, out decimal stochCrossAngle, CrossDirection.Above);

                var stochRsi = GetStochRsi(idx, rsiPeriod: 14, stochPeriod: 14, smoothK: 3, smoothD: 3);                              // 17. Stochastic RSI point value (.K, .D)
                var stochRsiKRange = GetStochRsiKRange(count: 10);
                var stochRsiDRange = GetStochRsiDRange(count: 10);
                int stochRsiCrossIdx = stochRsiKRange.CrossIndex(stochRsiDRange, out decimal sRsiAngle, CrossDirection.Above);

                var macd = GetMacd(idx, fastPeriod: 12, slowPeriod: 26, signalPeriod: 9);                                             // 18. MACD point value (.Macd, .Signal, .Histogram)
                var macdLineRange = GetMacdLineRange(count: 10);
                var macdSignalRange = GetMacdSignalRange(count: 10);
                var macdHistRange = GetMacdHistogramRange(count: 10);
                int macdCrossIdx = macdLineRange.CrossIndex(macdSignalRange, out decimal macdCrossAngle, CrossDirection.Above);

                var cciRange = GetCciRange(count: 10, period: 20);                                                                    // 19. Commodity Channel Index series
                var willRRange = GetWilliamsRRange(count: 10, period: 14);                                                            // 20. Williams %R series (-100..0)
                var rocRange = GetRocRange(count: 10, period: 12);                                                                    // 21. Rate of Change series (%)
                var mfiRange = GetMfiRange(count: 10, period: 14);                                                                    // 22. Money Flow Index series (0..100)
                var uoRange = GetUltimateOscillatorRange(count: 10, period1: 7, period2: 14, period3: 28);                            // 23. Ultimate Oscillator series (0..100)
                var aoRange = GetAwesomeOscillatorRange(count: 10);                                                                   // 24. Awesome Oscillator series

                var trix = GetTrix(idx, period: 15, signalPeriod: 9);                                                                 // 25. TRIX point value (.Trix, .Signal)
                var trixRange = GetTrixRange(count: 10);
                var trixSignalRange = GetTrixSignalRange(count: 10);
                int trixCrossIdx = trixRange.CrossIndex(trixSignalRange, out decimal trixCrossAngle, CrossDirection.Above);

                var tsi = GetTsi(idx, longPeriod: 25, shortPeriod: 13, signalPeriod: 13);                                             // 26. True Strength Index point value (.Tsi, .Signal)
                var tsiRange = GetTsiRange(count: 10);
                var tsiSignalRange = GetTsiSignalRange(count: 10);
                int tsiCrossIdx = tsiRange.CrossIndex(tsiSignalRange, out decimal tsiCrossAngle, CrossDirection.Above);

                                                                           // --- 4. VOLATILITY, BANDS & TRAILING STOPS ---
                decimal stdDev = GetStdDev(idx, period: 20);                                                                          // 27. Standard Deviation point value
                decimal tr = GetTrueRange(idx);                                                                                       // 28. Single-kline True Range
                decimal atr = GetAtr(idx, period: 14);                                                                                // 29. Average True Range point value
                decimal natr = GetNatr(idx, period: 14);                                                                              // 30. Normalized ATR (% of close price - threshold check)

                var bb = GetBollingerBands(idx, period: 20, stdDevMultiplier: 2m);                                                    // 31. Bollinger Bands (.Upper, .Middle, .Lower, .Bandwidth, .PercentB)
                var bbUpperRange = GetBollingerUpperRange(count: 10);
                var bbLowerRange = GetBollingerLowerRange(count: 10);
                int bbBreakoutIdx = priceRange.CrossIndex(bbUpperRange, out decimal bbAngle, CrossDirection.Above);

                var kc = GetKeltnerChannels(idx, emaPeriod: 20, atrPeriod: 10, atrMultiplier: 1.5m);                                  // 32. Keltner Channels (.Upper, .Middle, .Lower)
                var kcUpperRange = GetKeltnerUpperRange(count: 10);
                var kcLowerRange = GetKeltnerLowerRange(count: 10);

                var dc = GetDonchianChannels(idx, period: 20);                                                                        // 33. Donchian Channels (.Upper, .Middle, .Lower)
                var dcUpperRange = GetDonchianUpperRange(count: 10);
                var dcLowerRange = GetDonchianLowerRange(count: 10);

                var squeeze = GetTtmSqueeze(idx);                                                                                     // 34. TTM Squeeze state (.IsSqueezeOn, .Momentum)
                var squeezeMomRange = GetSqueezeMomentumRange(count: 10);                                                             // Continuous Squeeze momentum histogram series
                decimal squeezeSlope = squeezeMomRange.Slope();

                var chandelier = GetChandelierExit(idx, period: 22, multiplier: 3m);                                                  // 35. Chandelier Exit dynamic stops (.LongStop, .ShortStop)
                decimal massIdx = GetMassIndex(idx, emaPeriod: 9, sumPeriod: 25);                                                     // 36. Mass Index threshold check (reversal bulge ~27)

                                                                           // --- 5. VOLUME, STATISTICS, LEVELS & STRUCTURE ---
                decimal hh = GetHighestHigh(idx, period: 20);                                                                         // 37. Highest High over N klines (also GetHighestHighRange)
                decimal ll = GetLowestLow(idx, period: 20);                                                                           // 38. Lowest Low over N klines (also GetLowestLowRange)
                decimal volSma = GetVolumeSma(idx, period: 20);                                                                       // 39. Volume Simple Moving Average
                decimal rvol = GetRelativeVolume(idx, period: 20);                                                                    // 40. Relative Volume (Volume / VolumeSma)
                var rollingVwapRange = GetRollingVwapRange(count: 10, period: 20);                                                    // 41. Rolling VWAP series
                var sessionVwapRange = GetSessionVwapRange(count: 10);                                                                // 42. Session VWAP series (daily reset at 00:00 UTC)
                int vwapCrossIdx = priceRange.CrossIndex(sessionVwapRange, out decimal vwapAngle, CrossDirection.Above);
                var obvRange = GetObvRange(count: 10);                                                                                // 43. Cumulative On-Balance Volume series
                decimal obvSlope = obvRange.Slope();
                var cmfRange = GetCmfRange(count: 10, period: 20);                                                                    // 44. Chaikin Money Flow series (-1..+1)
                var forceIdxRange = GetForceIndexRange(count: 10, period: 13);                                                        // 45. Alexander Elder Force Index series
                var zScoreRange = GetZScoreRange(count: 10, period: 20);                                                              // 46. Statistical Z-Score series
                var pivots = GetPivotPoints(idx);                                                                                     // 47. Standard Pivot Points levels (.Pivot, .R1..R3, .S1..S3)
                                                                                                                                      // 48. ZigZag (.PivotValue, .Direction, .LastPivotPrice, .IsSwingHigh, .IsSwingLow).
                                                                                                                                      // NOTE: The active last pivot updates dynamically until price reverses by at least deviationPercent; prior pivots remain fixed.
                var zigZag = GetZigZag(idx, deviationPercent: 5m, depth: 12);
                var zigZagLastPivotRange = GetZigZagLastPivotRange(count: 10, deviationPercent: 5m, depth: 12);                       // Continuous last-pivot price level

                                                                           // --- 6. ADVANCED MOVING AVERAGES (Extended Suite) ---
                decimal alma = GetAlma(idx, period: 9, offset: 0.85m, sigma: 6m);                                                     // 49. Arnaud Legoux MA (low-lag Gaussian)
                decimal mcGinley = GetKline(idx).McGinleyDynamic(14);                                                                 // 50. McGinley Dynamic self-adjusting MA
                decimal zlemaSlope = GetLatestKlines(15).Zlema(14).Slope();                                                           // 51. Zero-Lag EMA geometric trend slope
                decimal frama = GetFrama(idx, period: 16);                                                                            // 52. Fractal Adaptive Moving Average
                decimal vidya = BtcData.GetVidya(TimeFrame.TF_1Hour, idx, period: 14, cmoPeriod: 9);                                  // 53. Chande Variable Index Dynamic Average
                decimal t3 = GetT3(idx, period: 5, volumeFactor: 0.7m);                                                               // 54. Tillson T3 triple-smoothed MA
                decimal smma = GetKline(idx).Smma(14);                                                                                // 55. Smoothed Moving Average (RMA/Wilder)
                decimal jma = GetJma(idx, period: 7, phase: 0, power: 2m);                                                            // 56. Jurik adaptive low-lag filter

                                                                            // --- 7. DIRECTIONAL TREND, CHANNELS & VOLATILITY EXTENSIONS ---
                var vortex = GetVortex(idx, period: 14);                                                                              // 57. Vortex Indicator (.ViPlus, .ViMinus, .IsBullish)
                int vortexCross = GetLatestKlines(20).VortexPlus(14).CrossIndex(GetLatestKlines(20).VortexMinus(14));                 // VI+ / VI- crossover index
                var stRsi = GetSuperTrendRsi(idx, rsiPeriod: 14, atrPeriod: 10, multiplier: 2m);                                      // 58. SuperTrend RSI (.Value, .Direction, .IsBullish)
                int impulse = GetElderImpulse(idx);                                                                                   // 59. Elder Impulse System (-1 bearish, 0 neutral, +1 bullish)
                decimal chop = BtcData.GetChoppinessIndex(TimeFrame.TF_15Mins, idx, 14);                                              // 60. Choppiness Index (> 61.8 consolidation, < 38.2 trend)
                decimal stc = GetSchaffTrendCycle(idx, 10, 23, 50, 3);                                                                // 61. Schaff Trend Cycle [0..100]
                decimal hv = GetHistoricalVolatility(idx, period: 20, annualizationDays: 365);                                        // 62. Annualized Historical Volatility (%)
                decimal chaikinVol = GetChaikinVolatility(idx, 10, 10);                                                               // 63. Chaikin Volatility spread expansion (%)
                decimal ulcer = GetUlcerIndex(idx, 14);                                                                               // 64. Ulcer Index downside drawdown stress
                var atrBands = GetAtrBands(idx, maPeriod: 20, atrPeriod: 14, multiplier: 2m);                                         // 65. ATR Bands (.Upper, .Middle, .Lower)
                decimal channelWidth = GetPriceChannelWidth(idx, 20);                                                                 // 66. Price Channel Width (%)
                var accBands = GetKline(idx).AccelerationBands(20, 0.001m);                                                           // 67. Acceleration Bands (.Upper, .Middle, .Lower)
                decimal stdErr = GetStandardError(idx, 14);                                                                           // 68. Linear Regression Standard Error
                                                                            // --- 8. MOMENTUM & OSCILLATOR EXTENSIONS ---
                decimal connorsRsi = GetConnorsRsi(idx, 3, 2, 100);                                                                   // 69. Connors RSI [0..100]
                var kst = GetKst(idx);                                                                                                // 70. Know Sure Thing (.Kst, .Signal, .Histogram)
                int kstCross = GetLatestKlines(25).Kst().CrossIndex(GetLatestKlines(25).KstSignal());                                 // KST / Signal crossover index
                decimal coppock = GetCoppockCurve(idx, 10, 14, 11);                                                                   // 71. Coppock Curve momentum detector
                decimal dpo = GetDpo(idx, 20);                                                                                        // 72. Non-centered Detrended Price Oscillator
                decimal bop = GetBalanceOfPower(idx, 14);                                                                             // 73. Balance of Power [-1..+1]
                var elderRay = GetElderRay(idx, 13);                                                                                  // 74. Elder-Ray Index (.BullPower, .BearPower)
                var rvi = GetRvi(idx, 10);                                                                                            // 75. Relative Vigor Index (.Rvi, .Signal)
                decimal rviSlope = GetLatestKlines(15).Rvi(10).Slope();                                                               // RVI momentum slope

                                                                            // --- 9. VOLUME & LIQUIDITY FLOW EXTENSIONS ---
                decimal adl = GetAdl(idx);                                                                                            // 76. Accumulation/Distribution Line
                decimal chaikinOsc = GetChaikinOscillator(idx, 3, 10);                                                                // 77. Chaikin Oscillator
                var klinger = GetKlingerOscillator(idx, 34, 55, 13);                                                                  // 78. Klinger Volume Oscillator (.Kvo, .Signal, .Histogram)
                int klingerCross = GetLatestKlines(30).KlingerOscillator().CrossIndex(GetLatestKlines(30).KlingerSignal());           // KVO / Signal crossover index
                decimal eom = GetEaseOfMovement(idx, 14, 10000m);                                                                     // 79. Ease of Movement
                decimal volOsc = GetVolumeOscillator(idx, 5, 10);                                                                     // 80. Volume Oscillator (%)
                decimal pvt = GetPriceVolumeTrend(idx);                                                                               // 81. Price Volume Trend
                decimal nvi = GetNegativeVolumeIndex(idx);                                                                            // 82. Negative Volume Index
                decimal pvi = GetPositiveVolumeIndex(idx);                                                                            // 83. Positive Volume Index
                decimal avwap = GetAnchoredVwap(idx, anchorIndex: 50);                                                                // 84. Anchored VWAP (anchored at kline #50)
                decimal twiggsMf = GetTwiggsMoneyFlow(idx, 21);                                                                       // 85. Twiggs Money Flow [-1..+1]
                var vwapBands = GetVwapBands(idx, period: 20, stdDevMultiplier: 2m);                                                  // 86. VWAP Standard Deviation Bands (.Upper, .Vwap, .Lower)
                decimal volDelta = GetVolumeDelta(idx);                                                                               // 87. Single-kline Taker Volume Delta
                decimal cvd = BtcData.GetCumulativeVolumeDelta(TimeFrame.TF_5Mins, idx);                                              // 88. Cumulative Volume Delta (CVD)
                decimal cvdSlope = GetLatestKlines(15).CumulativeVolumeDelta().Slope();                                               // CVD order-flow trend slope

                                                                            // --- 10. LEVELS, MARKET STRUCTURE & STATISTICAL EXTENSIONS ---
                var camPivots = GetCamarillaPivots(idx);                                                                              // 89. Camarilla Pivots (.Pivot, .R1..R4, .S1..S4)
                var fibPivots = GetFibonacciPivots(idx);                                                                              // 90. Fibonacci Pivots (.Pivot, .R1..R3, .S1..S3)
                var woodiePivots = GetWoodiePivots(idx);                                                                              // 91. Woodie Pivots (.Pivot, .R1..R2, .S1..S2)
                var bwmfi = GetMarketFacilitationIndex(idx);                                                                          // 92. Bill Williams MFI (.Bwmfi, .State: 1=Green, 2=Fade, 3=Fake, 4=Squat)
                decimal fdi = GetFractalDimensionIndex(idx, 30);                                                                      // 93. Fractal Dimension Index (< 1.5 trend, > 1.5 chop)
                decimal hurst = GetHurstExponent(idx, 100);                                                                           // 94. Hurst Exponent (> 0.5 persistent, < 0.5 mean-reverting)
                decimal rSquared = GetLinearRegressionRSquared(idx, 14);                                                              // 95. Linear Regression R-Squared [0..1]
                decimal forecast = GetLinearRegressionForecast(idx, period: 14, offset: 1);                                           // 96. Linear Regression Forecast
                decimal pctRank = GetPercentRank(idx, 20);                                                                            // 97. Percent Rank [0..100]
                var priceTypes = GetKline(idx).PriceTypes();                                                                          // 98. Price Types (.Median, .Typical, .Weighted)
                var ha = GetKline(idx).HeikinAshi();                                                                                  // 99-100. Heikin-Ashi (.Open, .High, .Low, .Close, .IsBullish)
                                                                                                                                      // --- 3 INTERCHANGEABLE WAYS TO QUERY ANY INDICATOR (DIRECT, SINGLE KLINE, KLINE LIST) ---
                                                                                                                                      // 1. Direct strategy / BtcData calls:
                decimal directRsi = GetRsi(idx, period: 14);
                var btcRsiRange = BtcData.GetRsiRange(TimeFrame.TF_1Hour, count: 10);
                // 2. Fluent on a single kline:
                decimal fluentSingleRsi = GetKline(idx).Rsi(14);
                var fluentSingleBb = BtcData.GetKline(TimeFrame.TF_1Hour, idx).BollingerBands();
                // 3. Fluent on kline lists (GetLatestKlines / GetKlinesRange) — directly chainable with .Slope() and .CrossIndex():
                decimal ema10Slope = GetLatestKlines(20).Ema(EmaPeriod.Ema10).Slope();
                decimal btcVolSlope = BtcData.GetLatestKlines(TimeFrame.TF_15Mins, 100).VolumeSma().Slope();
                var latestRsiSeries = GetLatestKlines(20).Rsi(14);
                var latestSmaSeries = GetLatestKlines(20).Sma(20);
                int listCrossIdx = latestRsiSeries.CrossIndex(latestSmaSeries, out decimal listCrossAngle, CrossDirection.Above);
            }
            #endregion
```

</details>

```csharp

            // Check if the technique is now enabled and available in the current time slot/settings:
            if (IsTechniqueNowAvail(CustomTechniques.DemoTechniqueA))
            {
                // =========================================================================
                // TREND SLOPE & CROSSOVER EXAMPLES (Degrees [-90°, +90°] & [0°, 90°])
                // =========================================================================

                // 1. Optional: Customize the global 45° reference scale (default is 0.5% per kline).
                //    Applies to both Slope() and CrossIndex() angle calculations:
                //    SlopeSettings.Configure(fullScalePercent: 0.25m);

                // 2. Measure the trend angle in degrees [-90°, +90°] of an EMA or Klines range
                //    (automatically discards anomalous out-of-trend spikes):
                decimal ema21Slope = GetEmaRange(EmaPeriod.Ema21, count: 10, includeCurrentKline: false).Slope();
                decimal priceSlope = GetKlinesRange(startIndex: 990, count: 10).Slope();

                // 3. Detect the most recent crossover between two EMAs (returns absolute index, or -1 if none)
                //    and optionally read the intersection angle in real degrees [0°, 90°]:
                var fastEma = GetEmaRange(EmaPeriod.Ema9, count: 10);
                var slowEma = GetEmaRange(EmaPeriod.Ema21, count: 10);

                int crossIndex = fastEma.CrossIndex(slowEma, out decimal crossAngle, CrossDirection.Above);

                if (crossIndex != -1 && crossAngle >= 25.0m && ema21Slope > 10.0m)
                {
                    // Valid bullish crossover with a sharp angle (>= 25°) and upward trend confirmation:
                    var crossKline = GetKline(crossIndex);
                    RequestBuyMarket(CustomTechniques.DemoTechniqueA);
                }
            }

            if (IsTechniqueNowAvail(CustomTechniques.DemoTechniqueB))
            {
                #region STREAMING ORDER BOOK EXAMPLES (20 LEVELS @ 100MS or 1000MS)

                var orderBook = GetOrderBook(); // Real-time 20-level snapshot updated every 1000ms or 100ms while streaming
                if (orderBook.HasData)
                {
                    decimal bestBid = GetBestBid();                                               // Highest buyer price (level 0)
                    decimal bestAsk = GetBestAsk();                                               // Lowest seller price (level 0)
                    decimal spreadPct = GetSpreadPercent();                                       // Instant bid-ask spread (%) — useful to filter illiquid spikes

                    decimal imbalance = GetOrderBookImbalance(levels: 5);                         // Buy vs Sell pressure [-1..+1] (> 0.35m = strong buy pressure)
                    decimal topBidLiquidity = GetBidVolume(levels: 10);                           // Total USD volume across top 10 bid levels
                    decimal topAskLiquidity = GetAskVolume(levels: 10);                           // Total USD volume across top 10 ask levels

                    OrderBookLevel supportWall = GetBidWall(levels: 20);                          // Largest single USD buy wall (.Price, .Quantity, .TotalUsd)
                    OrderBookLevel resistanceWall = GetAskWall(levels: 20);                       // Largest single USD sell wall (.Price, .Quantity, .TotalUsd)

                    IReadOnlyList<OrderBookLevel> bids = GetOrderBookBids();                      // Direct access to all 20 bid levels (sorted best-to-worst)
                    IReadOnlyList<OrderBookLevel> asks = GetOrderBookAsks();                      // Direct access to all 20 ask levels (sorted best-to-worst)

                    decimal btcImbalance = BtcData.GetOrderBookImbalance(levels: 5);              // Bitcoin real-time order book metrics are also available
                }

                #endregion

                // ----------------------------------------------------------------
                // TIMEFRAME HANDLING & PARALLEL TIMEFRAME INSPECTION
                // ----------------------------------------------------------------
                // 'CurrentTimeFrame' is read-only and always reflects the trigger timeframe being evaluated.
                // Every data helper defaults to 'CurrentTimeFrame', and accepts an optional 'TimeFrame?'
                // parameter to inspect any parallel timeframe safely without altering engine state.

                TimeFrame activeTf = CurrentTimeFrame;
                int lastIndex = GetKlinesIndexMax();
                if (lastIndex < 2)
                {
                    return;
                }

                // Read klines safely (never returns null; out-of-range indices return an empty zero-value kline):
                // Index 0 = oldest kline; lastIndex = current open kline.
                IBinanceKline lastClosedKline = GetKline(lastIndex - 1);
                IBinanceKline currentOpenKline = GetKline(lastIndex);

                // Inspect a parallel higher timeframe without switching 'CurrentTimeFrame':
                int higherTfLastIndex = GetKlinesIndexMax(TimeFrame.TF_15Mins);
                IBinanceKline higherTfKline = GetKline(higherTfLastIndex - 1, TimeFrame.TF_15Mins);

                // Built-in extension properties & fluent indicators directly available on any kline:
                bool isGreen = lastClosedKline.IsGreen();
                bool isDoji = lastClosedKline.IsDoji();
                bool isHammer = lastClosedKline.IsHammer();
                bool isGood = lastClosedKline.IsGood();
                decimal bodyPct = lastClosedKline.BodyPercentage();
                decimal upperShadowPct = lastClosedKline.UpperShadowPercentage();
                decimal lowerShadowPct = lastClosedKline.LowerShadowPercentage();
                decimal maxExtPct = lastClosedKline.MaxExtensionPercentage();

                // Fluent EMA lookup directly on any kline (works on active timeframe, parallel timeframes, and BtcData):
                decimal klineEma10 = lastClosedKline.Ema(EmaPeriod.Ema10);
                decimal higherTfEma60 = higherTfKline.Ema(EmaPeriod.Ema60);

                // Range, full-series, and pattern validation helpers:
                bool noRecentDojis = CheckIfNotDoji(startIndex: lastIndex - 5, count: 5);
                IReadOnlyList<IBinanceKline> customSlice = GetKlinesRange(startIndex: 0, count: 10);
                IReadOnlyList<IBinanceKline> allKlines = GetAllKlines();

                // Direct EMA values & full-series lookup (auto-registers missing EMA periods in the engine if needed):
                decimal fastEma = GetEma(EmaPeriod.Ema10, lastIndex - 1);
                decimal slowEma = GetEma(EmaPeriod.Ema60, lastIndex - 1, TimeFrame.TF_15Mins);
                IReadOnlyList<decimal> allFastEmas = GetAllEmas(EmaPeriod.Ema10);

                // ----------------------------------------------------------------
                // REAL-TIME BTC MARKET CORRELATION ('BtcData')
                // ----------------------------------------------------------------
                // 'BtcData' gives live read-only access to BTCUSD across all timeframes and EMAs:
                decimal btcPrice = BtcData.CurrentPrice;
                int btcLastIndex = BtcData.GetKlinesIndexMax(TimeFrame.TF_15Mins);
                IBinanceKline btcLastClosed = BtcData.GetKline(TimeFrame.TF_15Mins, btcLastIndex - 1);
                bool isBtcBullish = btcLastClosed.IsGreen() && btcLastClosed.Ema(EmaPeriod.Ema20) > 0m;

                // ----------------------------------------------------------------
                // ORDER EXECUTION & RETURNED OrderDetails SNAPSHOT
                // ----------------------------------------------------------------
                
                if (isGreen && isBtcBullish && noRecentDojis && fastEma > 0m && slowEma > 0m && higherTfEma60 > 0m)
                {
                    // Configure Take Profit and Stop Loss (percentage or exact price mode):
                    SetTakeProfitAndStopLossPercent(takeProfitPercent: 2.0m, stopLossPercent: 1.0m);

                    // RequestBuyLimit(...) returns an OrderDetails snapshot for immediate inspection or logging.
                    // Use it to buy only if price drops to limitPrice within timeoutSeconds.
                    // NOTE: Storing this in a local variable (e.g., 'openedOrder') is only valid inside this Analyze() call.
                    // To read order data later in ManageOpenOrdersAsync(), use the persistent 'CurrentOrder' property instead.
                    decimal targetLimitPrice = Data.CurrentPrice.AddPercentage(-0.5m);

                    OrderDetails openedOrder = RequestBuyLimit(
                        technique: CustomTechniques.DemoTechniqueB,
                        limitPrice: targetLimitPrice,
                        timeoutSeconds: 120,
                        size: StandardSize,
                        note: $"Symbol: {Data.Symbol}. TF={activeTf} Body={bodyPct:F2}% BTC={btcPrice}",
                        serializeOnStrategyLog: true);

                    if (openedOrder != null)
                    {
                        // Strategy logs are saved directly inside your application's execution directory
                        // alongside the executable (e.g., bin\Release\net...\StrategyLog.txt):
                        AddStrategyLog($"Order created at {openedOrder.EntryPrice} on {Data.Symbol}");
                    }
                }
            }
        }
        // ====================================================================
        // D. OPTIONAL - LIVE OPEN ORDER MANAGEMENT
        // ====================================================================
        // Executed every 500 ms while an order is open AND "Custom Order Management" is enabled.
        public override async Task ManageOpenOrdersAsync()
        {
            // Always read 'CurrentOrder' (populated by the engine from live order state,
            // surviving across ticks and application restarts):
            if (CurrentOrder == null)
            {
                return;
            }

            // Built-in live position telemetry:
            decimal gainPercent = CurrentGainPercent;
            TimeSpan elapsed = OrderDuration;
            decimal entryPrice = CurrentOrder.EntryPrice;
            decimal targetTakeProfit = CurrentOrder.TakeProfit;
            decimal targetStopLoss = CurrentOrder.StopLoss;

            // Example: Dynamically adjust TP/SL percentages while the order is open:
            if (gainPercent >= 1.0m && CurrentOrder.StopLoss < 0m)
            {
                UpdateTakeProfitAndStopLossPercent(takeProfitPercent: 3.0m, stopLossPercent: 0.2m);

                // Optionally, increment existing TP/SL values (by percentage or fixed price; both can be combined freely):
                // IncrementTakeProfitAndStopLossPercent(takeProfitDeltaPercent: 0.75m, stopLossDeltaPercent: 0.5m);
                // IncrementTakeProfitAndStopLossPrice(10m, 15m);
            }

            // Example: Close the position asynchronously when exit conditions are met:
            if (Data.CurrentPrice >= targetTakeProfit || elapsed.TotalHours >= 24)
            {
                await SellAsync();
            }

            bool panic = false;
            // Example: Close all the positions asynchronously in case of emergency:
            if (panic)
            {
                await PanicClose();
            }
        }
    }
}
```

## Security & Zero-Trust Network Isolation

**QuantTick** is built with a strict local-first security model:
- **Local DPAPI Encryption:** All API keys, secrets, and passphrases are encrypted at rest using **Windows Data Protection API (DPAPI)** (`CurrentUser` scope) and never leave your machine.
- **Zero External Telemetry:** QuantTick connects exclusively to the official exchange endpoints you configure (and `https://gumroad.com` solely for Pro license verification).

### Recommended Hardening for Live Trading
1. **Disable Withdrawals & Transfers:** Always disable Withdrawal & Transfers permissions when generating API keys on your exchange.
2. **Enable IP Whitelisting:** Restrict when possible each API key on your exchange account to the static public IP of your workstation or VPS.
3. **Optional Windows Firewall Lockdown (Open-Source PowerShell Script):** Because you compile your own executable in .NET 10, you can enforce OS-level network isolation so your bot binary can **only** communicate with official exchange endpoints and Gumroad, blocking any other outbound traffic (text at the end in Program.Example below).

<details>
<summary><b>Click to expand PowerShell Windows Firewall Lockdown Script</b></summary>

```powershell
via Windows Defender Firewall so it can ONLY communicate with official
   exchange endpoints. Save and run the open-source PowerShell snippet below
   as Administrator:

   $ExePath = "C:\Path\To\Your\bin\Release\net10.0-windows\MyCustomBot.exe"
       $Domains = @(
       # Binance (Spot REST & WebSocket Streams)
       "api.binance.com", "api1.binance.com", "api2.binance.com", "api3.binance.com", "stream.binance.com",
       # Kraken (Spot REST & WebSocket Streams)
       "api.kraken.com", "ws.kraken.com",
       # OKX (Global, Europe/EEA, US & WebSocket Streams)
       "www.okx.com", "ws.okx.com", "eea.okx.com", "wseea.okx.com", "us.okx.com", "wsus.okx.com",
       # Crypto.com (Exchange REST, WebSocket & UAT Sandbox)
       "api.crypto.com", "stream.crypto.com", "uat-api.3ona.co", "uat-stream.3ona.co",
       # Nexo Pro (Spot REST)
       "pro-api.nexo.io",
       # Gumroad (Pro Edition License Verification)
       "api.gumroad.com"
   )

   $IPs = $Domains | ForEach-Object {
       (Resolve-DnsName $_ -Type A -ErrorAction SilentlyContinue).IPAddress
   } | Select-Object -Unique
   New-NetFirewallRule -DisplayName "QuantTick Bot - Allow Exchanges" `
       -Direction Outbound -Program $ExePath -RemoteAddress $IPs -Action Allow
   New-NetFirewallRule -DisplayName "QuantTick Bot - Block All Other Outbound" `
       -Direction Outbound -Program $ExePath -Action Block


   EXTRAS

   Tip: Schedule this .ps1 script to run daily (with highest privileges) via Windows Task Scheduler
   to keep cloud exchange IPs automatically refreshed. Just add this single line right before
   New-NetFirewallRule in the script above so old rules are cleaned up before recreating them:

   Remove-NetFirewallRule -DisplayName "QuantTick Bot - Allow Exchanges", "QuantTick Bot - Block All Other Outbound" -ErrorAction SilentlyContinue
```

</details>

*Copyright © 2026 Fabio Gordiano. All rights reserved.*
