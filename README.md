# Zentra

Zentra is a native Windows charting and trading app for MetaTrader 5 and crypto, written in Rust and rendered on the GPU. Chart your broker's symbols or Binance futures, trade straight from the chart, backtest strategies, and keep a trade journal in one window. The interface is available in English and Vietnamese.

[**Download the latest release**](https://github.com/abcxyzerq/Zentra-Release/releases/latest) (Windows 10 or 11, 64-bit)

## Features

- Ten chart types, tabs, split layouts, and pop-out windows, with optional symbol, timeframe, crosshair, style, and drawing sync across charts.
- Over 70 built-in indicators (including SMT divergence and volume profiles) and drawing tools with reusable templates.
- Bar replay to step through historical candles and practice trades on a demo account.
- A Crypto platform with live Binance futures data and a paper account: footprints, an order book, a liquidity heatmap and volume profiles counted from trades. It needs no API key and sends no real orders.
- Chart trading with market and pending orders sized by risk or lots, draggable entry, stop-loss, and take-profit lines, and live readouts in money, R, or percent.
- Optional account guards to block orders near high-impact news, past a daily loss limit, without a stop loss, against an open trade, or over position and order-rate caps.
- JavaScript and TypeScript indicators and trading strategies with backtesting, side-by-side comparisons, parameter sweeps, simulations, and live execution through the `ZentraAlgo` Expert Advisor.
- Built-in trade journal fed by your closed account deals, complete with notes, a calendar, and reports.
- Price alerts, fill sounds, and Windows and Telegram notifications.
- Customizable keyboard and mouse side-button shortcuts for every command.
- Optional local MCP server so a coding agent can inspect charts, write scripts, and run backtests without trading access.

## Getting started

1. Grab `Zentra_X.Y.Z_x64-setup.exe` and the `.ex5` files from the [latest release](https://github.com/abcxyzerq/Zentra-Release/releases/latest), then run the installer. It doesn't require administrator rights. Because the binary isn't code-signed yet, click **More info > Run anyway** if Windows SmartScreen prompts you.
2. In MetaTrader 5, open **File > Open Data Folder** and copy the `.ex5` files into `MQL5/Experts/`. Right-click **Expert Advisors** in the Navigator and choose **Refresh**. They are already compiled.
3. Go to **Tools > Options > Expert Advisors**, enable **Allow WebRequest for listed URL**, and add `127.0.0.1`.
4. Drag **ZentraBridge** from the Navigator onto any chart (one chart covers every symbol). If you want to place trades from Zentra, also enable **Allow Algo Trading** on the Expert Advisor and turn on **Algo Trading** in the toolbar.

### Upgrading from 0.6.0 or earlier

The native app installs alongside the older version and offers to import your charts, drawings, settings, and journal on first launch without touching your old data. Close the older app before launching the new one so they don't fight over the same MetaTrader 5 ports.

## License

Zentra is closed source. Its use is subject to the [Zentra End User License Agreement](LICENSE), in English and Vietnamese. Parts by others keep their own licences, listed in `licenses.txt` in the installation folder.

MetaTrader is a trademark of MetaQuotes Ltd. Zentra is not affiliated with MetaQuotes.
