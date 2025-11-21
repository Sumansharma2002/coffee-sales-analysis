# Coffee Sales Analysis (Portfolio Project)

## Overview
This project analyzes coffee vending machine transaction data (Mar 2024 - Jul 2024). It focuses on cleaning, time-based EDA, and business insights (no ML).

## Files
- `data/index.csv` - raw dataset (uploaded)
- `notebooks/01_data_prep.ipynb` - cleaning & feature engineering
- `notebooks/02_EDA_visuals.ipynb` - plots, KPI calculations, and insights
- `outputs/figures` - saved plots (png)
- `outputs/tables` - intermediate aggregated CSVs
- `src/utils.py` - helper functions

## How to run (Colab)
1. Open Colab and mount/upload `data/index.csv` to `/mnt/data/index.csv`.
2. Run `01_data_prep.ipynb` start-to-finish.
3. Run `02_EDA_visuals.ipynb` to produce figures and tables.
4. Copy interesting `outputs/figures/*.png` into your repo root for the portfolio.

## Key insights (example)
- Top products by revenue: Latte, Americano with Milk, Cappuccino.
- Peak hours: ~10:00 AM and ~7:00 PM (suggest restock times accordingly).
- Weekday with highest transactions: Tuesday.

(See `outputs/insights.txt` for numbers.)

## Notes & Next steps
- Add interactive dashboard (Streamlit or Tableau) if you want to demo live filters.
- If you later want forecasting, we can add time-series basics — but not necessary for a BA role.
