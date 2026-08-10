# Implement Market Analysis & Order Execution

Since we are building the `nkwuji` algorithm using the **Python MetaTrader5 (MT5) integration**, we cannot directly execute proprietary MT4 `.ex4` custom indicators (like Agimat Tube or OrderBlocks) to get their buffer values. Instead, as a quant developer, I propose we build **native Python quantitative equivalents** that replicate and even enhance the logic from your previous EA design, ensuring fast and robust signal generation.

## Proposed Changes

### 1. Market Analysis (Signal Generation in `engine/signals.py`)

I will implement a robust strategy using the `pandas_ta` library (or native Pandas calculations) to replicate the desired setup:

*   **Agimat TrendTube Equivalent -> Keltner Channels (KC) / Bollinger Bands:** We will use Keltner Channels (based on ATR) to identify dynamic overbought/oversold zones.
    *   *Buy:* Price pierces the Lower Channel.
    *   *Sell:* Price pierces the Upper Channel.
*   **OrderBlocks Dots Equivalent -> Fractals / Swing Points:** We will calculate local swing lows (for buy dots) and swing highs (for sell dots) using a rolling window.
*   **Auto TrendChannel Equivalent -> Linear Regression / Donchian Channels:** We will evaluate the macro trend direction and bounds.
*   **Candlestick Action:** The engine will strictly check the sequence of bearish/bullish candles before and after the swing points as confirmation.

### 2. Order Execution & Management (in `engine/execution.py`)

I will enhance the execution manager to handle sophisticated trade management:

*   **Initial SL & TP:** Orders will be sent to MT5 with calculated Stop Loss and Take Profit levels based on ATR (Average True Range) or fixed pips to ensure risk is bounded at execution.
*   **Lock Profit Mechanism (Trailing Stop):** I will implement the "Option B" trailing lock profit logic inside `check_and_close_position()`. It will monitor open positions and modify the Stop Loss once profit thresholds (e.g., $100, $200) are reached to lock in partial gains.
*   **Fail-Safe Exit:** The system will automatically close trades if the price aggressively breaks the opposite side of the identified Fractal/Swing Point.

### 3. Engine Config (in `engine/config.py`)

*   Add new configuration variables for the strategy parameters (e.g., Keltner Channel period, ATR multiplier, Profit Lock tiers in USD).

---

### Implementation Breakdown

#### [MODIFY] `engine/signals.py`
- Import necessary math/data libraries (Pandas, NumPy, or pandas_ta).
- Fetch OHLCV data using `mt5.copy_rates_from_pos()`.
- Compute Keltner Channels, Fractals, and Trend metrics.
- Implement the strict `CheckBuySignal` and `CheckSellSignal` logic based on the computed data.
- Return structured signal dictionaries (including the exact SL price based on the fractal).

#### [MODIFY] `engine/execution.py`
- Update `open_position()` to accept `sl` and `tp` prices and include them in the MT5 `ORDER_ACTION_DEAL` request.
- Implement `check_and_close_position()` to loop through open positions via `mt5.positions_get()`.
- Add the Logic for **Lock Profit** (modifying the order SL when in profit).
- Add the **Fail-safe** closure logic if the price invalidates the setup.

#### [MODIFY] `engine/config.py`
- Add parameters: `KC_PERIOD`, `KC_MULT`, `PROFIT_LOCK_TIERS` (e.g., `[(100, 50), (200, 100)]`), and `FAILSAFE_ATR_MULT`.

## Verification Plan

### Automated/Local Tests
- I will write a quick backtest or data-validation script in the `tools/` folder to verify that the signal generation accurately identifies the Keltner and Fractal setups on historical data without executing live trades.

### Manual Verification
- We can run `main.py` on your `Exness-MT5Trial` account with `TARGET_PAIRS` set to a fast-moving pair on a lower timeframe (e.g., M1 or M5) to observe the order execution and lock-profit modification in real-time.
