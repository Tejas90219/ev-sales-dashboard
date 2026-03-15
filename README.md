# 🔋 BMW EV Product Intelligence Dashboard

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=flat&logo=python)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32%2B-FF4B4B?style=flat&logo=streamlit)](https://streamlit.io)
[![Markets](https://img.shields.io/badge/Markets-8%20European-00d4ff?style=flat)](https://github.com/Tejas90219/ev-sales-dashboard)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)

> **Product management focused** EV market analytics platform — competitive benchmarking, adoption funnel analysis, revenue intelligence and growth forecasting across 7 major EV brands in 8 European markets (2022–2024).

---

## 🎯 Built For

This dashboard is designed for **two audiences**:

| Role | What they get |
|------|--------------|
| **Product Manager** | Market share tracking, NPS benchmarking, feature gap analysis, PM insights on every tab |
| **Data Analyst / Scientist** | Time-series forecasting, retention curves, revenue/pricing analytics, competitive radar |

---

## 📊 Dashboard Tabs

| Tab | Focus | Key Metrics |
|-----|-------|-------------|
| **Market Share** | Brand share by region & time | Units, share %, heatmap by market |
| **Adoption Funnel** | Customer journey + NPS | Awareness→Purchase conv., retention curves |
| **Revenue & Pricing** | ASP, revenue trends | €B revenue, price vs volume positioning |
| **Competitive Radar** | Feature benchmarking | 8-axis radar, gap analysis vs Tesla |
| **Growth Trends** | YoY growth + 2025 forecast | Growth %, forward projection |

---

## 🏗 Architecture

Single-file app — zero external dependencies beyond standard Python data stack:

```
ev-sales-dashboard/
├── app.py            ← Complete standalone Streamlit app (768 lines)
├── requirements.txt  ← 4 packages only
└── README.md
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Tejas90219/ev-sales-dashboard.git
cd ev-sales-dashboard

# Install
pip install -r requirements.txt

# Run
streamlit run app.py
```

Open **http://localhost:8501** 🎉

---

## 🤖 Data & Methodology

**Data:** Synthetic model calibrated to real market proportions from:
- ACEA EV Registration Data 2022–2024
- EEA European EV Market Reports
- Bloomberg NEF EV Outlook
- Brand annual reports

**Brands covered:** BMW, Tesla, Mercedes-Benz, Volkswagen, Audi, Porsche, Hyundai

**Markets covered:** Germany, UK, France, Norway, Netherlands, Spain, Italy, Sweden

**Forecasting:** Exponential smoothing with trend component for 4-quarter forward projection

---

## 💡 Key PM Insights Generated

- BMW leads on Build Quality & Brand Prestige — clear moat vs Tesla
- NPS gap vs Tesla: 25 points — root cause mapped to post-sale software experience
- Hyundai growing fastest (~28% YoY) — risk to entry-level BMW consideration
- Q3/Q4 seasonality +18% consistent across all brands — launch calendar optimisation opportunity
- Test Drive → Purchase conversion strong — invest more in driving test drive volumes

---

## 👤 Author

**Tejas** — Data Scientist & Product Analyst | Automotive Focus
📍 Germany | 🎯 Targeting BMW Group, VW, Mercedes-Benz

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-1a6dff?logo=github)](https://Tejas90219.github.io/portfolio)
[![Supply Chain Project](https://img.shields.io/badge/Project-Supply%20Chain%20Predictor-00d4ff?logo=streamlit)](https://github.com/Tejas90219/supply-chain-predictor)

---

## 📄 License

MIT — free to use, fork, and build upon.
