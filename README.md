# Zentra

English | [Tiếng Việt](README.vi.md)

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

## Installation

You need Windows 10 or 11 (64-bit). MetaTrader 5 is only needed for your broker's symbols: for Crypto alone, stop after step 2.

### 1. Download

Open the [latest release](https://github.com/abcxyzerq/Zentra-Release/releases/latest) and download these three files under **Assets**.

![The three files under Assets](images/1-download.png)

### 2. Install Zentra

Run `Zentra_X.Y.Z_x64-setup.exe`. It doesn't need administrator rights. The installer isn't code-signed yet, so Windows may warn you: click **More info**, then **Run anyway**. Do this only for a file downloaded from this page.

![More info, then Run anyway](images/2-smartscreen.png)

Read the license agreement and click **I Agree**. Zentra is then in the Start menu.

![I Agree in the installer](images/3-installer.png)

### 3. Copy the Expert Advisors into MetaTrader 5

1. In MetaTrader 5, choose **File > Open Data Folder**.
2. Open `MQL5`, then `Experts`, and copy `ZentraBridge.ex5` and `ZentraAlgo.ex5` there. They are already compiled.
3. In the **Navigator**, right-click **Expert Advisors** and choose **Refresh**.

### 4. Allow the connection

Choose **Tools > Options**, open the **Experts** tab and set it as in the picture:

- Tick **Allow algorithmic trading** and clear the four **Disable algorithmic trading...** boxes, so you don't have to turn it on again each time you change accounts.
- Tick **Allow WebRequest for listed URL**, double-click **add new URL**, type `127.0.0.1` and press Enter.
- Leave **Allow DLL imports** off. Zentra doesn't need it.

![The Experts tab of the options](images/4-options.png)

With these settings, every Expert Advisor on your charts can also trade on the next account you log in to. Check which account is open before you use strategies.

### 5. Attach ZentraBridge to a chart

Drag **ZentraBridge** from the Navigator onto any chart. One chart covers every symbol. **Algo Trading** in the toolbar must be on to place orders.

![Drag ZentraBridge onto a chart](images/5-attach.png)

Tick **Allow Algo Trading** to place orders from Zentra, then click **OK**.

![Allow Algo Trading, then OK](images/5-allow.png)

To run strategies live, attach **ZentraAlgo** the same way to a second chart: a chart holds only one Expert Advisor.

### 6. Open Zentra

Start Zentra from the Start menu and keep MetaTrader 5 open. When the two find each other, Zentra shows **Connected to MetaTrader 5**.

![Zentra with demo data](images/zentra.png)

### It doesn't connect

- `127.0.0.1` is in the list of step 4, without `http://`.
- ZentraBridge is on an open chart, and MetaTrader 5 is logged in to your account.
- The **Experts** tab at the bottom of MetaTrader 5 shows the reason.

### Upgrading from 0.6.0 or earlier

The native app installs alongside the older version and offers to import your charts, drawings, settings, and journal on first launch without touching your old data. Close the older app before launching the new one so they don't fight over the same MetaTrader 5 ports.

## License

Zentra is closed source. Its use is subject to the [Zentra End User License Agreement](LICENSE), in English and Vietnamese. Parts by others keep their own licences, listed in `licenses.txt` in the installation folder.

MetaTrader is a trademark of MetaQuotes Ltd. Zentra is not affiliated with MetaQuotes.
