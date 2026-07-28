---
name: longbridge-quote
description: Fetch market data (real-time quotes, candlesticks, depth, intraday, trades, capital flow, options, warrants) via the Longbridge / Longport OpenAPI Python SDK. TRIGGER when the user wants HK/US/CN stock data from Longbridge / 长桥 / Longport, references LONGPORT_APP_KEY, or imports `longport.openapi` / `longbridge.openapi`. Also use when adding a Longbridge data source to this project's `data_provider/`.
---

# Longbridge Quote (行情) Skill

Use the Longport OpenAPI Python SDK to retrieve market data for HK / US / A-share / option / warrant securities.

## Install

```bash
pip install longport
```

The package name `longbridge` (legacy) and `longport` (current) both exist; **prefer `longport`** for new code. The newer SDK exposes `from longport.openapi import ...`.

## Authenticate (env vars)

The SDK reads credentials from these environment variables:

| Variable | Description |
| --- | --- |
| `LONGPORT_APP_KEY` | App Key from Longbridge developer center |
| `LONGPORT_APP_SECRET` | App Secret |
| `LONGPORT_ACCESS_TOKEN` | Access Token (rotate periodically) |

Optional regional gateway override: `LONGPORT_HTTP_URL`, `LONGPORT_QUOTE_WS_URL`, `LONGPORT_TRADE_WS_URL`.

```python
from longport.openapi import Config, QuoteContext

config = Config.from_env()  # reads LONGPORT_* env vars
ctx = QuoteContext(config)
```

In this project, store these in `.env` and load via `config.py` (mirror the existing pattern for tushare / akshare keys). Never commit secrets — `.env` is already in `.gitignore`.

## Symbol convention

`<ticker>.<market>`:
- HK: `700.HK`
- US: `AAPL.US`, `TSLA.US`
- CN: `000001.SZ`, `600000.SH`

## Common calls

### Real-time quote
```python
resp = ctx.quote(["700.HK", "AAPL.US", "000001.SZ"])
for q in resp:
    print(q.symbol, q.last_done, q.volume, q.turnover)
```

### Candlesticks (K线)
```python
from longport.openapi import Period, AdjustType

# Last N bars
bars = ctx.candlesticks("AAPL.US", Period.Day, 100, AdjustType.ForwardAdjust)

# By date range
from datetime import date
bars = ctx.history_candlesticks_by_date(
    "AAPL.US", Period.Day, AdjustType.ForwardAdjust,
    start=date(2026, 1, 1), end=date(2026, 5, 1),
)

# By offset from a pivot
from longport.openapi import HistoryCandlesticksQueryType
bars = ctx.history_candlesticks_by_offset(
    "AAPL.US", Period.Min_5, AdjustType.ForwardAdjust,
    forward=True, count=200, time=None,
)
```

Periods: `Min_1, Min_5, Min_15, Min_30, Min_60, Day, Week, Month, Year`.

### Order book depth
```python
depth = ctx.depth("700.HK")
for bid in depth.bids: print("BID", bid.price, bid.volume, bid.order_num)
for ask in depth.asks: print("ASK", ask.price, ask.volume, ask.order_num)
```

### Intraday & trades
```python
ticks = ctx.intraday("700.HK")          # minute-level price/volume
trades = ctx.trades("700.HK", count=50) # latest tick-by-tick trades
```

### Capital flow / distribution
```python
flow = ctx.capital_flow("700.HK")              # intraday net inflow series
dist = ctx.capital_distribution("700.HK")      # large/medium/small order split
```

### Market temperature (sentiment)
```python
from longport.openapi import Market
temp = ctx.market_temperature(Market.HK)
```

### Options & warrants
```python
expiries = ctx.option_chain_expiry_date_list("AAPL.US")
issuers = ctx.warrant_issuers()
```

### Watchlist
```python
groups = ctx.watchlist()
for g in groups:
    print(g.id, g.name, [s.symbol for s in g.securities])
```

### Streaming / push
```python
from longport.openapi import SubType, PushQuote

def on_quote(symbol: str, q: PushQuote):
    print(symbol, q.last_done, q.volume)

ctx.set_on_quote(on_quote)
ctx.subscribe(["700.HK"], [SubType.Quote, SubType.Depth, SubType.Trade], is_first_push=True)
# … keep the process alive …
ctx.unsubscribe(["700.HK"], [SubType.Quote])
```

For non-blocking apps use `AsyncQuoteContext` from `longport.openapi`.

## Integrating with this project

This repo already has `data_provider/{akshare,baostock,efinance,tushare,yfinance}_fetcher.py` plus `data_provider/base.py`. To add Longbridge:

1. Create `data_provider/longbridge_fetcher.py` subclassing the base fetcher in `data_provider/base.py`.
2. Lazy-import `longport.openapi` so the dependency stays optional.
3. Map the project's symbol format to Longbridge's `.HK / .US / .SZ / .SH` suffix convention.
4. Surface `LONGPORT_*` env vars in `.env.example` and `config.py` next to the existing API keys.
5. Register the new fetcher in `data_provider/__init__.py`.

## Rate limits & gotchas

- Quote API requires a valid Longbridge brokerage account; sandbox is limited.
- Real-time push needs a persistent WebSocket — keep the `QuoteContext` alive; don't create one per call.
- `Decimal` (not `float`) is required for prices in trade calls; quotes return `Decimal` too.
- HK quotes have a delayed tier for non-subscribers — confirm the user's market data entitlement before relying on `last_done`.
- Candlestick timestamps are exchange-local; convert to UTC before joining with other sources.

## References

- SDK on PyPI: https://pypi.org/project/longport/
- API reference: https://longportapp.github.io/openapi/python/
- Source: https://github.com/longportapp/openapi
