# Goal Description

Develop an MT4 Expert Advisor (EA) based on the trading logic defined in the `New EA Dev.docx` document and the supplementary images (`Buy conditions.jpg` and `Sell Conditions.jpg`).

## Research Findings & Technical Strategy

Per your request, I conducted detailed web research on how MT4 interacts with custom `.ex4` indicators like `Agimat_TrendTube`, `AutoTrendChannels`, and `OrderBlocks.All-In-One`. Because these are compiled, closed-source files, they do not have a public, universal standard for buffer assignments.

1. **Agimat_TrendTube.ex4 & OrderBlocks.All-In-One.ex4:** 
   These will be accessed using MQL4's `iCustom()` function. Since the exact buffer indices (0-7) for the upper/lower tubes and green/red dots cannot be viewed without the source code (`.mq4`), I will program the EA to expose the **Buffer Indices as Input Parameters**. This ensures you can easily change them from the EA settings menu without needing to modify the code if the default educated guesses are incorrect.
2. **AutoTrendChannels.ex4:** 
   My research indicates that "Auto Trend Channel" indicators frequently do *not* use buffers. Instead, they dynamically draw **Chart Objects** (specifically, `TrendLine` objects) on the chart. Therefore, the EA will be programmed to scan all chart objects containing the indicator's name prefix and use `ObjectGetValueByShift()` to determine if the price has touched any of the M5, M15, M30, or H1 lines.
3. **Fail-safe Exit Clarification:** 
   As you clarified, the dots appear *under* a buy candle (green dot) and *above* a sell candle (red dot). Therefore, the fail-safe exit will trigger if a Buy trade's price falls below the specific **Green dot** that initiated the trade, and vice versa for Sells.

## Proposed Implementation

### 1. Buy Setup Logic
1. **Agimat Tube:** Price (Low) must touch or pierce into/lower than the **lower Agimat Tube**.
2. **Dot Signal:** **Green dot** appears under the signal candle.
3. **Candle Action:** The signal candle must be **bearish** (Close < Open).
4. **Previous Candle:** The candle previous to the signal candle must also be **bearish**.
5. **Trend Channel:** The signal candle OR previous candle must touch **ANY LOWER "Auto TrendChannel" line** (scanned via chart objects).
6. **Confirmation:** The candle following the signal candle must be **bullish** (Close > Open).
7. **Execution:** Enter a **Buy** order on the open of the next candle.

### 2. Sell Setup Logic
1. **Agimat Tube:** Price (High) must touch or pierce into/above the **upper Agimat Tube**.
2. **Dot Signal:** **Red dot** appears above the signal candle.
3. **Candle Action:** The signal candle must be **bullish** (Close > Open).
4. **Previous Candle:** The candle previous to the signal candle must also be **bullish**.
5. **Trend Channel:** The signal candle OR previous candle must touch **ANY UPPER "Auto TrendChannel" line** (scanned via chart objects).
6. **Confirmation:** The candle following the signal candle must be **bearish** (Close < Open).
7. **Execution:** Enter a **Sell** order on the open of the next candle.

### 3. Trade Management
- **Lot Size:** Fully editable input.
- **TP & SL Modes (Two Options):**
  - **Option A:** Standard Take Profit and Stop Loss (editable in pips/points).
  - **Option B:** "Lock Profit" mechanism. A dollar-based trailing stop where the user defines tiers (e.g., At $100 profit, lock $50. At $200 profit, lock $100). If profit retraces to the locked amount, the trade closes.
- **Fail-safe Exit:** If a Buy trade goes against the entry and price drops below the Green dot price, close the trade at break-even or a max editable pip loss. (Same inverse logic for Sells).

### 4. Time & Session Management
- **Daily Sessions:** 3 fully editable daily time windows (True/False, Start Time, End Time).
- **Time Limits:** Option to automatically close any open trades after a defined `X` hours.
- **Friday Filter:** True/False toggle to enable or disable trading on Fridays.
