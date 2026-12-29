# SEC 8-K Alert Bot & Research Dataset

🛠️ **Personal project** (2026)

An automated pipeline that watched new SEC 8-K filings in near real time, used an LLM to flag potentially bullish news, and sent alerts to Telegram. Alongside the bot, I built a dataset joining the filings with intraday stock prices, to study how the market reacts to 8-K news.

## What's here

| Folder | Contents |
|---|---|
| `n8n/sec_8k_alert_workflow.json` | Main n8n workflow (importable into n8n) |
| `n8n/sec_8k_alert_workflow_v1.json` | Earlier, simpler version of the workflow |
| `notebooks/SEC_8K_research.ipynb` | Research notebook: dataset build, reaction features, text pipeline, backtesting |

## How the alert bot worked

1. **Schedule trigger** checked the SEC EDGAR "latest filings" feed every minute.
2. **Parse and deduplicate:** parsed the XML feed and kept only new 8-K filings.
3. **Fetch the filing:** downloaded the filing text, with a fallback URL format, and cleaned it.
4. **LLM classification:** kept only new, material facts and classified the filing (e.g. bullish / extremely bullish / not relevant).
5. **Gate:** only bullish verdicts went through.
6. **Telegram alert:** sent a short message with the company, the verdict and the key items.

The workflow logic is in n8n with JavaScript code nodes.

## Research dataset & notebook

- Stored filings and alerts in **Supabase (Postgres)**, then enriched each filing with **Polygon** intraday and daily prices across several time windows.
- Built reaction features (price gaps, relative volume, market cap, trading session) and text features from the filing exhibits (Loughran–McDonald and FinBERT sentiment, text embeddings).
- Explored predicting same-day up-moves, with walk-forward validation and a 2023 backtest.

## Running it yourself

Keys and IDs were removed from this repo. To run it, add your own:
- n8n: OpenAI and Telegram credentials, plus your Telegram chat ID (`YOUR_TELEGRAM_CHAT_ID`)
- Notebook: Polygon API key and Supabase URL/key (as Colab secrets)
- SEC requests need a real contact email in the `User-Agent` header (`your-email@example.com`)

## Tech

n8n · JavaScript · Python (pandas) · Supabase/Postgres · Polygon API · SEC EDGAR · Telegram Bot API · LLM classification
