# HotelMetrics — Data Warehousing & Business Intelligence for Hotel Booking Systems

![Python](https://img.shields.io/badge/Python-3.11-2563EB?style=flat-square&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/Data_Warehouse-MySQL_%7C_SQLite-172033?style=flat-square&logo=mysql&logoColor=white)
![XGBoost](https://img.shields.io/badge/Best_ML_Model-XGBoost_(R²_0.7725)-16A34A?style=flat-square)
![Streamlit](https://img.shields.io/badge/BI_Dashboard-Streamlit_%7C_Power_BI-2563EB?style=flat-square&logo=streamlit&logoColor=white)
![Validation](https://img.shields.io/badge/DW_Validations-8%2F8_Passed-16A34A?style=flat-square)
![Tests](https://img.shields.io/badge/Pytest-9%2F9_Passed-16A34A?style=flat-square)

A production-style, end-to-end **Data Warehousing and Business Intelligence (DWBI)** platform that transforms raw multi-source hotel booking datasets into a validated **Star Schema Data Warehouse**, enriches guest origin locations via the **OpenCage Geocoding API**, trains and benchmarks **Machine Learning models** to forecast **Average Daily Rate (ADR)**, and delivers an **8-page Premium Light Mode Enterprise Analytics Dashboard** (Streamlit + standalone HTML + Power BI toolkit) alongside an executive **PDF presentation**.

---

## Project Overview

Modern hospitality organizations operate across fragmented reservation, CRM, and property management systems. **HotelMetrics** unifies these operational feeds into a centralized analytical warehouse enabling management to:

- **Analyze booking trends**, seasonality, and reservation lead times
- **Monitor customer behavior**, repeat guest cohorts, loyalty tiers, and cancellation risk
- **Map geographical demand patterns** using OpenCage-enriched coordinates
- **Forecast Average Daily Rate (ADR)** with tuned regression models
- **Optimize revenue** by quantifying cancellation leakage and property-level pricing performance

---

## Objectives

- Build a centralized **Star Schema Hotel Booking Data Warehouse** (`MySQL 8.0+` DDL with zero-config `SQLite` local mirror)
- Implement a modular **ETL (Extract, Transform, Load)** pipeline with environment configuration, rotating logging, and error handling
- Integrate the **OpenCage Geocoding API** with environment-based credentials, persistent JSON caching, rate-limit backoff, and automatic offline fallback
- Enforce data quality with **8 automated SQL validation checks**
- Train and evaluate **Linear Regression**, **Random Forest (Tuned)**, and **XGBoost (Tuned)** on reproducible train/test splits with genuine computed metrics
- Deliver a commercial-grade **Enterprise BI Dashboard**, **Power BI Star Schema toolkit**, executed **Jupyter Notebook**, and **PDF presentation**

---

## System Architecture

```mermaid
flowchart TD
    A["Raw Multi-Source CSVs<br/>(Bookings, Customers, Hotels)"] --> B["Extract & Geo-Enrichment<br/>(Python + OpenCage API w/ Cache & Offline Fallback)"]
    B --> C["Transform & Cleanse<br/>(Dedupe, Impute, Quarantine, Derived KPIs, Surrogate Keys)"]
    C --> D["Star Schema Data Warehouse<br/>(MySQL LOAD DATA LOCAL INFILE / SQLite Mirror)"]
    D --> E["8 Automated SQL Data Quality Validations"]
    E --> F["Machine Learning Pipeline<br/>(Linear Regression, Random Forest, XGBoost)"]
    E --> G["Enterprise BI Layer<br/>(8-Page Streamlit App, HTML Dashboard, Power BI, PDF Deck)"]
```

---

## Data Sources

1. **Booking Data** (`Data/Raw Data/raw_bookings.csv`) — `18,216` raw multi-year booking records (2023–2025) containing realistic duplicates, missing values, and pricing anomalies for ETL remediation.
2. **Customer Data** (`Data/Raw Data/raw_customers.csv`) — `6,060` raw guest profiles covering customer types, loyalty tiers, repeat-guest indicators, and age demographics.
3. **Hotel Information** (`Data/Raw Data/raw_hotels.csv`) — `12` global properties across City, Resort, and Boutique segments with star ratings, room capacities, and amenities.
4. **OpenCage Geocoding API** (`ETL/geocoder.py`) — Enriches `18` origin markets with standardized country names, ISO-2 codes, regions, latitude/longitude, and formatted addresses, backed by persistent disk caching (`Data/Cleaned Data/geocoding_cache.json`), HTTP 429/5xx exponential backoff, and automatic offline fallback when `OPENCAGE_API_KEY` is unset.

---

## ETL Pipeline

### 1. Extract (`ETL/extract.py`)
- Ingests raw booking, customer, and hotel CSV files (auto-generating reproducible datasets via `ETL/generate_raw_data.py` if missing).
- Extracts unique `(country_code, city)` tuples and enriches them via `OpenCageGeocoder`.

### 2. Transform (`ETL/transform.py`)
- Standardizes raw headers into consistent `snake_case` and normalizes string casing/whitespace.
- Imputes non-critical missing values (`216` missing `children`, `144` missing `meal_plan`, `48` missing customer `email` records).
- Removes duplicate business keys (**216** duplicate bookings and **60** duplicate customers).
- Quarantines **162** corrupt records (`72` invalid ADRs, `54` zero-stay rows, `36` zero-guest rows) into `Data/Cleaned Data/quarantined_bookings.csv`.
- Computes derived attributes: `total_stay_nights`, `total_guests`, `potential_revenue`, and `total_revenue`.
- Builds a continuous 3-year **Date Dimension** (`dim_date`: `1,096` calendar days) and **Location Dimension** (`dim_location`: `18` markets) with deterministic surrogate keys and strict referential integrity.

### 3. Load (`ETL/load.py`)
- Enforces **dimension-first loading** (`dim_customer` → `dim_hotel` → `dim_date` → `dim_location` → `fact_booking`) with Primary and Foreign Keys.
- **MySQL Mode (`DB_BACKEND=mysql`)**: Executes `SQL/schema.sql` and loads cleaned CSVs via `LOAD DATA LOCAL INFILE` (with automatic batched `INSERT` fallback).
- **SQLite Mode (`DB_BACKEND=sqlite`, default)**: Executes `SQL/schema_sqlite.sql` with `PRAGMA foreign_keys = ON` into `Data/Warehouse/hotel_dw.sqlite`.

---

## Data Warehouse Design (Star Schema)

```mermaid
erDiagram
    dim_customer ||--o{ fact_booking : "customer_key"
    dim_hotel ||--o{ fact_booking : "hotel_key"
    dim_date ||--o{ fact_booking : "arrival_date_key"
    dim_location ||--o{ fact_booking : "location_key"

    fact_booking {
        int booking_key PK
        varchar booking_id UK
        int customer_key FK
        int hotel_key FK
        int arrival_date_key FK
        int location_key FK
        int lead_time
        int total_stay_nights
        int total_guests
        decimal adr
        decimal total_revenue
        decimal potential_revenue
        tinyint is_canceled
    }
    dim_customer {
        int customer_key PK
        varchar customer_id UK
        varchar customer_type
        varchar loyalty_tier
        tinyint is_repeated_guest
        varchar age_group
    }
    dim_hotel {
        int hotel_key PK
        varchar hotel_id UK
        varchar hotel_name
        varchar hotel_type
        decimal star_rating
        int total_rooms
    }
    dim_date {
        int date_key PK
        date full_date UK
        int year
        int quarter
        int month
        varchar season
        tinyint is_weekend
    }
    dim_location {
        int location_key PK
        varchar raw_country_code
        varchar city
        varchar country_name
        varchar region
        decimal latitude
        decimal longitude
    }
```

| Table | Role | Clean Rows | Primary Key |
|---|---|---:|---|
| `fact_booking` | Fact Table | **17,838** | `booking_key` |
| `dim_customer` | Dimension | **6,000** | `customer_key` |
| `dim_hotel` | Dimension | **12** | `hotel_key` |
| `dim_date` | Dimension | **1,096** | `date_key` |
| `dim_location` | Dimension | **18** | `location_key` |

---

## Data Validation (8/8 Checks Passed)

Executed automatically by `ETL/validate.py` using `SQL/validation.sql`:

| # | Validation Check | Verification Summary | Status |
|---|---|---|---|
| 1 | Record Count Validation | Exact match between cleaned CSVs and all 5 loaded DW tables | **PASS** |
| 2 | Foreign Key Integrity Checks | 0 orphan records across customer, hotel, date, and location FKs | **PASS** |
| 3 | Duplicate Detection | 0 duplicate business keys across fact and dimension tables | **PASS** |
| 4 | Null Value Checks | 0 null values across surrogate keys, ADR, stay nights, and guests | **PASS** |
| 5 | Data Type Validation | 0 invalid `YYYYMMDD` keys, lat/lon coordinates, or hotel ratings | **PASS** |
| 6 | Business Rule Validation | 0 invalid ADRs, stay/guest mismatches, or revenue formula errors | **PASS** |
| 7 | Summary-Level Validation | DW reconciled: **$12,195,146.50** realized rev, **$244.65** avg ADR, **25.04%** cancel rate | **PASS** |
| 8 | Data Correction & Cleanup | 216 dupes removed, 408 nulls imputed, 162 anomalies quarantined; 0 remain | **PASS** |

---

## Machine Learning — ADR Forecasting

Models are queried directly from the validated Star Schema Data Warehouse (`17,838` rows; reproducible 80/20 split: `14,270` train / `3,568` held-out test, `random_state=42`) using leak-free booking-time features in [`Machine Learning/train_adr_models.py`](Machine%20Learning/train_adr_models.py) and [`Machine Learning/adr_prediction.ipynb`](Machine%20Learning/adr_prediction.ipynb):

| Model | 3-Fold CV R² | Held-Out Test R² | Test RMSE (USD) | Test MAE (USD) | Test MAPE (%) |
|---|---:|---:|---:|---:|---:|
| Linear Regression | 0.6380 | 0.6463 | $53.78 | $40.00 | 17.14% |
| Random Forest (Tuned) | 0.7056 | 0.7328 | $46.74 | $35.28 | 15.30% |
| **XGBoost (Tuned)** *(Best)* | **0.7541** | **0.7725** | **$43.13** | **$32.51** | **14.01%** |

Tree-based ensembles capture nonlinear interactions across room type, hotel type, seasonality, meal plan, and booking lead time, improving Test R² by **+0.1262** and cutting RMSE by **$10.65/night** over Linear Regression.

![Model Comparison](Machine%20Learning/artifacts/model_comparison.png)
![Feature Importances](Machine%20Learning/artifacts/feature_importance.png)

---

## Business Intelligence Dashboards

An enterprise-grade **Premium Light Mode** BI platform inspired by Stripe, Linear, and Vercel Analytics spanning **8 dedicated analytical pages**:

- **Overview** — 6 KPI cards with honest period-over-period comparisons + 2-column 6-chart executive layout
- **Booking Analytics** — Reservation trends, booking status mix, lead-time cancellation risk, and ALOS
- **Revenue Analytics** — Realized revenue vs. cancellation leakage, ADR trajectories, segment & meal-plan lift
- **Customer Insights** — Repeat vs. new guest cohorts, customer type mix, loyalty retention, and age-group spend
- **Occupancy Analysis** — Occupied room nights, seasonal utilization, weekday/weekend mix, and property occupancy
- **Geographic Insights** — OpenCage-enriched interactive world map, top origin markets, and country revenue table
- **Hotel Performance** — City vs. Resort vs. Boutique benchmark, portfolio matrix, and full property scorecard
- **ADR Forecasting** — Actual ML model comparison, Actual vs. Predicted diagnostics, feature importances, and a **Live XGBoost ADR Pricing Simulator**

Delivered across three channels:
1. **Streamlit Enterprise BI App** (`Dashboard/streamlit_app.py`) — Collapsible sidebar, global search, date range picker, live cache refresh, multi-select filter bar with reset, and filtered CSV export.
2. **Standalone Interactive HTML Dashboard** (`Dashboard/hotel_bi_dashboard.html`) — Zero-server Light Mode Plotly.js dashboard ready to open in any browser.
3. **Power BI Desktop Toolkit** (`Power BI/`) — Complete DAX measures (`dax_measures.dax`), Power Query M connectors (`power_query_m.pq`), Star Schema specification (`data_model_spec.json`), and setup guide (`POWER_BI_SETUP_GUIDE.md`).

---

## Technologies Used

| Category | Tools & Libraries |
|---|---|
| Programming | Python 3.11 |
| Data Engineering & ETL | Pandas, NumPy, Requests, python-dotenv, OpenCage Geocoding API |
| Data Warehouse | MySQL 8.0+ (`LOAD DATA LOCAL INFILE`), SQLite 3 (local mirror) |
| Machine Learning | Scikit-learn, XGBoost, Joblib, Jupyter (`nbformat`, `nbclient`) |
| BI & Visualization | Streamlit, Plotly, Matplotlib, Seaborn, Power BI (DAX / Power Query M) |
| Reporting & Testing | ReportLab (PDF Presentation), Pytest (`9/9` automated tests) |

---

## Project Structure

```text
HotelMetrics/
├── .streamlit/
│   └── config.toml                  # Native Premium Light Mode Streamlit theme
├── config/
│   ├── __init__.py
│   ├── settings.py                  # Environment, DB, OpenCage, path & branding config
│   └── logging_config.py            # Rotating file + console structured logging
├── Data/
│   ├── Raw Data/                    # Raw multi-source CSVs (bookings, customers, hotels)
│   ├── Cleaned Data/                # Cleaned Star Schema CSVs, geocoding cache, audit & quarantine
│   └── Warehouse/                   # SQLite DW mirror + validation reports (JSON & MD)
├── ETL/
│   ├── generate_raw_data.py         # Reproducible realistic raw data generator
│   ├── geocoder.py                  # OpenCage API client w/ cache, backoff & offline fallback
│   ├── extract.py                   # CSV extraction & location enrichment
│   ├── transform.py                 # Cleaning, derived metrics & Star Schema modeling
│   ├── load.py                      # Dimension-first loader (MySQL LOAD INFILE / SQLite)
│   ├── validate.py                  # 8 automated SQL Data Warehouse validation checks
│   └── run_pipeline.py              # End-to-end ETL CLI orchestrator
├── SQL/
│   ├── schema.sql                   # Production MySQL 8.0+ Star Schema DDL
│   ├── schema_sqlite.sql            # Local SQLite Star Schema DDL
│   ├── validation.sql               # 8 SQL validation queries
│   └── analytics_queries.sql        # Executive analytical SQL queries
├── Machine Learning/
│   ├── train_adr_models.py          # Model training, tuning, plots & artifact export
│   ├── build_notebook.py            # Reproducible notebook builder & executor
│   ├── adr_prediction.ipynb         # Executed Jupyter notebook with real outputs & charts
│   └── artifacts/                   # best_adr_model.joblib, model_evaluation.json, PNG charts
├── Power BI/
│   ├── dax_measures.dax             # Complete DAX measures library
│   ├── power_query_m.pq             # Power Query M connectors (CSV & MySQL)
│   ├── data_model_spec.json         # Star Schema relationship specification
│   └── POWER_BI_SETUP_GUIDE.md      # Power BI Desktop assembly & refresh guide
├── Dashboard/
│   ├── data_service.py              # Decoupled DW queries, filter engine, KPI & CSV export logic
│   ├── theme.py                     # Premium Light Mode design tokens, CSS & Lucide SVG icons
│   ├── components.py                # Reusable sidebar, topbar, filter bar, KPI & card primitives
│   ├── views/                       # 8 dedicated analytical page modules
│   ├── streamlit_app.py             # Main Streamlit enterprise dashboard entry point
│   ├── generate_html_dashboard.py   # Matching Light Mode standalone HTML dashboard generator
│   └── hotel_bi_dashboard.html      # Ready-to-open interactive HTML BI dashboard
├── Presentation/
│   ├── generate_presentation.py     # Executive PDF slide generator from real metrics
│   └── DWBI-Presentation.pdf        # 9-slide widescreen executive presentation
├── tests/
│   ├── test_etl.py                  # Automated ETL, geocoder & validation tests
│   ├── test_ml.py                   # Automated ML evaluation, inference & notebook tests
│   └── test_dashboard.py            # Automated dashboard KPI, filter & export verification tests
├── .env.example
├── .gitignore
├── pytest.ini
├── requirements.txt
└── README.md
```

---

## Quick Start (Windows PowerShell)

```powershell
# 1. Install dependencies
pip install -r requirements.txt

# 2. (Optional) Configure MySQL or OpenCage API Key
Copy-Item .env.example .env
# Edit .env to set DB_BACKEND=mysql and/or OPENCAGE_API_KEY=<your_key>
# Leave defaults for zero-config local SQLite + offline geocoding fallback.

# 3. Run the complete ETL pipeline + all 8 Data Warehouse validations
python ETL/run_pipeline.py

# 4. Train & evaluate ML models (Linear Regression, Random Forest, XGBoost) + execute notebook
python "Machine Learning/train_adr_models.py"
python "Machine Learning/build_notebook.py"

# 5. Generate standalone HTML dashboard & executive PDF presentation
python Dashboard/generate_html_dashboard.py
python Presentation/generate_presentation.py

# 6. Launch interactive Streamlit Enterprise BI Dashboard
streamlit run Dashboard/streamlit_app.py

# 7. Run automated test suite
pytest -v
```

---

## Future Improvements

- Real-time booking ingestion via Kafka / Change Data Capture (CDC)
- Cloud Data Warehouse deployment (Snowflake, BigQuery, or Amazon Redshift)
- Automated ETL orchestration with Apache Airflow or Prefect
- Time-series demand forecasting (Prophet / SARIMAX)
- Cancellation risk and customer churn classification models

---

## Author

**Anusha Hasan**  
Final-Year BS Computer Science Student | KIET  
- **GitHub:** [https://github.com/Anusha-hasan25](https://github.com/Anusha-hasan25)  
- **LinkedIn:** [https://www.linkedin.com/in/anushahasan25/](https://www.linkedin.com/in/anushahasan25/)

---

<p align="center"><sub>© 2026 Anusha Hasan | Final-Year BS Computer Science Student | KIET</sub></p>
