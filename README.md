# 🏙️ NYC Airbnb Market Analysis

## 📌 Project Overview
End-to-end data analysis project analyzing 48,645 NYC Airbnb listings to extract business insights for real estate investors using Python, SQL, and Power BI.

## 🛠️ Tech Stack
- **Python** — Data cleaning & EDA
- **Pandas & NumPy** — Data manipulation
- **Matplotlib & Seaborn** — Data visualization
- **SQLite & SQL** — Database querying
- **Power BI** — Interactive dashboard
- **Jupyter Notebook** — Development environment

## 📊 Dataset
- **Source:** [NYC Airbnb Open Data — Kaggle](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)
- **Size:** 48,645 listings | 16 columns
- **Year:** 2019

## 🔍 Key Findings
1. Manhattan is most expensive borough — avg $179/night
2. Entire home/apt dominates at 52% of all listings
3. Williamsburg is most listed neighbourhood (3,910 listings)
4. Semi-professional hosts get highest reviews (35.42 avg)
5. Brooklyn offers best ROI — high demand, moderate pricing

## 📁 Project Structure

Airbnb-NYC-Analysis/
├── airbnb_analysis.ipynb   ← Main analysis notebook
├── Airbnb_NYC_Dashboard.pbix ← Power BI dashboard
├── data/
│   └── airbnb_nyc.db       ← SQLite database
└── screenshots/            ← Dashboard screenshots

## 📈 Dashboard Preview
![Dashboard](screenshots/dashboard_overview.png)

## 🚀 How to Run
1. Clone the repository
2. Download dataset from Kaggle link above
3. Place `AB_NYC_2019.csv` in `data/` folder
4. Run `airbnb_analysis.ipynb` in Jupyter
5. Open `Airbnb_NYC_Dashboard.pbix` in Power BI Desktop