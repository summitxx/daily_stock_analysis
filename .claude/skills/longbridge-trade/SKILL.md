---
name: longbridge-trade
description: Place and manage orders, query positions / balances / executions / margin via the Longbridge (Longport) OpenAPI Python SDK TradeContext. TRIGGER when the user wants to submit/cancel/replace orders, query account balance, stock positions, fund positions, today's or historical orders/executions through Longbridge / 长桥 / Longport, or imports `TradeContext`.
---

# Longbridge Trade (交易) Skill

Use the Longport OpenAPI Python SDK to execute and monitor trades on Longbridge brokerage accounts.

## Install & auth

```bash
pip install longport
```

Same env vars as the quote skill — `LONGPORT_APP_KEY`, `LONGPORT_APP_SECRET`, `LONGPORT_ACCESS_TOKEN`. The token must be issued for an account with **trading permission** (different scope from quote-only tokens).

```python
from longport.openapi import Config, TradeContext
config = Config.from_env()
ctx = TradeContext(config)
```

## Submit order

```python
from decimal import Decimal
from longport.openapi import OrderType, OrderSide, TimeInForceType

resp = ctx.submit_order(
    symbol="700.HK",
    order_type=OrderType.LO,           # LO=limit, MO=market, ELO=enhanced limit, AO=at auction, ALO=at-auction limit
    side=OrderSide.Buy,                # Buy / Sell
    submitted_quantity=Decimal("500"),
    time_in_force=TimeInForceType.Day, # Day / GoodTilCanceled / GoodTilDate
    submitted_price=Decimal("50"),     # required for limit orders
    remark="strategy-A",
)
print(resp.order_id)
```

`OrderType` covers most venues; for US after-hours use `OrderType.LO` with the appropriate session flag, or `OutsideRTH` parameter where supported.

## Cancel / replace

```python
ctx.cancel_order(order_id="…")

ctx.replace_order(
    order_id="…",
    quantity=Decimal("300"),
    price=Decimal("51.5"),
)
```

## Query orders

```python
from datetime import datetime, timedelta
from longport.openapi import OrderStatus, Market

# Today's orders (open + filled today)
today = ctx.today_orders(
    symbol=None,          # filter optional
    status=[OrderStatus.NotReported, OrderStatus.Filled, OrderStatus.PartialFilled],
    side=None, market=None,
)

# Historical orders
hist = ctx.history_orders(
    symbol=None,
    status=None,
    side=None, market=Market.HK,
    start_at=datetime.now() - timedelta(days=30),
    end_at=datetime.now(),
)

# Single order detail
detail = ctx.order_detail(order_id="…")
```

## Executions (成交)

```python
today_fills = ctx.today_executions(symbol=None, order_id=None)
hist_fills  = ctx.history_executions(
    symbol=None,
    start_at=datetime.now() - timedelta(days=7),
    end_at=datetime.now(),
)
```

## Account state

```python
bal       = ctx.account_balance()                     # cash, net assets, buying power per currency
positions = ctx.stock_positions(symbols=None)         # holdings, cost basis, available qty
funds     = ctx.fund_positions(symbols=None)
margin    = ctx.margin_ratio(symbol="700.HK")         # initial / maintenance margin
flow      = ctx.cash_flow(
    start_at=datetime.now() - timedelta(days=7),
    end_at=datetime.now(),
)
```

## Pre-trade sizing

```python
from longport.openapi import OrderSide, OrderType
est = ctx.estimate_max_purchase_quantity(
    symbol="700.HK",
    order_type=OrderType.LO,
    side=OrderSide.Buy,
    price=Decimal("50"),
)
print(est.cash_max_qty, est.margin_max_qty)
```

## Streaming order updates

```python
from longport.openapi import TopicType, PushOrderChanged

def on_order(evt: PushOrderChanged):
    print(evt.order_id, evt.status, evt.executed_quantity, evt.executed_price)

ctx.set_on_order_changed(on_order)
ctx.subscribe([TopicType.Private])
```

For async: `AsyncTradeContext` mirrors the sync API.

## Safety checklist before placing live orders

1. **Confirm account / market**: positions and balance reflect the right account; the token is not pointed at a paper / sandbox by mistake.
2. **Use `Decimal`**, never `float`, for `quantity` and `price`.
3. **Sanity-check quantity** against `estimate_max_purchase_quantity` and `account_balance` buying power before submitting.
4. **Validate symbol suffix** — `.HK / .US / .SZ / .SH` mismatches silently route to a different market.
5. **Idempotency** — Longbridge does not de-dupe by `remark`; pass a unique client-side ID and check `today_orders` before resubmitting after a network error.
6. **Time-in-force** — `Day` orders are cancelled at session close; use `GoodTilCanceled` only when the strategy expects it.
7. **Trading hours** — `MO` (market) outside RTH is rejected; use `LO` with appropriate session settings.
8. **Never auto-submit live orders without an explicit user confirmation** in the conversation. Default to dry-run / printing the order request and asking the user to approve before calling `submit_order`.

## Common errors

- `401 / invalid token` → token expired or scope lacks trading permission.
- `Insufficient buying power` → call `estimate_max_purchase_quantity` first.
- `Symbol not tradable` → market closed, or instrument not enabled for the account.
- `Price tick invalid` → round to the venue's tick size before submitting.

## References

- SDK on PyPI: https://pypi.org/project/longport/
- API reference: https://longportapp.github.io/openapi/python/
- Trade API docs: https://open.longportapp.com/docs/trade
- Source: https://github.com/longportapp/openapi
