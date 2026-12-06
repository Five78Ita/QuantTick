# QuantTick

> **Status: Work In Progress (WIP)** — QuantTick is currently under active development. Documentation, examples, and NuGet packages will be published here soon.

**QuantTick** is a multi-exchange algorithmic trading SDK for **.NET 10** (`net10.0-windows`) designed for quantitative traders and C# developers.
Built over 5 years of R&D, **QuantTick** is a real-time algorithmic trading engine and native WinForms desktop workstation.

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

## Developer Experience & C# Strategy API

- **Zero-Friction Architecture**: Inherit from `TradingStrategy` and implement core override methods (`CalculateSymbolAvarage`, `Analyze`, and `ManageOpenOrdersAsync`).
- **Null-Safe by Design & Fluent Syntax**: Out-of-range Kline queries return `EmptyKline` safely; chain indicators fluently (e.g., `GetKline(index).Ema(EmaPeriod.Ema60)`).
- **Multi-Exchange Connectivity**: Real-time streams and Spot Market execution for Binance, Kraken, OKX, and Crypto.com.
- **Geometric Trend & Crossover Analytics**: Zero-allocation extension methods returning real degrees—measure outlier-filtered trend angles (`Slope()` in `[-90°, +90°]`) and detect timeframe-validated crossovers with exact intersection angles (`CrossIndex(...)` in `[0°, 90°]`).
- **Dynamic Live Order Adjustments**: Combine percentage-based (`IncrementTakeProfitAndStopLossPercent`) and fixed-price (`IncrementTakeProfitAndStopLossPrice`) TP/SL steps infinitely on open positions without cumulative rounding drift.

---

## Key Features

- **Multi-Exchange Connectivity:** Native support for **Binance**, **Kraken**, **OKX**, and **Crypto.com** real-time market streams and order execution.
- **Built-in WinForms Dashboard:** Ready-to-use desktop interface with live charts, multi-timeframe monitoring, strategy controls, and execution logs.
- **Zero-Friction Strategy API:** Define your own technique `enum`, inherit from `TradingStrategy`, and implement clean C# logic with full IntelliSense support.
- **Built-in Technical Indicators:** Fast, null-safe access to klines, multi-timeframe EMAs, and standard technical indicators directly inside your strategy.
- **Debug & Paper Trading Mode:** Test strategies locally with single-thread debug mode or full multi-exchange simulation before going live.

## Editions

| Feature | Free Edition | Pro Edition |
| :--- | :---: | :---: |
| Built-in WinForms UI & Live Charts | Yes | Yes |
| Real-Time Market Data & Indicators | Yes | Yes |
| Custom C# Strategy Development & Debug | Yes | Yes |
| Paper Trading / Simulation | Yes | Yes |
| Live Order Execution (`Buy` / `Sell`) | — | Yes |
| Best Orders Filters Optimizer (~1.8B combinations) | Yes | Yes |
| Geometric Trend Slope Analytics (`Slope()` on Klines & EMAs) | Yes | Yes |
| Crossover Detection & Angle Analytics (`CrossIndex()`) | Yes | Yes |
| Emergency Global Kill Switch (`PanicClose`) | Yes | Yes |

## Quick Preview (Upcoming API)

```csharp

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
        // Executed when "Custom Symbol Avarage" is enabled in the UI parameters.
        // Default active timeframe here is TimeFrame.TF_1Hour (can inspect parallel timeframes via optional parameter).
        // Determines whether the symbol can remain in streaming mode
        public override decimal CalculateSymbolAvarage()
        {
            // Read-only access to symbol name, current price, avarage and daily percentage:
            string symbolName = Data.Symbol;
            decimal lastPrice = Data.CurrentPrice;
            decimal symbolAvg = Data.Avarage;
            decimal daylyPercentage = Data.Daily;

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

            decimal avarage = 1.2m; //Just an example

            // Return a numeric score (min 0.5m, max 2.5m) evaluated against the global threshold
            // to route the coin into real-time Streaming (when met) or Row mode.

            return avarage;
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
            // Check if the technique is now enabled and available in the current time slot/settings:
            if (IsTechniqueNowAvail(CustomTechniques.DemoTechniqueA))
            {
                // =========================================================================
                // TREND SLOPE & CROSSOVER EXAMPLES (Degrees [-90°, +90°] & [0°, 90°])
                // =========================================================================

                // 1. Optional: Customize the global 45° reference scale (default is 0.5% per kline).
                //    Applies to both Slope() and CrossIndex() angle calculations:
                // SlopeSettings.Configure(fullScalePercent: 0.25m);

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
                    Buy(CustomTechniques.DemoTechniqueA);
                }
            }

            if (IsTechniqueNowAvail(CustomTechniques.DemoTechniqueB))
            {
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
                // 'BtcData' gives live read-only access to BTCUSDT across all timeframes and EMAs:
                decimal btcPrice = BtcData.CurrentPrice;
                int btcLastIndex = BtcData.GetKlinesMax(TimeFrame.TF_15Mins);
                IBinanceKline btcLastClosed = BtcData.GetKline(TimeFrame.TF_15Mins, btcLastIndex - 1);
                bool isBtcBullish = btcLastClosed.IsGreen() && btcLastClosed.Ema(EmaPeriod.Ema20) > 0m;

                GetEma(EmaPeriod.Ema10,10);

                // ----------------------------------------------------------------
                // ORDER EXECUTION & RETURNED OrderDetails SNAPSHOT
                // ----------------------------------------------------------------
                
                if (isGreen && isBtcBullish && noRecentDojis && fastEma > 0m && slowEma > 0m && higherTfEma60 > 0m)
                {
                    // Configure Take Profit and Stop Loss (percentage or exact price mode):
                    SetTakeProfitAndStopLossPercent(takeProfitPercent: 2.0m, stopLossPercent: 1.0m);

                    // Buy(...) returns an OrderDetails snapshot for immediate inspection or logging.
                    // NOTE: Storing this in a local variable (e.g., 'openedOrder') is only valid
                    // inside this Analyze() call. To read order data later in ManageOpenOrdersAsync(),
                    // use the persistent 'CurrentOrder' property instead.
                    OrderDetails openedOrder = Buy(
                        technique: CustomTechniques.DemoTechniqueB,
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
        // C. OPTIONAL - LIVE OPEN ORDER MANAGEMENT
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

---

*Copyright © 2026 Fabio Gordiano. All rights reserved.*
