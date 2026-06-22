# Gemini Quant Challenge Market Maker

An event-driven crypto market making bot for the Gemini Quant Trading Challenge. The project includes a live trading loop, Gemini REST/WebSocket connectivity, local order-state tracking, risk controls, and a reusable backtest engine for evaluating the underlying strategy before deployment.

> This repository is for research and competition use. It is not financial advice, and live trading can lose money. Always test with small size, sandbox credentials, and strict risk limits before enabling production trading.

## What This Bot Does

The bot runs an adaptive multi-level market making strategy:

- Maintains live Gemini order book and trade-derived candle state.
- Computes a fair value from mid price, microprice, volatility, momentum, VWAP deviation, book imbalance, and inventory.
- Places maker-or-cancel limit quotes on both sides of the book.
- Adjusts spread and quote skew according to volatility, daily ROE, and current inventory.
- Preserves queue priority by replacing quotes only when price drift exceeds a configured threshold.
- Runs pre-trade risk checks before every order.
- Polls REST order status for fills and late fills.
- Cancels orders and attempts to flatten exposure when kill-switch conditions trigger.

## Repository Layout

```text
src/
  backtest/          Event-driven backtest engine, fill simulator, metrics, data loading
  core/              Gemini REST client, WebSocket client, local order tracker
  data/              Order book, candle aggregation, market microstructure features
  risk/              Position limits, PnL state, circuit breakers, kill-switch logic
  strategy/          Base strategy interface and AdaptiveMarketMaker implementation
  utils/             Config and logging helpers

scripts/
  start_trading.sh   tmux-based live trading launcher
  deploy.sh          EC2-oriented deployment helper

config/
  .env.example       Example environment variables

tests/               Unit tests for strategy, risk, data, core, and backtest modules
AGENTS.md            Codex/agent workflow and skill instructions used during iteration
Suggestions.txt      Review notes and improvement backlog
```

## Core Strategy

The main strategy lives in `src/strategy/market_maker.py` as `AdaptiveMarketMaker`.

It returns a `QuoteSet` containing multiple bid and ask levels. Each quote has:

- `side`: buy or sell
- `price`: limit price
- `size_usd`: desired notional size
- `level`: quote depth level, where level 0 is closest to fair value

The strategy waits for a small candle warm-up period before quoting. After warm-up, it computes:

### 1. Adaptive Spread

The base half-spread is scaled by realized volatility:

```text
vol_multiplier = max(1.0, realized_volatility / 50.0)
half_spread_bps = base_spread_bps * vol_multiplier / 2
```

The spread is then clipped between configured minimum and maximum bounds.

### 2. Score-Aware Spread

The Gemini challenge score is volume-sensitive, so the strategy can adjust aggressiveness based on daily ROE:

- Deep loss day: widen spreads to reduce adverse selection.
- Profitable day: tighten spreads to increase fill probability and volume.

### 3. Fair Value Model

The quoted fair value starts from microprice when available, otherwise mid price:

```text
fair_value =
    base_price
  + momentum_shift
  + imbalance_shift
  + vwap_mean_reversion_shift
  + inventory_shift
```

Signals used:

- `micro_price`: top-of-book imbalance-aware price estimate
- `momentum`: recent directional move
- `book_imbalance`: depth imbalance across the first five book levels
- `vwap`: recent volume-weighted average price for mean reversion
- `inventory_shift`: pushes fair value away from the current position to encourage flattening

### 4. Inventory-Aware Quoting

Inventory control is built directly into the quote generation layer:

- Moderate inventory: slightly widens the accumulating side and tightens the reducing side.
- Heavy inventory: more aggressively skews quotes toward reducing exposure.
- At 70%+ of max inventory: quotes only the reducing side.

Example:

- If the bot is too long, it stops bidding at high inventory and only offers asks.
- If the bot is too short, it stops asking and only posts bids.

### 5. Requote Threshold

To avoid excessive cancel/replace churn, the strategy returns `None` if fair value has barely moved since the previous quote cycle. The live order updater also compares desired quotes against resting orders by side and level, keeping existing orders when drift is within `QUOTE_DRIFT_THRESHOLD_BPS`.

## Risk Management

Risk checks are implemented in `src/risk/limits.py` and `src/risk/monitor.py`.

The bot enforces:

- Maximum single-order notional
- Maximum signed position notional
- Maximum open order count
- Maximum position as a percentage of current balance
- Daily loss limit
- Kill-switch active state
- Invalid price and quantity rejection

Position-reducing orders are allowed even when the current position is already above limit, so the bot can move back toward flat instead of getting trapped.

The live loop also includes:

