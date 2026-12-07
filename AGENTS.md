# Handoff notes

Python day-trading bot (Alpaca, paper or live). See README.md for setup and config. Run tests with `pytest` (19 tests, fake broker, no keys needed).

## Layout
- `broker.py`: `Broker` interface (get_bars, place_order, place_bracket_order, get_positions, close_all, cancel_all_orders, get_account, plus get_clock and get_fills) and `create_broker()`. Add new brokers here.
- `alpaca_broker.py`: Alpaca adapter via alpaca-py. **Never run against the real Alpaca API yet**; only imports and request construction were checked.
- `bot.py`: live loop, risk rules, flatten, kill switch (STOP file), trade logging.
- `strategy.py`: `Strategy.signals(bars)` returns +1/-1/0 per bar. Default `VwapMaCross`. Shared with the backtest.
- `backtest.py`: per-symbol simulation (no portfolio-wide limits).
- `config.py` / `config.yaml`: validated settings, hot-reloaded each cycle except mode, broker, data_feed.
- `trade_log.py`: trades.csv and summary text.

## Decisions to keep
- `max_total_capital_at_risk` means total dollars deployed, not stop-loss dollars.
- Daily P&L is broker `equity - last_equity`.
- Every entry is a bracket order, so stop and target live at the broker.
- On any API or data failure: no new trades, try to flatten.
- Live mode requires typing "I understand this uses real money".
- Keys live only in `.env` (git-ignored), with separate `ALPACA_PAPER_*` and `ALPACA_LIVE_*` variables.

## Not done / known gaps
- No real-API test yet. Start with paper mode and check bot.log.
- Backtest ignores max positions, total capital and daily loss limit.
- Whole shares only; shorts need a margin account with shorting enabled.

## Security
Alpaca paper keys were pasted into an earlier chat. Revoke and regenerate them in the Alpaca dashboard before use. Do not commit `.env`.
