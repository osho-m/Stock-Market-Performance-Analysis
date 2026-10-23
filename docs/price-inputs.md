# Check one download before combining tickers

The download loop passes a single symbol to `yf.download` on each iteration. The plotting cells expect a single column named `Close` after concatenation. If the download has two column levels, inspect `data.columns` before appending it to `df_list`.

Use this in place of the original loop to handle both flat columns and a two-level index with the symbol on the last level.

```python
df_list = []
for ticker in tickers:
    data = yf.download(ticker, start=start_date, end=end_date)
    if data.empty:
        raise ValueError(f"No rows returned for {ticker}")
    if isinstance(data.columns, pd.MultiIndex):
        data = data.xs(ticker, axis=1, level=-1)
    if "Close" not in data.columns:
        raise KeyError(f"{ticker}: {data.columns.tolist()}")
    df_list.append(data)
```

Continue with the notebook's `pd.concat` and `reset_index` cells. Check `df.groupby('Ticker')['Date'].agg(['min', 'max', 'count'])` to see the actual trading dates for each series.

To reproduce a chart later, save the combined frame before adding rolling columns with `df.to_csv('prices.csv', index=False)`. Reload it with `pd.read_csv('prices.csv', parse_dates=['Date'])` in place of the download and reset cells.
