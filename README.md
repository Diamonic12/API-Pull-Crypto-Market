# 🚀 Crypto Market Intelligence — CoinMarketCap API

A Python data pipeline that pulls **live cryptocurrency market data** from the CoinMarketCap API, polls it over time to build a price/performance history, analyzes percent-change trends across six timeframes, and ends with a self-contained **interactive HTML/JS dashboard** rendered inline in Google Colab.

---

## 📌 Project Overview

This project demonstrates an end-to-end workflow for working with a live REST API as a data source:

1. **Secure API authentication** using Colab secrets / environment variables (no hardcoded keys)
2. **Live data extraction** via raw `urllib` requests to the CoinMarketCap `listings/latest` endpoint
3. **Time-series collection** — a polling loop that snapshots the market once a minute, building a price-history dataset from scratch
4. **Data wrangling** — reshaping a wide snapshot table into tidy long-format data (`groupby` → `stack` → `reset_index`) for analysis
5. **Exploratory analysis** of percent-change performance (1h / 24h / 7d / 30d / 60d / 90d) across assets using Seaborn
6. **Trend visualization** of Bitcoin's price across all collected snapshots
7. **An interactive dashboard** (KPI cards, sortable asset table, timeline chart, asset filter) built with HTML/CSS/JS + Chart.js and rendered directly in the notebook

---

## 🧰 Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data handling | pandas |
| Visualization | seaborn, matplotlib, Chart.js (dashboard) |
| API access | urllib, certifi |
| Environment | Google Colab |
| Frontend (dashboard) | HTML / CSS / vanilla JS |

---

## 📂 Project Structure

```
crypto-market-intelligence/
├── crypto_market_intelligence.ipynb   # Main notebook (all 10 sections)
├── requirements.txt                   # Python dependencies
├── README.md
└── LICENSE
```

---

## 🗂️ Notebook Sections

1. Setup & configuration
2. API request function
3. Test the API connection
4. Build the initial dataset
5. Continuous data collection (time-series polling)
6. Inspect the collected data
7. Percent-change analysis pipeline
8. Visualize performance comparison
9. Bitcoin price trend over time
10. Interactive dashboard

---

## ⚙️ Setup & Usage

### 1. Get a CoinMarketCap API key
Sign up for a free key at [coinmarketcap.com/api](https://coinmarketcap.com/api/). The free tier allows roughly **333 calls/day**.

### 2. Provide the key (never hardcode it)

**In Google Colab (recommended):**
Click the 🔑 *Secrets* icon in the left sidebar → add a new secret named `CMC_API_KEY` → paste your key → enable notebook access.

**Locally / outside Colab:**
```bash
export CMC_API_KEY="your-key-here"
```

### 3. Run the notebook
Open `crypto_market_intelligence.ipynb` in Google Colab or Jupyter and run the cells top to bottom.

> ⚠️ **Note:** The data-collection cell (Section 5) polls the API once a minute for up to 333 iterations (~5.5 hours) to respect the free-tier daily quota. Reduce `NUM_ITERATIONS` for a quicker test run.

> ⚠️ **Note:** The final dashboard (Section 10) uses `google.colab.output` and **only renders in Google Colab** — it will not display in plain Jupyter or VS Code.

---

## 📊 Sample Insight

One finding surfaced by the percent-change analysis:

> **Hyperliquid** dipped slightly in the short term (1h: −0.21%) but showed strong sustained growth over longer horizons — +26.49% (7d), +48.37% (30d), +65.77% (60d), and +80.38% (90d) — indicating a clear upward trend despite minor short-term volatility.

*(Exact figures depend on market conditions at the time the notebook is run.)*

---

## 🔮 Possible Extensions

- Persist collected snapshots to SQLite/CSV so analysis can resume across sessions
- Add volatility ranking and risk-adjusted performance metrics
- Support multiple fiat conversion currencies
- Add unit tests around the data reshaping pipeline

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Sujan** — IBM Certified Professional Data Analyst
[GitHub](https://github.com/) · [Tableau Public](https://public.tableau.com/)
