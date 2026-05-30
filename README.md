# Claude CLI Prompt: Kronos + SwingBot Integration Plan

Use this prompt in Claude CLI from the `crypto-swing-bot` repo root:

```text
You are working in the crypto-swing-bot repository.

Use Superpowers rigorously:
1. Start with superpowers:using-superpowers.
2. Use superpowers:brainstorming before implementation.
3. Do not write code during brainstorming.
4. Explore the current project context first.
5. Ask clarifying questions one at a time only if needed.
6. Propose 2-3 integration approaches with tradeoffs.
7. Present a concise design and wait for approval.
8. After approval, write the design spec to docs/superpowers/specs/YYYY-MM-DD-kronos-integration-design.md.
9. Then use superpowers:writing-plans to create a full implementation plan at docs/superpowers/plans/YYYY-MM-DD-kronos-integration.md.
10. The plan must be TDD-oriented, task-by-task, with exact file paths, test commands, expected results, and frequent commits.

Goal:
Draft an implementation plan to integrate the Kronos forecasting framework into this crypto swing trading bot as an optional forecast-based signal, without replacing the existing trading/risk architecture.

Reference repository:
Kronos: https://github.com/shiyu-coder/Kronos

Context from prior analysis:
- SwingBot is a Python 3.11+ Alpaca crypto swing bot with FastAPI backend, React/Vite dashboard, SQLite state, and pytest tests.
- The core live loop is src/swingbot/orchestrator.py.
- Entry decisions flow through:
  - src/swingbot/types.py: MarketContext, SignalResult, ConfluenceResult
  - src/swingbot/signals/base.py: Signal protocol
  - src/swingbot/confluence.py: signal registry and weighted ConfluenceEngine
  - src/swingbot/regime.py: trend regime gate
  - src/swingbot/risk.py: sizing and circuit breakers
  - src/swingbot/backtest.py: lookahead-safe historical replay
- Existing signal modules live in src/swingbot/signals/.
- Existing signals include oversold, vwap, relative_strength, and fvg. FVG is currently placeholder-like and should not be the integration point unless there is a strong reason.
- Kronos exposes:
  - model.Kronos
  - model.KronosTokenizer
  - model.KronosPredictor
- KronosPredictor.predict(df, x_timestamp, y_timestamp, pred_len, T, top_k, top_p, sample_count, verbose) accepts historical OHLCV-style data and returns predicted open/high/low/close/volume/amount.
- Kronos expects price columns open/high/low/close, optional volume and amount. SwingBot candles use ts/open/high/low/close/volume.
- Kronos dependencies include torch, huggingface_hub, einops, safetensors, tqdm, numpy, pandas.
- Recommended integration shape:
  - Add Kronos as an optional dependency or clearly isolated integration.
  - Add a Kronos adapter/service wrapper that loads model/tokenizer once.
  - Add a new Signal implementation, likely src/swingbot/signals/kronos_forecast.py.
  - Register it in src/swingbot/confluence.py as "kronos_forecast".
  - Convert SwingBot candle DataFrames into Kronos input.
  - Generate future timestamps from the active timeframe.
  - Forecast N bars ahead.
  - Convert forecast into a 0..1 long-entry score.
  - Keep existing regime gate, confluence threshold, ATR exits, risk manager, broker adapters, and live-mode guardrails unchanged.
  - Add cache/timeout/fallback behavior so inference failure does not crash or block trading indefinitely.
  - Extend backtesting carefully so it remains lookahead-safe. Ideally cache or precompute forecasts by candle timestamp for performance.
  - Add tests around scoring, data conversion, missing dependency behavior, confluence registration, and backtest/live-loop integration seams.

The design should consider at least these approaches:
1. In-process Kronos signal loaded inside SwingBot.
2. Separate local Kronos inference service called by SwingBot.
3. Offline/precomputed Kronos forecast feature used only in backtests/paper evaluation first.

Recommended direction:
Plan for a phased implementation:
- Phase 1: optional in-process adapter plus deterministic tests using a fake predictor, no real model downloads in unit tests.
- Phase 2: backtest support and forecast caching.
- Phase 3: dashboard/profile fields for configuring Kronos signal.
- Phase 4: optional real Kronos smoke test gated behind an environment variable.

Important constraints:
- Do not make network/model downloads part of normal tests.
- Do not require torch for users who do not enable the Kronos feature unless the design explicitly chooses otherwise and justifies it.
- Do not bypass SwingBot's existing risk controls.
- Do not introduce live trading behavior until paper/backtest validation exists.
- Keep the implementation small and idiomatic to the existing codebase.
- Use existing dataclass/profile patterns where possible.
- Preserve the existing signal protocol: evaluate(ctx: MarketContext) -> SignalResult.
- Include specific tests and exact expected behavior.

Deliverable:
Create the design spec and implementation plan only. Do not implement code yet unless I approve the plan afterward.
```