- Daily UTC PnL reset
- REST balance reconciliation
- Position reconciliation against exchange balances
- Fill polling for active and recently cancelled orders
- Kill-switch cancellation and IOC flattening attempt

## AI Skill Optimization Workflow

This project was structured to work well with agent-assisted development. The `AGENTS.md` file defines the project workflow and domain skills used to improve the bot safely.

Important skill areas:

- `crypto-market-data`: order book maintenance, candle aggregation, microstructure features
- `strategy-backtester`: backtest engine, fill simulation, Sharpe/drawdown/daily score metrics
- `risk-management`: position limits, daily loss limits, kill switches, reconciliation
- `websocket-trading`: Gemini Fast API market data and trading event handling
- `aws-ec2-deploy`: tmux/EC2 deployment and long-running process management
- `agent-python-reviewer` / `agent-code-reviewer`: post-change review for correctness and maintainability

The practical optimization loop is:

1. Change one strategy or risk parameter at a time.
2. Add or update tests around the behavior.
3. Run the backtest with deterministic seeds.
4. Review fill rate, volume, ROE, drawdown, and daily score.
5. Check live/backtest parity for risk behavior.
6. Promote only small, explainable changes to live trading.

This keeps strategy iteration disciplined instead of relying on one-off manual tuning.

## Installation

Use Python 3.11+.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a local `.env` file:

```bash
cp config/.env.example .env
```

Then fill in:

```text
GEMINI_API_KEY=...
GEMINI_API_SECRET=...
```

Never commit real API credentials.

## Configuration

The main configuration values are loaded from environment variables in `src/utils/config.py`.

Useful strategy and risk knobs:

```text
TRADING_PAIR=btcusd
MAX_POSITION_USD=500
MAX_DAILY_LOSS_USD=200
MAX_ORDER_USD=200
BASE_SPREAD_BPS=30
MIN_SPREAD_BPS=15
MAX_SPREAD_BPS=160
NUM_LEVELS=3
LEVEL_SIZES_USD=50,35,25
LEVEL_SPREADS=1.0,1.3,1.8
QUOTE_REFRESH_S=1.0
QUOTE_DRIFT_THRESHOLD_BPS=8
MAX_OPEN_ORDERS=20
```

USD pairs use two price decimals. BTC-denominated pairs use five price decimals.

## Backtesting

Run a synthetic-data backtest:

```bash
python3 src/run_backtest.py
```

Run a parameterized backtest:

```bash
python3 src/run_backtest.py \
  --symbol ethusd \
  --days 30 \
  --capital 3000 \
  --spread-bps 32 \
  --max-position 500 \
  --max-order 200 \
  --fill-prob 0.7
```

Run with a CSV or parquet data file:

```bash
python3 src/run_backtest.py --data-file data/ethusd_1m.csv
```

Download Gemini candles before running:

```bash
python3 src/run_backtest.py --download --symbol ethusd --timeframe 1m
```

Backtest output includes total PnL, volume, fees, fills, Sharpe ratio, drawdown, average position, and daily challenge-style scores.

## Live Trading

After configuring `.env`, start directly:

```bash
python3 -m src.main
```

Or use the tmux launcher:

```bash
bash scripts/start_trading.sh
```

Restart an existing tmux session:

```bash
bash scripts/start_trading.sh --restart
```

View logs:

```bash
tail -f logs/trading.log
```

Stop the tmux session:

```bash
tmux send-keys -t trading C-c
```

## Tests

Run the test suite:

```bash
pytest
```

Run with coverage:

```bash
pytest --cov=src
```

The current tests cover:

- Market maker quote generation
- Inventory skew behavior
- Requote threshold behavior
- Risk limit approval and rejection paths
- PnL and position monitoring
- Order book and candle aggregation
- Backtest engine, simulator, metrics, and data loading
- REST client and local order tracker behavior

## Development Notes

Suggested workflow:

```bash
pytest tests/strategy tests/risk tests/backtest
python3 src/run_backtest.py --days 30 --seed 42
```

When changing strategy logic, prefer tests that validate behavior directly:

- Wider spreads under high volatility
- No crossed quotes
- No accumulating-side quotes at high inventory
- Position-reducing orders pass risk checks
- Backtest and live paths use equivalent risk rules

## Safety Checklist Before Live Use

- Start with small `MAX_ORDER_USD` and `MAX_POSITION_USD`.
- Confirm API credentials are correct and restricted.
- Run backtests with several seeds and volatility assumptions.
- Run `pytest` before deployment.
- Monitor logs during the first live session.
- Verify kill-switch behavior and order cancellation.
- Keep enough USD and base inventory for the intended quote sides.

## License

Add your preferred license before publishing. If this is for a competition submission, check the Gemini Quant Trading Competition terms before choosing an open-source license.
