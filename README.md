# NYC Rodent Inspection Analytics

**Author:** Krishan Kumar Gupta | MS Computer Engineering, NYU Tandon  
**Contact:** kg3868@nyu.edu | [github.com/Krishan101](https://github.com/Krishan101)

An end-to-end data engineering and machine learning project analyzing 16 years of NYC rodent inspection records. Covers a full PySpark ETL pipeline, ML-based infestation risk classification, and an interactive browser dashboard — no backend required.

**Dataset:** [DOHMH Rodent Inspection — NYC Open Data](https://data.cityofnewyork.us/Health/Rodent-Inspection/p937-wjvj)  
**Coverage:** 2009–2025 · ~2.72 million records · ~1 GB CSV

---

## Highlights

- **PySpark ETL** processing 2.72M records with schema enforcement, date parsing fallback, deduplication, and partitioned Parquet output
- **Feature engineering** at ZIP × year × month granularity with lag, rolling, seasonal, and expanding window features — no data leakage
- **ML classifier** (Random Forest + GBT via MLlib) with temporal train/test split achieving **AUC-ROC 0.87**, accuracy 0.83
- **Interactive dashboard** (pure HTML/JS/CSS, no framework) with animated year slider, heatmap, borough filters, ML risk explorer, and light/dark theme
- **Zero backend at serve time** — all data is pre-aggregated to JSON by the pipeline

---

## Architecture

```
Raw CSV (~1 GB)
     │
     ▼  pipeline/etl/process_rodent_data.py   (PySpark ETL)
Partitioned Parquet  [year × BOROUGH]
     │
     ├──────────────────────────────────────┐
     ▼                                      ▼
pipeline/etl/feature_engineering.py    pipeline/generate_web_data.py
     │  (ZIP × month features)              (pandas aggregations → JSON)
     ▼                                      │
pipeline/ml/train_classifier.py            │
     │  (RF + GBT, AUC 0.87)               │
     ▼                                      │
models/ + test_predictions.parquet ─────────┤
                                            ▼
                                      web/data/*.json
                                            │
                                            ▼
                                      web/index.html  (static dashboard)
```

---

## Repository Structure

```
├── pipeline/
│   ├── etl/
│   │   ├── process_rodent_data.py      # Step 1 — PySpark ETL
│   │   └── feature_engineering.py      # Step 2 — ZIP×month feature engineering
│   ├── ml/
│   │   └── train_classifier.py         # Step 3 — RF + GBT training
│   ├── generate_web_data.py            # Step 4 — aggregation + JSON export
│   └── notebooks/
│       ├── 01_full_analysis.ipynb      # Exploratory analysis
│       └── 02_model_comparison.ipynb   # Model comparison
│
├── web/
│   ├── index.html                      # Dashboard entry point
│   ├── style.css
│   ├── app.js
│   └── data/                           # Pre-aggregated JSON (output of Step 4)
│
├── data/
│   ├── processed/                      # Output of Step 1 (Parquet)
│   ├── features/                       # Output of Step 2 (Parquet)
│   └── predictions/                    # Output of Step 3 (Parquet)
│
├── models/
│   └── rodent_classifier/              # Best saved MLlib model
│
├── requirements.txt
└── README.md
```

---

## ML Results

| Model | AUC-ROC | Accuracy | F1 |
|---|---|---|---|
| Random Forest | **0.87** | **0.83** | — |
| Gradient Boosted Trees | 0.84 | 0.81 | — |

**Train:** 2009–2022 · **Test:** 2023–2025 (temporal split, no leakage)  
**Label:** `rat_positive_rate >= 20%` at ZIP × month granularity  
**Features:** 17 — lag rates, rolling averages, seasonal indicators, borough encoding

---

## Dashboard Features

| Panel | Description |
|---|---|
| KPI Cards | Total inspections, rat-positive rate, active rat signs, bait applied — with YoY delta and sparklines |
| Historical Trend | Rat-positive rate 2009–2025 with client-side linear regression projection |
| Heatmap | Leaflet map with pre-gridded (~400m cells) rat-positive intensity per year |
| Borough Comparison | Horizontal bar chart, clickable to filter all panels |
| Monthly Activity Matrix | Calendar heatmap, year × month |
| Seasonal Pattern | Monthly rat-positive % for selected year and borough |
| Top Neighbourhoods | Ranked NTA leaderboard by cumulative rat-positive count |
| Predictive Intelligence | RF model risk scores, top high-risk ZIP codes, model metadata |

**Controls:** Year slider (2009–2025), animated playback, borough pills, light/dark theme toggle

---

## Setup

**Requirements:** Python 3.13, Java 11+

```bash
git clone https://github.com/Krishan101/nyc-rodent-inspection-analytics.git
cd nyc-rodent-inspection-analytics
python3.13 -m venv .venv
source .venv/bin/activate
pip install setuptools==70.3.0
pip install -r requirements.txt
```

---

## Running

### Step 1 — ETL
Download the CSV from [NYC Open Data](https://data.cityofnewyork.us/Health/Rodent-Inspection/p937-wjvj) → Export → CSV, save to `data/raw/Rodent_Inspection.csv`, then:

```bash
python pipeline/etl/process_rodent_data.py \
  --input  data/raw/Rodent_Inspection.csv \
  --output data/processed/rodent_inspections.parquet
```

### Step 2 — Feature Engineering (optional)
```bash
python pipeline/etl/feature_engineering.py \
  --input  data/processed/rodent_inspections.parquet \
  --output data/features/rodent_features.parquet
```

### Step 3 — Train Classifier (optional)
```bash
python pipeline/ml/train_classifier.py \
  --input data/features/rodent_features.parquet \
  --model models/rodent_classifier \
  --preds data/predictions/test_predictions.parquet
```

### Step 4 — Generate Web Data
```bash
python pipeline/generate_web_data.py
```

### View Dashboard
```bash
cd web && python -m http.server 8000
# open http://localhost:8000
```

Or simply open `web/index.html` directly in your browser.

> Steps 2 and 3 are optional. The dashboard works without ML outputs — the Predictive Intelligence panel will be empty but all other panels load normally.

---

## Tech Stack

**Data Engineering:** PySpark 4.0, pandas, pyarrow, Parquet  
**Machine Learning:** PySpark MLlib (Random Forest, GBT), temporal validation  
**Visualization:** Leaflet.js, leaflet.heat, Chart.js, vanilla JS/HTML/CSS  
**Infrastructure:** Local Spark session, partitioned Parquet, static JSON serving
