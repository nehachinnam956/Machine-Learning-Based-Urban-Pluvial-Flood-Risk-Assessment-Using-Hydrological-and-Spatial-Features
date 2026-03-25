# 🌧️ Urban Pluvial Flood Risk Assessment

A data science pipeline for predicting and classifying urban pluvial (surface water) flood risk across 63 global cities using geospatial, hydrological, and meteorological features.

---

## 📌 Project Overview

This project processes a multi-city urban flood risk dataset, applies advanced missing data imputation strategies, and produces a model-ready dataset with multi-label risk classification targets. The pipeline covers the full workflow from raw data ingestion to feature engineering.

---

## 📂 Repository Structure

```
├── urban_pluvial_flood_risk_dataset.csv   # Raw dataset (2963 records, 17 features)
├── flood_model_ready_final.csv            # Cleaned & feature-engineered dataset (23 columns)
├── modeling_visualization.py             # Modeling and visualization scripts
├── copy_of_colaboratory_release_notes.py  # Data preprocessing pipeline (Google Colab)
└── README.md
```

---

## 📊 Dataset

### Raw Dataset (`urban_pluvial_flood_risk_dataset.csv`)
- **Records:** 2,963 urban road/drainage segments
- **Cities:** 63 global cities (across Asia, Africa, Europe, Americas, Oceania)
- **Features:** 17 columns including geospatial, hydrological, and meteorological variables

### Model-Ready Dataset (`flood_model_ready_final.csv`)
- **Records:** 2,963
- **Features:** 23 columns (original features + engineered target variables)

### Key Features

| Feature | Description |
|---|---|
| `city_name` | City and country |
| `admin_ward` | Administrative ward/district |
| `latitude`, `longitude` | Geographic coordinates |
| `catchment_id` | Drainage catchment identifier |
| `elevation_m` | Terrain elevation in metres |
| `dem_source` | Source of digital elevation model |
| `land_use` | Land use classification |
| `soil_group` | Hydrological soil group |
| `drainage_density_km_per_km2` | Drainage network density |
| `storm_drain_proximity_m` | Distance to nearest storm drain (metres) |
| `storm_drain_type` | Type of storm drain infrastructure |
| `rainfall_intensity_mm_hr` | Rainfall intensity (mm/hour) |
| `return_period_years` | Storm return period (years) |

### Target Variables (Multi-label)

| Target | Description |
|---|---|
| `y_monitor` | Segment requires flood monitoring |
| `y_ponding_hotspot` | Known surface water ponding location |
| `y_low_lying` | Low-lying terrain susceptible to inundation |
| `y_extreme_rain_history` | History of extreme rainfall events |
| `y_sparse_drainage` | Inadequate drainage coverage |

---

## 🔧 Data Preprocessing Pipeline

The preprocessing notebook (`copy_of_colaboratory_release_notes.py`) applies the following steps:

### 1. Elevation Imputation — Inverse Distance Weighting (IDW)
Missing `elevation_m` values are filled using spatial IDW interpolation with the 5 nearest neighbours based on latitude/longitude coordinates.

### 2. Drainage Density Imputation — Catchment-wise Median
Missing `drainage_density_km_per_km2` values are imputed using the median within each `catchment_id`, with a global median fallback.

### 3. Storm Drain Proximity — Random Forest Imputation
A `RandomForestRegressor` (100 estimators) trained on elevation, drainage density, and coordinates predicts missing `storm_drain_proximity_m` values. A missingness indicator flag (`storm_drain_missing`) is also added.

### 4. Soil Group — Catchment-wise Mode
Categorical `soil_group` missing values are filled using the modal value within each catchment, with a global mode fallback.

### 5. Storm Drain Type — Domain-aware Fill
Missing `storm_drain_type` entries are filled with `"No_Drain"` to indicate absence of drainage infrastructure.

### 6. Multi-label Risk Encoding
The `risk_labels` column (pipe-separated string labels) is parsed and binarised using `MultiLabelBinarizer` to generate the five binary target columns.

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy scipy scikit-learn matplotlib
```

### Running the Pipeline

1. Place `urban_pluvial_flood_risk_dataset.csv` in your working directory (or Google Drive if using Colab).
2. Run the preprocessing notebook/script to generate the cleaned dataset.
3. Use `flood_model_ready_final.csv` for downstream modelling tasks.

```python
import pandas as pd

df = pd.read_csv('flood_model_ready_final.csv')
print(df.shape)        # (2963, 23)
print(df.columns.tolist())
```

---

## 🌍 Cities Covered

The dataset spans **63 cities** across 6 continents, including:

- **Asia:** Mumbai, Delhi, Chennai, Kolkata, Dhaka, Bangkok, Jakarta, Tokyo, Shanghai, Singapore, and more
- **Africa:** Lagos, Nairobi, Durban, Cape Town, Accra
- **Americas:** New York, Miami, Houston, New Orleans, São Paulo, Buenos Aires, Bogotá
- **Europe:** London, Paris, Amsterdam, Rotterdam, Barcelona, Rome, Hamburg, Copenhagen
- **Oceania:** Sydney, Brisbane, Auckland
- **Middle East:** Dubai, Doha, Riyadh, Tehran

---

## 📈 Modelling

The cleaned dataset is structured for multi-label binary classification. Recommended approaches:

- **Random Forest / Gradient Boosting** (XGBoost, LightGBM)
- **Multi-label classification** via `sklearn.multioutput.MultiOutputClassifier`
- **Evaluation metrics:** Hamming Loss, Subset Accuracy, F1-macro per label

---

## 📄 License

This project is intended for research and educational purposes.

---

## 🙏 Acknowledgements

Dataset compiled from multiple urban hydrological surveys and remote sensing sources (DEM, rainfall records). Preprocessing pipeline developed in Google Colab.
