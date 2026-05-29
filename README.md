# 📦 Vendor Performance Analysis

A complete end-to-end data analysis project to evaluate vendor performance using purchase, sales, freight, and pricing data — with a Python pipeline, SQL queries, and a Power BI dashboard.

---

## 📌 Problem Statement

Businesses working with multiple vendors need to track which vendors are most **profitable**, which products are **priced optimally**, and how efficiently inventory is being **sold vs. purchased**. This project builds a vendor performance analysis system to answer those questions using raw transactional data.

---

## 🎯 Objectives

- Identify top-performing vendors based on profitability and sales
- Optimize product pricing using purchase vs. actual price comparisons
- Analyze stock turnover and sales-to-purchase ratios
- Build an automated data pipeline from raw CSVs to a consolidated summary table

---

## 🗂️ Project Structure

```
Vendor-Performance-Analysis/
│
├── data/                          # Raw CSV files (purchases, sales, etc.)
├── logs/                          # Log files generated during pipeline runs
│
├── Set_up.ipynb                   # Database setup — load CSVs into SQLite
├── Exploratory Data Analysis.ipynb # EDA — understand tables and relationships
├── Vendor Performance Analysis.ipynb # Main analysis notebook
│
├── ingestion_db.py                # Helper: CSV → SQLite ingestion functions
├── get_vendor_summary.py          # Pipeline: creates vendor_sales_summary table
│
├── Vendor Performance Dashboard.pbix  # Power BI dashboard
└── Analysis Report.pdf            # Final analysis report
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Data processing & pipeline |
| Pandas | Data manipulation |
| SQLite | Lightweight database |
| SQLAlchemy | Database ORM for ingestion |
| SQL (CTEs) | Data aggregation & merging |
| Power BI | Interactive dashboard |
| Jupyter Notebook | EDA & Analysis |

---

## ⚙️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/DIVYANSUYYADAV7/Vendor-Performance-Analysis.git
cd Vendor-Performance-Analysis
```

### 2. Install Dependencies
```bash
pip install pandas sqlalchemy
```

### 3. Set Up the Database
Run `Set_up.ipynb` or execute `ingestion_db.py` to load raw CSV files into SQLite:
```bash
python ingestion_db.py
```
This will create `inventory.db` from all CSVs in the `data/` folder.

### 4. Run the Vendor Summary Pipeline
```bash
python get_vendor_summary.py
```
This script:
- Merges purchases, sales, freight, and pricing tables using SQL CTEs
- Cleans the data (fills nulls, fixes dtypes, strips whitespace)
- Creates new KPI columns
- Ingests the final summary into `vendor_sales_summary` table in SQLite

### 5. Explore the Analysis
Open the Jupyter notebooks in order:
1. `Exploratory Data Analysis.ipynb`
2. `Vendor Performance Analysis.ipynb`

---

## 📊 Key Metrics Created

| Metric | Formula |
|--------|---------|
| **Gross Profit** | Total Sales Dollars − Total Purchase Dollars |
| **Profit Margin** | (Gross Profit / Total Sales Dollars) × 100 |
| **Stock Turnover** | Total Sales Quantity / Total Purchase Quantity |
| **Sales to Purchase Ratio** | Total Sales Dollars / Total Purchase Dollars |

---

## 🗃️ Database Tables

| Table | Description |
|-------|-------------|
| `purchases` | Actual purchase transactions per vendor/brand |
| `purchase_prices` | Actual vs. purchase price per product |
| `vendor_invoice` | Aggregated invoice data including freight costs |
| `sales` | Sales transactions with revenue and excise tax |
| `vendor_sales_summary` | Final consolidated summary table (pipeline output) |

---

## 📈 Dashboard

The `Vendor Performance Dashboard.pbix` (Power BI) provides interactive visualizations for:
- Vendor-wise profitability comparison
- Top brands by sales and purchase volume
- Freight cost impact on margins
- Stock turnover across vendors

---

## 📝 Analysis Report

A detailed PDF report (`Analysis Report.pdf`) summarizing findings, insights, and recommendations is included in the repository.

---

## 🚀 Future Improvements

- Schedule the pipeline using Apache Airflow or cron jobs
- Add anomaly detection for pricing outliers
- Connect Power BI directly to a cloud database instead of SQLite
- Add unit tests for pipeline functions



