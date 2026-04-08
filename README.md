# Deevi Investments — Stock Analysis Platform

> Analyse any Indian (NSE/BSE) or US (NYSE/NASDAQ) stock using the Minervini SEPA × Qullamaggie × 30-Parameter framework.

🌐 **Live at:** [deevi.online](https://deevi.online)

---

## Features

- **Dual market support** — Indian stocks (NSE/BSE) and US stocks (NYSE/NASDAQ)
- **3 trade horizons** — Swing Trade · Short Term · Long Term
- **30-parameter scoring** for Indian stocks (100-point system)
  - Group 1: Fundamentals (50 pts) — P/E, P/B, ROE, ROCE, EPS growth, Rev growth, Graham IV, PEG, CMP/FCF, Dividend yield
  - Group 2: Technical (30 pts) — RSI, MACD, Stoch RSI, OBV, MA position, 52W High, Sharpe, Volume
  - Group 3: Governance (20 pts) — Promoter%, FII%, DII%, Pledged%, D/E, Float
- **Minervini SEPA × Qullamaggie scoring** for US stocks (17-point system)
  - Trend /8: All 8 Minervini trend template filters (T1–T8)
  - Earn /5: EPS ≥25%, Revenue ≥25%, ROE ≥15%, Profit margin ≥10%, Inst owned ≥30%
  - Q /4: Prior move ≥50%, Volume dry-up, Tight consolidation, Near pivot
- **8 analysis tabs** — Overview · Valuation · Technical · Fundamentals · Governance · Trade Plan · How We Scored
- **Live autocomplete** — search by ticker or company name
- **Entry / Stop / Target** levels with position sizing
- **Top 100 ranked stocks** — India + US, filterable and downloadable as CSV
- **Transparent scoring** — "How We Scored" tab shows every parameter and point awarded

---

## Tech Stack

- Pure HTML + CSS + JavaScript (no frameworks, no dependencies)
- Single file deployment (`index.html`)
- Hosted on Vercel, served via `deevi.online`

---

## Deployment

This project is deployed automatically via **Vercel** on every push to `main`.

### Manual deployment steps

```bash
# 1. Clone the repository
git clone https://github.com/deevisrk/StockAnalysis.git
cd StockAnalysis

# 2. Install Vercel CLI (if not already installed)
npm install -g vercel

# 3. Deploy to Vercel
vercel --prod
```

---

## Custom Domain Setup

Domain `deevi.online` is configured in Vercel dashboard:
- Add domain in **Vercel Project → Settings → Domains**
- Point DNS at domain registrar:
  - `A` record → `76.76.21.21` (Vercel IP)
  - `CNAME www` → `cname.vercel-dns.com`

---

## Framework Reference

Scoring methodology based on:
- **Mark Minervini** — SEPA (Specific Entry Point Analysis) trend template
- **Kristjan Kullamägi (Qullamaggie)** — Pattern quality and base analysis
- **Benjamin Graham** — Intrinsic value formula: √(22.5 × EPS × Book Value)
- **Peter Lynch** — PEG ratio (P/E ÷ EPS growth rate)

---

## Disclaimer

> This platform is for **educational and research purposes only**. Not SEBI-registered investment advice. Not a licensed financial advisor. All data is sourced from public sources and may be delayed. Always verify independently before making any investment decision. Past performance does not guarantee future results. Investing involves risk of loss.

---

*Built for Deevi Investments — Surendra Anne*
