# SEC 8-K Research: from an alert bot to a validated (but untradeable) edge

🛠️ **Personal project** · 2026 · Python, n8n, SQL

Companies publish **8-K filings** to announce material news: contracts, earnings, financing, leadership changes and more. I wanted to know whether these filings can be traded systematically, so I tested it properly.

The project had two stages:
1. **An alert bot** (n8n + an LLM) that read new 8-Ks in real time and sent "bullish" filings to Telegram.
2. **A research pipeline** that tested whether there is a real, tradeable edge: about **73,000 filings** with minute-level prices, walk-forward validation, and a full **out-of-sample year**.

**The honest result:** I found a small edge that was statistically real and survived a year the model never saw. It was too thin, fragile and declining to trade, and the filing text (the core idea of the bot) turned out to add almost nothing. Details below.

---

## Stage 1: the alert bot (May–June 2026)

```mermaid
flowchart LR
    A[SEC EDGAR feed<br/>checked every minute] --> B[Parse + deduplicate<br/>new 8-Ks]
    B --> C[Fetch filing text<br/>+ fallback URL]
    C --> D[Clean text]
    D --> E[LLM: keep only new<br/>material facts + stance]
    E --> F{Bullish?}
    F -- yes --> G[Telegram alert]
    F -- no --> H[ignore]
```

- Built in **n8n** with JavaScript code nodes. `n8n/sec_8k_alert_workflow_v1.json` is the first version (11 nodes) and `n8n/sec_8k_alert_workflow.json` is the improved one (19 nodes: metadata tracking, batching, rate limiting).
- The LLM step extracts only **new, material facts** (amounts, counterparties, guidance changes, approvals), ignores boilerplate, and labels the filing as bullish, extremely bullish, neutral, mixed or bearish. It also flags dilution risks such as ATMs, PIPEs and toxic converts, and returns strict JSON.
- I designed a **Supabase (Postgres)** schema (alerts + outcomes) to track what actually happened to each stock after an alert.

The bot worked, but it raised the real question: **do these alerts make money?** Answering that became Stage 2.

## Stage 2: the research (August–September 2026)

Everything is in `notebooks/SEC_8K_research.ipynb`, organized as a research log in 8 parts.

| Step | What I did |
|---|---|
| **Data** | Scraped **every 8-K** from SEC EDGAR, Aug 2024 – Aug 2026 (~73k filings). Mapped them to tickers, screened for liquidity, and pulled **minute-level prices** from Polygon. |
| **Features** | Leak-free reaction features (gap, relative volume, pre-filing moves, market context) plus text features: Loughran–McDonald and **FinBERT** sentiment, keyword flags, **MiniLM embeddings** and a "similar past filings" engine. |
| **Models** | Gradient boosting (scikit-learn, LightGBM, XGBoost) predicting the open-to-close return, with **walk-forward validation** (4 time-ordered folds) and 0.6% round-trip costs. |
| **Stress tests** | Leak audit, seed stability, outlier dependence, threshold sweeps, liquidity-scaled costs, stops, capacity, delayed data and broker data quality. |
| **Out-of-sample** | Rebuilt the whole pipeline for **2023** (~34k usable filings), trained on 2024–26 only, and **froze the threshold before looking**. |

### Key results

| Test | Trades | Avg per trade (net) | Median | Win rate | t-stat |
|---|---:|---:|---:|---:|---:|
| 2024–26 walk-forward, top ~1% of filings, open → close | 588 | **+1.3% to +1.7%** | +0.5% to +0.8% | 53–54% | 3.6 |
| **2023, never seen by the model** (frozen threshold) | 205 | **+1.45%** | +0.46% | 53% | 2.2 |
| Same 2023 picks, entering 15 min late (9:45) | 205 | +1.03% | **−0.48%** | 47% | 1.8 |

The up-mover classifier reached an out-of-sample **AUC of 0.86**. Its top 1% of picks actually jumped 53% of the time, against a base rate of 8%.

## Why it didn't work as a trading strategy

I'm including this on purpose. A backtest that looks good is easy to produce; knowing why not to trust it matters more.

1. **The text didn't add signal.** The whole premise of the bot was that reading the filing gives an edge. Adding FinBERT, embeddings and similar-case features barely changed anything (AUC 0.8585 → 0.8589), and the similar-case features even hurt the strategy. What predicted moves was price and volume behavior, not the words.
2. **The edge was decaying.** By month, the most recent period was close to zero after realistic costs, and the last months were negative.
3. **Much of the profit came from hard-to-trade stocks.** Roughly a third came from stocks under $7, where real spreads can be 1–2%, and liquidity-scaled costs shrank the results noticeably.
4. **It needed perfect execution.** Entering at 9:45 instead of the 9:30 open (as with delayed data) turned the median trade negative.
5. **Some results were mirages.** A premarket-entry version first showed about **+5% per trade**. Stress testing showed this came from **thin premarket prints**, prices that barely traded and that you couldn't really get. Restricted to fillable stocks, the edge mostly disappeared.
6. **The money was small:** about $1–2 per $100 traded, before all of the above.

I worked iteratively and some early cells in the notebook look much better than the final numbers, because they had optimistic costs or features that turned out to leak. I left them in with notes, because the path from those numbers to the honest ones is part of the work.

## What I learned
- Building a large, clean dataset from raw public sources (EDGAR + market data): rate limits, resumable jobs, timezones, ticker mapping.
- How easily backtests fool you: look-ahead leaks, thin prints, outliers and threshold tuning, and how walk-forward plus a true out-of-sample year catch them.
- An LLM can summarize and classify filings well, but that isn't the same as predicting prices.

## Repo contents

| Path | Contents |
|---|---|
| `n8n/sec_8k_alert_workflow.json` | Alert bot, final version (import into n8n) |
| `n8n/sec_8k_alert_workflow_v1.json` | Alert bot, first version |
| `notebooks/SEC_8K_research.ipynb` | Full research notebook (Parts 1–8 + conclusions) |
| `requirements.txt` | Python packages used in the notebook |

**Note:** the data (~1 GB of filings, prices and text) lived on my Google Drive and isn't included, so the notebook is a documented research log rather than a one-click pipeline. All API keys and IDs were removed. To run the workflow, add your own OpenAI and Telegram credentials and chat ID in n8n. The notebook needs Polygon and Supabase keys as Colab secrets and a contact email in the SEC `User-Agent`.

## Tech
Python (pandas, NumPy, scikit-learn, LightGBM, XGBoost, Transformers/FinBERT, sentence-transformers) · n8n · JavaScript · Supabase/Postgres · Polygon API · SEC EDGAR · Telegram Bot API · Google Colab
