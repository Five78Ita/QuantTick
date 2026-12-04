# QuantTick

> **Status: Work In Progress (WIP)** — QuantTick is currently under active development. Documentation, examples, and NuGet packages will be published here soon.

**QuantTick** is a multi-exchange algorithmic trading SDK for **.NET 10** (`net10.0-windows`) designed for quantitative traders and C# developers.

## Key Features

- **Multi-Exchange Connectivity:** Native support for **Binance**, **Kraken**, **OKX**, and **Crypto.com** real-time market streams and order execution.
- **Built-in WinForms Dashboard:** Ready-to-use desktop interface with live charts, multi-timeframe monitoring, strategy controls, and execution logs.
- **Zero-Friction Strategy API:** Define your own technique `enum`, inherit from `TradingStrategy`, and implement clean C# logic with full IntelliSense support.
- **Built-in Technical Indicators:** Fast, null-safe access to candles, multi-timeframe EMAs, and standard technical indicators directly inside your strategy.
- **Debug & Paper Trading Mode:** Test strategies locally with single-thread debug mode or full multi-exchange simulation before going live.

## Editions

| Feature | Free Edition | Pro Edition |
| :--- | :---: | :---: |
| Built-in WinForms UI & Live Charts | Yes | Yes |
| Real-Time Market Data & Indicators | Yes | Yes |
| Custom C# Strategy Development & Debug | Yes | Yes |
| Paper Trading / Simulation | Yes | Yes |
| Live Order Execution (`Buy` / `Sell`) | — | Yes |

## Quick Preview (Upcoming API)

```csharp
using QuantTick;

public enum Techniques
{
    EmaCross
}

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        // debugMode: false (default) -> Full multi-threaded execution across all configured symbols
        // debugMode: true            -> Single-thread debug mode on BTC only, bypassing market health checks for immediate strategy execution
        QuantTickEngine.Run<MyStrategy, Techniques>(debugMode: false);
    }
}
```

---

*Copyright © 2026 Fabio Gordiano. All rights reserved.*
