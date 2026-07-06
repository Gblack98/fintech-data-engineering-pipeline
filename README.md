# ⚙️ Fintech Data Engineering — ETL Pipeline & Feature Store

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![Polars](https://img.shields.io/badge/Polars-Fast_ETL-orange) ![License](https://img.shields.io/badge/License-MIT-green)

> Production-ready data engineering pipeline for fintech: ETL with Polars, Feature Store simulation, RFM analysis, and pipeline orchestration framework.

## Problem Statement

Digital lenders scoring millions of customers daily require a robust, scalable data engineering layer that can process millions of transactions, compute features in near real-time, and serve them reliably to ML models.

## Architecture

```
Raw Transactions (CSV / DB / Stream)
    ↓
[ EXTRACT ] ──► Polars (10x faster than Pandas for large datasets)
    ↓
[ VALIDATE ] ──► Data Quality checks (null rates, amount bounds, timestamp validity)
    ↓
[ TRANSFORM ] ──► Feature Engineering
    ├── Rolling window features (1h, 24h, 7d, 30d)
    ├── RFM Analysis (Recency, Frequency, Monetary)
    ├── Behavioral patterns (time-of-day, merchant categories)
    └── Velocity features (tx count per hour per customer)
    ↓
[ FEATURE STORE ] ──► Batch features cached | Real-time lookup by entity
    ↓
[ LOAD ] ──► ML-ready feature matrix → Model inference
```

## Feature Store Design

```python
fs = SimpleFeatureStore()
fs.register_feature('avg_amount_7d', fn=rolling_mean_7d, window='7d')
fs.register_feature('tx_velocity_1h', fn=count_last_hour, window='1h')
features = fs.get_features_for_entity(customer_id='C001', feature_names=[...])
```

## Kaggle Notebook

[![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/ibrahimagabardiop/fintech-data-engineering-pipeline)

## Datasets

- [`computingvictor/transactions-fraud-datasets`](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets) — 334 votes
- [`sgpjesus/bank-account-fraud-dataset-neurips-2022`](https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022) — NeurIPS 2022

## Tech Stack

```
Python · Polars · Pandas · scikit-learn · Matplotlib · Seaborn
```

## Author

**Ibrahima Gabar Diop** — [Kaggle](https://www.kaggle.com/ibrahimagabardiop) · [GitHub](https://github.com/Gblack98)
