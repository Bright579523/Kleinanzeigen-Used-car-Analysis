# 🚗 eBay Kleinanzeigen Used car Analytics (End-to-End Pipeline)

## 📌 Project Overview
This project analyzes over **370,000 used car sales** from eBay Kleinanzeigen (Germany) to identify market trends, price depreciation, and brand popularity. 

The goal was to simulate a real-world **Data Engineering & Analytics Pipeline**, moving from local raw data to a cloud-based data warehouse for scalable analysis.

**Key Insights:**
- **Volkswagen** dominates the market in volume, but **Audi & BMW** command the highest average prices.
- Cars lose ~50% of their value after hitting **100,000 km** mileage (Depreciation "Cliff").
- **Youngtimer/Classic cars** (older than 1995) show an inverted price trend, appreciating in value.

---

## 🛠️ Tech Stack & Architecture
This project demonstrates a modern data workflow using **Google Cloud Platform (GCP)** and **Python**.

| Component | Technology | Description |
| :--- | :--- | :--- |
| **ETL Pipeline** | Python (Pandas) | Data extraction, cleaning, and transformation. |
| **Data Warehouse** | **Google BigQuery** | Storing structured data with schema enforcement. |
| **Automation** | Python Scripts | Automated timestamping & "Append-Only" loading strategy. |
| **Data Quality** | Custom Logic | Automated filtering of invalid data (e.g., negative prices, future years). |
| **Visualization** | Matplotlib / Seaborn | Generating business insights from SQL query results. |

---

## ⚙️ Key Technical Features
### 1. Robust Data Pipeline 
Unlike a simple CSV analysis, this pipeline is designed for **Production Realism**:
- **Data Quality Gatekeeper:** Automatically detects and drops invalid rows (e.g., `price <= 0` or `year > 2026`) before uploading.
- **Timestamping:** Every uploaded batch is tagged with a `upload_timestamp` for version control.
- **Append Strategy:** Uses `WRITE_APPEND` mode to maintain historical data, simulating a real-world data lake scenario.

### 2. Advanced SQL Analysis
Utilization of **Google BigQuery** to perform heavy lifting:
- **Snapshot Logic:** Uses `CTE` (Common Table Expressions) and `Window Functions` to analyze only the *latest* data snapshot.
- **Aggregation:** Complex `GROUP BY` and aggregations to calculate market share and depreciation curves.

---

## 📊 Sample Insights (Visualization)


**1. Market Share vs. Average Price**
Volkswagen leads in volume, but premium brands (Audi, BMW, Mercedes) maintain higher resale value.

<img width="1583" height="581" alt="image" src="https://github.com/user-attachments/assets/5d18f86c-1d5e-48cd-84f2-57814e2add23" />


**2. Depreciation Curve**
A clear negative correlation between mileage and price, with a significant price drop observed between 50k-100k km.

<img width="1019" height="545" alt="image" src="https://github.com/user-attachments/assets/0384e00f-ea26-4d70-b0d7-49a663dada8b" />


---

## 🚀 How to Run
1. Clone this repository.
2. Install dependencies: `pip install pandas google-cloud-bigquery matplotlib seaborn`.
3. Place your GCP Service Key in the root folder (Note: Key is not included for security).
4. Run `eBay_Car_Analysis_Project.ipynb`.

---
*Created by Watcharapon Anaketanaset* *Aspiring Data Analyst / Data Engineer*
