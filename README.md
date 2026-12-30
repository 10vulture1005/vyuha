<div align="center">

# 🔱 VYUHA Engine

### *High-Conviction Systematic Swing Trading Engine for Indian Equities*

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![FinBERT](https://img.shields.io/badge/NLP-ProsusAI%2FFinBERT-orange.svg)](https://huggingface.co/ProsusAI/finbert)
[![Vyuha Agent](https://img.shields.io/badge/LLM-Vyuha%20Agent-blueviolet.svg)](https://arxiv.org/abs/2412.20138)
[![SQLAlchemy 2.0](https://img.shields.io/badge/ORM-SQLAlchemy%202.0-red.svg)](https://www.sqlalchemy.org/)

**An event-driven equity accumulation system for NSE/BSE, with two strategy profiles: a swing engine (default) and Investor Mode, a long-horizon portfolio strategy.** Every performance figure in this README is labelled **backtest**, **out-of-sample** or **live** — see [Measured Results](#-measured-results) before quoting any number.

*Vyuha (व्यूह) — Sanskrit for "strategic formation", inspired by the Chakravyuha battle array from the Mahabharata.*

Vyuha ships with an optional **LLM-powered agent** ("Vyuha Agent") that wraps the [TradingAgents](https://arxiv.org/abs/2412.20138) multi-agent research framework from Tauric Research as a **Phase 7 LLM Cross-Check**. The framework is vendored unmodified at `tradingagents/` (v0.4.0) and pinned to Indian markets via `config/tradingagents.yaml`.

</div>

---

## 🚀 Install & Launch

```bash
# One-time install — copies the `vyuha` launcher to ~/.local/bin
bash scripts/install_cli.sh

# Pick any LLM provider (OpenRouter / Anthropic / OpenAI / Groq / Google /
# xAI / DeepSeek / Mistral / Ollama / OpenAI-compatible) and paste your key.
# Defaults to OpenRouter + NVIDIA Nemotron 3 Ultra with Groq as fallback:
vyuha setup

# Run interactively (banner + main menu):
vyuha

# Run a single ticker:
vyuha single RELIANCE --full

# Cross-check every watchlist symbol:
vyuha portfolio

# Backfill realised outcomes:
vyuha resolve

# Run the pipeline (this is what CI runs — one process per stage):
./scripts/run_pipeline.sh swing             # daily, prints the digest
./scripts/run_pipeline.sh swing --send-telegram
./scripts/run_pipeline.sh swing --list      # stages, nothing runs
./scripts/run_pipeline.sh swing technical   # a single stage

# Crew-orchestrated variant (same phases, single process):
python scripts/run_daily_pipeline.py        # daily
python scripts/run_daily_pipeline.py --weekly

# Investor Mode (long-horizon portfolio profile — see docs/investor_mode.md):
export STRATEGY_MODE=investor
vyuha invest daily                          # signals, targets, orders, Telegram
vyuha invest status                         # current book
vyuha invest backtest                       # full study + robustness sweeps
vyuha invest backtest --quick               # skip robustness
```

---

## 🔴 Live Forward Test Performance

<!-- LIVE_STATS_START -->
> **Last Updated:** `2026-12-30` | **Total Value:** `₹93,599.54` | **Cash:** `₹29,852.53`

<div align="center">

| Metric | Value | Graphic |
|---|---|---|
| **Net PnL** | 🔴 ₹-9,400.46 (-9.13%) | - |
| **Win Rate** | 0.0% | ░░░░░░░░░░░░░░░ |
| **Max Drawdown** | -6.40% | █████░░░░░░░░░░ |
| **Portfolio Heat** | 5.00% / 6.00% | █████████████░░ |

</div>

### 💼 Current Open Positions (5 / 8)

| Symbol | Qty | Avg Buy | Trailing Stop | Risk/Share | Pattern |
|---|---|---|---|---|---|
| **SCHNEIDER** | 11 | ₹1,054.60 | ₹981.62 | ₹84.36 | `ORDER_BLOCK` |
| **J&KBANK** | 82 | ₹139.65 | ₹128.13 | ₹11.52 | `ORDER_BLOCK` |
| **ENGINERSIN** | 38 | ₹310.45 | ₹305.78 | ₹24.95 | `ORDER_BLOCK` |
| **NAM-INDIA** | 13 | ₹1,010.00 | ₹949.94 | ₹71.57 | `ORDER_BLOCK` |
| **CUMMINSIND** | 4 | ₹4,323.00 | ₹4,090.60 | ₹232.40 | `ORDER_BLOCK` |
<!-- LIVE_STATS_END -->

<!-- ORDER_BLOCK_START -->
### 🧱 Order-Block Candidates (2026-11-19)

| Symbol | Entry (₹) | Stop (₹) | Strength | Vol ratio |
|---|---|---|---|---|
| **BALRAMCHIN** | ₹635.02 | ₹584.90 | 8.27 | 7.47x |
| **GRANULES** | ₹808.00 | ₹742.40 | 8.09 | 4.70x |
| **USHAMART** | ₹463.00 | ₹432.52 | 7.57 | 1.70x |
| **SPLPETRO** | ₹697.30 | ₹645.20 | 7.49 | 1.77x |
| **BAJFINANCE** | ₹1,090.00 | ₹1,027.13 | 7.18 | 1.21x |

*First-touch limit (Mode A), stop = entry − 2.0× lagged ATR, from a 41-symbol watchlist scan on the 2026-11-19 session. Regime GREEN, VIX 16.11 (not extreme). `USHAMART` is already held (31 sh) — the allocator blocks pyramiding. VIX extreme blocks entries per engine rules.*
<!-- ORDER_BLOCK_END -->

---

## 📊 Measured Results

Every figure below is labelled **backtest**, **out-of-sample**, **simulation** or **live**. Nothing on this page is a fund track record.

### 📈 5-Year Backtest Results (backtest, net of friction)

> **5-Year Hardened Point-in-Time Backtest** (Jan 2021 – Jan 2026) | ₹1,00,000 Initial + ₹1,000/month SIP
> Net of all friction: STT, Exchange charges, SEBI fees, DP charges, and slippage

<div align="center">

![5-Year Backtest Equity Curve](docs/images/backtest_equity_curve_5yr.png)

</div>

| Metric | Original Strategy | Hardened Strategy (Current Baseline) |
|--------|-------------------|-------------------------------------|
| **CAGR** | 21.39% *(backtest)* | **19.09%** *(backtest)* |
| **Max Drawdown** | -24.49% | **-16.52%** *(31.5% Drawdown Reduction)* |
| **Win Rate** | 34.01% | **33.99%** |
| **Avg R-Multiple** | 0.29R | **0.24R** |
| **Total Trades** | 361 | **479** |
| **Max Positions** | 5 | **8** *(Lower Single-Stock Risk)* |
| **Exit Mode** | Multi-Tier Exits | **Trailing Stop Only** |
| **Scan Universe** | Top 50 | **Top 150** *(Point-in-Time)* |
| **Volatility-Scaled ATR** | Disabled | **Enabled (Dynamic ATR Ratchet)** |

> [!NOTE]
> Running the backtest script automatically generates an institutional tear sheet (Sharpe, Sortino, monthly return heatmap, drawdown breakdown) using **QuantStats**, saved directly to `scratch/stats_report.html`.

### 🔮 10-Year Future Return Projections (Monte Carlo, simulation)

Using **10,000 Monte Carlo simulations** based on empirical 5-year strategy statistics (CAGR μ = 25.10%, annual volatility σ = 18.5%), here is the statistical probability distribution over a **10-year horizon (2026 – 2036)**. This is a **simulation**, not a forecast:

<div align="center">

![10-Year Monte Carlo Projection](docs/images/10yr_monte_carlo_projection_2k_sip.png)

</div>

#### Wealth Projection Matrix (Initial ₹1,00,000 + ₹2,000/month SIP)
*Total Principal Deposited Over 10 Years = **₹3,40,000***

| Scenario / Percentile | Projected Portfolio Value | Net Profit | Return Multiple |
|---|---|---|---|
| **P10 (Pessimistic / Bear Case)** | **₹8,68,959** | +₹5,28,959 | **2.6x** |
| **P25 (Conservative Case)** | **₹11,67,912** | +₹8,27,912 | **3.4x** |
| **P50 (Median Expectancy)** | **₹16,39,270** | **+₹12,99,270** | **4.8x** |
| **P75 (Optimistic Case)** | **₹22,78,558** | +₹19,38,558 | **6.7x** |
| **P90 (Bull Market Case)** | **₹30,45,604** | **+₹27,05,604** | **9.0x** |

### 🛡️ FinBERT Sentiment Veto Impact (backtest estimate)

Activating **FinBERT (Phase 3 Governance Gate)** in forward-testing filters out single-stock landmines (SEBI probes, auditor resignations, fraud allegations). The "with FinBERT" column is a **backtest estimate** — it is not yet a live forward-test result:

<div align="center">

![FinBERT Impact Comparison](docs/images/finbert_impact_comparison.png)

</div>

| Metric | Without FinBERT (Backtest) | WITH FinBERT (Estimated) |
|---|---|---|
| **CAGR** | 25.10% | **~28.00%** *(estimated)* |
| **Max Drawdown** | -23.03% | **~ -15.50%** *(estimated)* |
| **Win Rate** | 34.04% | **~39.50%** *(estimated)* |
| **10-Yr Median Portfolio (₹2k SIP)** | ₹16.39 Lakhs *(simulation)* | **₹20.66 Lakhs (+₹4.26L Boost, simulation)** |

### 🧠 FinBERT Sentiment Gate — Validation (model test, not trading results)

The governance veto layer uses **ProsusAI/FinBERT** (400MB BERT model fine-tuned on financial data) to classify news headlines with a **0.85 confidence threshold**:

<div align="center">

![FinBERT Test Results](docs/images/finbert_test_results.png)

</div>

| Headline | Verdict | Confidence | Red Flag? |
|----------|---------|------------|-----------|
| Record high quarterly profits | POSITIVE | 94.97% | ✗ |
| CEO resigns, SEBI probe | **NEGATIVE** | **88.62%** | **✓ VETOED** |
| New product lineup announced | NEUTRAL | 73.26% | ✗ |
| Factory fire destroys 30% inventory | **NEGATIVE** | **96.03%** | **✓ VETOED** |
| Auditor resigns, no audit evidence | **NEGATIVE** | **94.95%** | **✓ VETOED** |
| Promoter pledges 15% stake | POSITIVE | 69.15% | ✗ |

## 🤖 Automated Forward Test (GitHub Actions)

Two workflows ship in `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `forward_test.yml` | cron `0 11 * * 1-5` + Sundays, `workflow_dispatch` | Runs the swing pipeline in paper mode, refreshes the README, commits `vyuha.db` |
| `tests.yml` | every PR and push to `main` | `pytest`, with no LLM keys wired — the suite must pass with providers unreachable |

```mermaid
flowchart TD
    A["⏰ Cron 16:30 IST<br/>(11:00 UTC)"] --> B["Setup Python 3.12<br/>+ cached deps / FinBERT"]
    B --> C["Verify secrets"]
    C --> D["./scripts/run_pipeline.sh swing"]
    D --> E{"Every stage passed?"}
    E -- No --> F["Job fails at that stage<br/>(nothing committed)"]
    E -- Yes --> G["Order-Block scan<br/>→ README candidates"]
    G --> H["update_readme_stats.py<br/>→ README metrics"]
    H --> I["Commit vyuha.db + README.md"]
    I --> J["Upload logs artifact"]

    style A fill:#1a1a2e,stroke:#00ffcc,color:#fff
    style D fill:#0d4b2e,stroke:#00ffcc,color:#fff
    style I fill:#4b3d0d,stroke:#ffcc00,color:#fff
```

### What the daily job runs

The workflow drives the same step-by-step runner you use locally, one process per stage:

```
preflight → ohlc → watchlist → sentiment → technical → risk → alloc → valuation → digest
```

```yaml
      - name: Run Swing Pipeline (all stages)
        run: |
          python -c "from db.models import Base; from db.session import sync_engine; Base.metadata.create_all(sync_engine)"
          ./scripts/run_pipeline.sh swing --send-telegram
          ./scripts/run_pipeline.sh swing crosscheck || true
          python scripts/update_readme_stats.py
```

Three details worth keeping:

- **It stops at the first failing stage.** `run_pipeline.sh` exits non-zero, so the job fails and nothing is committed — a half-written book never becomes the day's state.
- **Phase 7 is non-fatal.** The LLM cross-check sits outside the default stage list because it is optional, but it feeds `vyuha resolve`, so it runs separately behind `|| true`.
- **`--send-telegram`** overrides the script's local default of printing the digest instead of sending it.

### What lands back in the README

Two blocks carry live data. Edit around the markers, never inside them:

| Block | Written by | Contents |
|---|---|---|
| `<!-- LIVE_STATS_START --> … <!-- LIVE_STATS_END -->` | `scripts/update_readme_stats.py` — automatic, every run | Net PnL, win rate, max drawdown, portfolio heat, open positions |
| `<!-- ORDER_BLOCK_START --> … <!-- ORDER_BLOCK_END -->` | `scripts/scan_orderblock.py` output, pasted by hand | Today's first-touch Order-Block candidates |

Only the live-stats block is rewritten automatically. The daily workflow runs the Order-Block scan and uploads its output to the logs artifact, but it does not touch the block — run `python scripts/scan_orderblock.py` and update the table manually.

The run also commits `vyuha.db`, which is what carries positions and the ledger from one day to the next.

### Weekly job

`weekly-refresh` runs after the daily job on Sundays, or on manual dispatch. It ingests fresh statements and re-runs the chain so the fundamental filter actually sees them:

```yaml
          python scripts/fetch_screener_snapshots.py \
            --symbols-file config/universe_nifty500.csv \
            --refresh --allow-partial
          ./scripts/run_pipeline.sh swing fundamentals-fetch
          ./scripts/run_pipeline.sh swing --send-telegram
          python scripts/update_readme_stats.py
```

`--allow-partial` matters: Screener.in serves a bot challenge to GitHub runner IPs, so most symbols come back as "missing or mismatched canonical URL". Without it the step would fail every Sunday and the refresh would never run.

> [!IMPORTANT]
> A symbol only gets its `last_updated` renewed when it **passes** the hard fundamental filters. Symbols that fail keep their old timestamp while staying `ACTIVE`, so the technical gate (stale after 7 days) skips them until a later weekly run revives them.

### Required secrets

| Secret | Used by | Required |
|---|---|---|
| `OPENROUTER_API_KEY` | Primary LLM route (preflight reports whether it is usable) | Yes |
| `GROQ_API_KEY` | Fallback LLM route | Optional |
| `MARKETAUX_API_KEY` | News feed for the sentiment veto | Optional — without it most symbols are recorded `SCREENING_FAILED`, not clean |
| `DRISHTI_API_KEY` | Alternate news feed | Optional |
| `HF_API_TOKEN` | FinBERT weights download | Optional (public model, rate-limited) |
| `INDIAN_API_KEY` | Indian market data | Optional |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Daily digest | Optional — send errors are logged, never fatal |

### Reproducing CI locally

```bash
uv sync --frozen
./scripts/run_pipeline.sh swing --list           # stages, nothing runs
./scripts/run_pipeline.sh swing --dry-telegram   # full run, prints the digest, no push
./scripts/run_pipeline.sh swing technical        # a single stage
```

### Why GitHub Actions Works Well

| Feature | Benefit |
|---------|---------|
| **Free 2,000 min/month** | More than enough for 1 daily run (~5-10 min each) |
| **Cron scheduling** | Native `schedule` trigger maps perfectly to post-market runs |
| **Secrets management** | Secure storage for API keys and Telegram |
| **Model caching** | `actions/cache` keeps FinBERT weights warm (~400MB) |
| **Artifact persistence** | Commit `vyuha.db` back to repo for state continuity |
| **Manual dispatch** | `workflow_dispatch` for ad-hoc runs during testing |

> [!IMPORTANT]
> The **FinBERT model cache** step is critical — without it, the 400MB model downloads fresh every run, eating into your GitHub Actions minutes. With caching, subsequent runs load instantly.

---

## 📈 Strategy Summary

### Swing Engine (default profile)

| Component | Implementation |
|-----------|---------------|
| **Universe** | Nifty MidCap 150 (survivorship-bias-free, point-in-time) |
| **Fundamental Filter** | ROE > 15%, D/E < 1.0, EPS CAGR 3Y > 10% |
| **Sentiment Gate** | FinBERT NLP (Tier 1) + Grok xAI (Tier 2) governance veto |
| **Entry Signals** | Bullish Order Block first-touch (nse-orderblock, Mode A: displacement body ≥ 1.0×ATR, limit at zone top) |
| **Position Sizing** | Risk-based: 1% equity risk per trade, max 25% concentration |
| **Stop Loss** | 2.0× lagged ATR(14) below entry (Experiment E winner); 20-bar time exit |
| **Time Stop** | 12-day stagnation exit if PnL between -0.5R and +0.5R |
| **Profit Taking** | Multi-tier: 33% at 3R, 50% at 5R, 100% at 10R |
| **Portfolio Heat** | Max 6% aggregate open risk across all positions |
| **Market Regime** | Cash regime when VIX > 80th %ile AND Nifty < 200 DMA |
| **Friction Model** | STT 0.1%, Exchange 0.00345%, SEBI 0.0001%, DP ₹15/sell |

---

## ⚠️ Disclaimer

This software is for **educational and research purposes only**. It is not financial advice. Past backtest performance does not guarantee future results. Always consult a registered financial advisor before making investment decisions. The authors are not responsible for any financial losses incurred from using this system.

---

<div align="center">

**Built with 🔱 by the Vyuha Team**

*"In the formation lies the strategy. In the strategy lies the victory."*

</div>
