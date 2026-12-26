# 🚆 UK Railway Data Analysis & Revenue Leakage Dashboard

**👤 Prepared by:** Rana Yasser Younis
Data Analyst | Ain Shams University Graduate

> 🎓 **Graduation project** of the **Digital Egypt Pioneers Initiative (DEPI)** Data Analysis track, completed as a team. This repository contains my part of the project.

## 🚀 Project Overview
This project analyzes 31,653 UK train journeys to understand ticket pricing, delays, and refund behavior, and to measure the revenue lost through refunds. The results are presented in an interactive Power BI dashboard.

## 🛠️ Tech Stack
- **Language:** Python, SQL
- **Data Manipulation:** Pandas, NumPy, SciPy
- **Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** Scikit-learn (Random Forest), CatBoost
- **Dashboard:** Power BI

## 📊 Key Features

### 1. Data Cleaning & Feature Engineering
- Handled missing values, duplicates, and outliers (IQR method).
- Converted date and time columns to proper data types.
- Created features such as days in advance, delay minutes, and booking style.

### 2. Exploratory Data Analysis
- **Pricing:** Compared prices by ticket type and booking time, including last-minute bookings.
- **Delays:** Analyzed delay reasons, routes, and time of day.
- **Refunds & Revenue Leakage:** Analyzed refund requests, payment channels, and monthly trends.

### 3. SQL Analysis
- Queries for route performance, delays, pricing, refunds, and revenue.

### 4. Machine Learning Models
- Fare prediction, delay prediction, and refund behavior prediction.

### 5. Power BI Dashboard
- Three pages: Pricing Optimization, Operational Network Pulse, and Revenue Leakage.

## 📈 Key Insights
- Last-minute tickets cost more than tickets booked in advance.
- Weather and signal failures are the leading causes of delays.
- Most refund cash outflow goes through debit cards.

## 👥 Team
- Khaled Eissa
- Rana Yasser Younis
- Elsayed Elgohary
- Rahma Nasser
- Ahmed Shaban

**Supervised by:** ENG.Dina Ezzat

## ▶️ How to Run
1. Make sure `railway.csv` is inside the `Data` folder next to the notebook.
2. Install the libraries: `pip install pandas numpy scipy matplotlib seaborn plotly scikit-learn catboost`
3. Open `Cleaning_and_Analysis.ipynb` and run all cells.
