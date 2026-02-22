# How to Use the Repetitive Patterns Indicator in TradingView

1.  **Open TradingView:**
    - Go to [TradingView](https://www.tradingview.com/).
    - Open any chart (e.g., BTCUSD, ES1!, etc.).

2.  **Open the Pine Editor:**
    - At the bottom of the screen, click on "Pine Editor".

3.  **Create a New Indicator:**
    - Click on "Open" > "New blank indicator".

4.  **Paste the Code:**
    - Delete any existing code in the editor window.
    - Copy the entire content of `RepetitivePatterns.pine` provided in this repository.
    - Paste it into the Pine Editor.

5.  **Save the Script:**
    - Click "Save" (or press Ctrl+S / Cmd+S).
    - Give it a name, e.g., "Repetitive Patterns - Fractal Breakout".

6.  **Add to Chart:**
    - Click "Add to Chart" at the top right of the Pine Editor.

7.  **Adjust Settings:**
    - You can change the "Fractal Period" (sensitivity) and "Trend Filter EMA Period" by clicking the gear icon (Settings) on the indicator label on the chart.

## Strategy Overview

This indicator detects repetitive market structures using **Fractals** (Bill Williams Fractals).

-   **Fractals:** Identifies local highs and lows.
-   **Trend Filter:** Uses a 200-period Exponential Moving Average (EMA).
    -   **Uptrend:** Price is above the 200 EMA.
    -   **Downtrend:** Price is below the 200 EMA.
-   **Buy Signal:** When price breaks above the most recent fractal high while in an uptrend.
-   **Sell Signal:** When price breaks below the most recent fractal low while in a downtrend.

This strategy aims to capture trend continuation breakouts after a period of consolidation (pattern formation).
