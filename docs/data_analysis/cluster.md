# Data Analysis – Clustering (Institutions)

## cluster.py

Standalone script that clusters institutions using the institutional database produced downstream of `generating_final_db.py` and `institution_database.py`.

## Location

`data_analysis/cluster.py`

## Overview
Reads the **institution-level** dataset (`institutional_database.json`), performs robust preprocessing (missingness filtering, median imputation by country→region→global, winsorization, `log1p` for skewed variables, scaling), and assigns each institution to a **global K-Means cluster**.  
The script **preserves all original columns** and appends a single `cluster` column, then writes two JSON files for analytics and visualization.

## Inputs

### Required
- **Base ISSN** (string) — provided via **STDIN**.
- **File from base ISSN folder**
  - `institutional_database.json` — institution-level metrics produced by `institution_database.py` (JSON or JSON Lines).

### Expected columns in `institutional_database.json`
- `institution` — institution name
- `country` — ISO‑3166 alpha‑2 code
- `region` — region bucket
- Numeric features such as `paid_articles`, `publications`, `oa_percentage`, `leadership_percentage`, `journal_publications`, `months_since_last_pub`, `growth_rate`, `consecutive_years`, `hhi_journal`, `apc_*` metrics, etc.

If no numeric feature columns are detected (after excluding `country` and `region`), the script exits with an error.

## Outputs

### Clustered dataset
`data_fetching/data/<ISSN>/global_clusters.json` (JSON array)

- Contains **all original columns** from the input plus the appended `cluster` label (integer).

### Cluster profiles
`data_fetching/data/<ISSN>/cluster_profiles.json` (pretty‑printed JSON)

- Summary metadata:
  - `n_rows`: number of institutions clustered
  - `n_features_used`: number of numeric features used in clustering
  - `algo_report`: algorithm details (`kmeans` with selected `k` and silhouette score; or `hdbscan` if enabled)
- Per‑cluster aggregates:
  - `size`
  - `feature_medians`, `feature_means`, `feature_p90` for every used feature

## Console output
- Step logs for reading input, dropping invalid country rows, feature selection, missingness filtering, imputation, winsorization/log transforms, scaling, and clustering
- Model report (selected K and silhouette score, or HDBSCAN summary)
- Paths for written outputs

## Usage

### Data shaping
- **Read** `institutional_database.json`; auto‑detects JSON vs JSON Lines.
- **Row filtering**: drops rows with invalid/empty `country` codes.
- **Feature selection**: takes all **numeric** columns except `country` and `region`.
- **Special imputations**:
  - `months_since_last_pub`: missing → `60`.
  - `growth_rate`: if an institution has zero publication signal and `growth_rate` is missing → `0.0`.
- **Missingness filter**: drops features with **> 70%** missing values.
- **Imputation**: fills remaining NaNs using **country median → region median → global median** (per feature).
- **Robust transforms**:
  - Winsorize each feature to the **1st–99th percentiles**.
  - Apply **`log1p`** to non‑negative, positively skewed variables.
- **Scaling**: `StandardScaler` over the selected features.
- **Clustering**:
  - Default: **MiniBatchKMeans** with **K search over 2..6** (best by silhouette). Deterministic `random_state=42`.
  - Optional: **HDBSCAN** (`use_hdbscan=True` and package installed).
- **Output assembly**: re‑aligns to the original input row order for surviving rows; appends **`cluster`**; writes JSON outputs.

### Dependencies
- Python packages: `pandas`, `numpy`, `scikit-learn` (`MiniBatchKMeans`, `StandardScaler`), `hdbscan` *(optional)*
- Standard library: `json`, `sys`, `pathlib`
