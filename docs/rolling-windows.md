# Read the rolling charts

The [Apple moving-average chart](../Images/AAPL%20average.png) compares the daily close with two trailing means. Each window counts rows for one ticker. With complete data, the first nine rows lack `MA10` and the first nineteen lack `MA20`.

The [volatility plot](../Images/Volatality.png) uses the standard deviation of ten consecutive percentage changes. That takes eleven closing prices. The notebook groups the percentage changes by ticker, then rolls across the resulting series. To keep the rolling window inside each ticker even if the rows arrive interleaved, use this after resetting the index.

```python
df = df.sort_values(["Ticker", "Date"]).copy()
df["Volatility"] = df.groupby("Ticker")["Close"].transform(
    lambda close: close.pct_change(fill_method=None).rolling(10).std()
)
print(df.groupby("Ticker")["Volatility"].count())
```

A value of `0.02` represents a 2% standard deviation of daily changes over that window. The chart uses daily units. A missing price also leaves a gap in the return series, which can delay the next complete window.
