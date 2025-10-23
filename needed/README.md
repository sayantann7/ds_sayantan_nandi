
# Data Science Assignment — Primetrade.ai Web3 Trading Team

## 📘 Overview
This project analyzes **trader behavior** in relation to the **Bitcoin Fear & Greed Index** to understand how trading decisions (volume, profitability, leverage, and risk) correlate with market sentiment.

All analysis, data preprocessing, and modeling are performed in **Google Colab** using Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy).

---

## 📂 Folder Structure
```
ds_sayantan_nandi/
├── notebook_1.ipynb            # Main Google Colab notebook (this code)
├── csv_files/                  # Contains input and processed CSV files
│   ├── historical_trader_data.csv
│   ├── fear_greed_index.csv
│   ├── trades_cleaned.csv
│   ├── sentiment_cleaned.csv
│   └── merged_daily_with_sentiment.csv
├── outputs/                    # Visualization outputs and reports
│   ├── volume_vs_sentiment.png
│   ├── pnl_box_by_sentiment.png
│   ├── buy_sell_ratio_by_sentiment.png
│   ├── scatter_sentiment_vs_pnl.png
│   └── ds_report.pdf
├── ds_report.pdf               # Final PDF report summarizing findings
└── README.md                   # This file
```

---

## ⚙️ Setup Instructions
1. Clone or download the repository.
2. Open `notebook_1.ipynb` in **Google Colab**.
3. Upload the raw datasets inside the `csv_files/` folder:
   - `historical_trader_data.csv`
   - `fear_greed_index.csv`
4. Run all cells sequentially to reproduce the results.

---

## 🧠 Key Insights
- Trading **volume** and **risk appetite** tend to increase during **Greed** phases.
- **Fear** phases see lower trade activity but more consistent profits.
- The **correlation** between sentiment value and average daily PnL provides insight into crowd psychology in crypto markets.
- Simple regression models show moderate predictive power, while behavioral clustering identifies high-risk trading groups.

---

## 🧰 Tools Used
- **Python 3.11**
- **Google Colab**
- **Pandas, NumPy, Matplotlib, Seaborn**
- **SciPy** for statistical testing
- **Scikit-learn** for regression and classification
- **KMeans clustering** for trader segmentation

---

## 🧾 Report
The `ds_report.pdf` summarizes key visuals and findings, including:
- Daily trading volume vs. Fear-Greed Index
- PnL distribution across market sentiments
- Behavioral differences in Buy/Sell ratios
- Statistical significance testing and model outcomes

---

## 👤 Author
**Sayantan Nandi**  
Data Science Intern Applicant  
Web3 Trading Team — 2025

---
