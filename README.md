# Stock Market Performance Analysis

Compare Apple, Microsoft, Netflix and Google share prices over a three-month window. The notebook downloads historical prices with `yfinance` and plots them with Plotly.

---

![Workflow: Load daily market prices. Calculate trends and moving averages. Compare performance across companies](demo-workflow.gif)

## Project Overview

This project analyses and compares the stock market performance of 4 major tech companies — **Apple, Microsoft, Netflix, and Google** — using live financial data fetched directly from Yahoo Finance.

**Key Questions Answered:**
- How did each stock perform over the last 3 months?
- Which stock showed the strongest growth?
- What are the price trends, highs, lows, and trading volumes?

---

## Companies Analysed

| Ticker | Company |
|---|---|
| `AAPL` | Apple Inc. |
| `MSFT` | Microsoft Corporation |
| `NFLX` | Netflix Inc. |
| `GOOG` | Alphabet Inc. (Google) |

**Data Period:** Last 3 months (dynamically fetched at runtime)

---

## Data Features

| Column | Description |
|---|---|
| `Ticker` | Stock symbol |
| `Date` | Trading date |
| `Open` | Opening price |
| `High` | Daily high price |
| `Low` | Daily low price |
| `Close` | Closing price |
| `Adj Close` | Adjusted closing price |
| `Volume` | Number of shares traded |

---

## Analysis Workflow

1. **Install & Import Libraries** — `yfinance`, `pandas`, `plotly`
2. **Fetch Live Data** — Download last 3 months of OHLCV data for all 4 tickers using `yfinance`
3. **Data Wrangling** — Concatenate multi-ticker DataFrames, reset index
4. **Interactive Visualisation** — Plot closing price trends per ticker using Plotly Express line charts
5. **Performance Comparison** — Compare price movements across all 4 stocks on a single chart

---

## Sample Price Snapshot (March–June 2023)

| Ticker | Start Price (~) | End Price (~) | Trend |
|---|---|---|---|
| AAPL | $151 | $181 | +20% |
| MSFT | $255 | $335 | +31% |
| NFLX | $315 | $400 | +27% |
| GOOG | — | — | Upward |

The saved [price chart](Images/Performance.png) and [faceted view](Images/Faceted%20Chart.png) show the earlier run. Each fresh download uses the current date and the preceding three calendar months.

---

## Tech Stack

- Python 3.x
- Pandas
- yfinance
- Plotly Express
- datetime

---

## Project Structure

```
Stock-Market-Performance-Analysis/
│
└── Code/
    └── Stock_Market_Performance_Analysis.ipynb   # Full analysis notebook
```

---

## Getting Started

### Prerequisites

```bash
python -m pip install notebook yfinance pandas plotly statsmodels
```

### Run the Notebook

```bash
jupyter notebook Code/Stock_Market_Performance_Analysis.ipynb
```

The download cell needs internet access. The final Apple–Microsoft scatter plot requests an OLS trendline, which uses `statsmodels`. If the packages are already installed in your kernel, skip the notebook's opening `!pip install` cell.

See [how to check the downloaded columns and save a fixed snapshot](docs/price-inputs.md) or [why the rolling charts start with gaps](docs/rolling-windows.md).

---

## Key Concepts Demonstrated

- **Live Data Fetching** — Using `yfinance` to pull real financial data via API
- **Multi-ticker Analysis** — Combining data from multiple stocks into a single DataFrame
- **Interactive Visualisation** — Plotly line charts with hover, zoom, and pan
- **Time Series Analysis** — Tracking price movements over a 3-month window
- **Comparative Analysis** — Side-by-side performance of multiple companies

---

## Author

**Osho Muralidaran**  
[LinkedIn](https://www.linkedin.com/in/osho-m) · [GitHub](https://github.com/osho-m)
