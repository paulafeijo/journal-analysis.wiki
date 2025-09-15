# Data Analysis – Build Institutional Database

## institution_database.py

Standalone script (after generating `enriched_final_db.json`).

## Location

`data_analysis/institution_database.py`

## Overview
Loads the enriched article-level database (`enriched_final_db.json`), enforces final dtypes, calibrates author-role weights (First/Middle/Last) using OpenAPC overlap ground truth, and builds an **institution-level dataset**.  

Each row corresponds to one institution, aggregating publications, OA shares, APC payments, and concentration indices. The script saves the result to a newline-delimited JSON file in the base ISSN’s folder.

## Inputs

### Required
- **Base ISSN** (string) — provided via **STDIN**.
- **Files from base ISSN folder**
  - `enriched_final_db.json` (JSON Lines) — enriched article-level dataset from `generating_final_db.py`.

### Internal processing
- **Calibration** — estimates weights for allocating “paid articles” across author roles (F, M, L) via constrained optimization using DOIs with APC–affiliation overlap.  
- **Region mapping** — converts ISO2 country codes into fixed region buckets:  
  - Europe (OpenAPC strong)  
  - US & Canada  
  - China  
  - Latin America  
  - Asia-Pacific (ex-China)  
  - Middle East & Africa  
  - Other  

## Outputs

### Final dataset:
`data_fetching/data/<ISSN>/institutional_database.json` (JSON Lines)

Each record represents one institution, with fields:

- `institution` — normalized institution name (affiliation or APC payer)  
- `country` — ISO2 code or inferred country  
- `region` — one of the fixed buckets above  
- `paid_articles` — weighted count of paid articles (APC DOIs: allocated by APC euro shares; non-APC DOIs: distributed by calibrated F/M/L weights)  
- `publications` — number of unique DOIs assigned to the institution  
- `oa_percentage` — share of institution’s DOIs labeled Open Access  
- `leadership_percentage` — share of institution’s authorships in First/Last position  
- `journal_publications` — DOIs published in the base journal  
- `months_since_last_pub` — months elapsed since most recent publication (ref = Jan 1 current year)  
- `growth_rate` — slope of yearly publication counts (excluding current year)  
- `consecutive_years` — longest run of consecutive years with ≥1 publication  
- `hhi_journal` — Herfindahl–Hirschman Index of publication concentration by ISSN  
- `in_open_apc_institution` — boolean: institution has at least one APC assignment  

**APC-only metrics:**
- `apc_total_euro` — total APC spend (sum of euro values as payer)  
- `apc_publications` — count of unique APC DOIs  
- `apc_hybrid_share` — share of APC DOIs in hybrid journals  
- `apc_main_journal_share` — share of APC spend directed to the base journal  
- `apc_spend_growth_rate` — slope of yearly APC spend (excluding current year)  
- `hhi_publisher` — HHI of APC spend concentration by publisher  

## Console output
- Step-wise logging of chunk loading, dtype enforcement, and calibration  
- Summary of calibration weights and Top-1/Top-3 accuracy against APC ground truth  
- Progress messages for building institution–DOI assignments and aggregation  
- Final institution count and save confirmation  

## Usage

### Data shaping
- Stream-loads `enriched_final_db.json` in chunks with PyArrow backend.  
- Enforces final dtypes (timestamps, integers, floats, categoricals).  
- Runs calibration of F/M/L weights if APC–affiliation overlap exists; else defaults to (0.40, 0.20, 0.40).  
- Builds DOI-level institution assignments:  
  - APC DOIs: allocate by APC euro shares (fallback = equal split).  
  - Non-APC DOIs: allocate by role weights (F/M/L).  
- Aggregates to institution-level metrics, computing OA share, leadership, growth, concentration indices, and APC spend features.  
- Saves institutional database to JSON Lines format.  

### Dependencies
- Python packages: `pandas`, `numpy`, `pyarrow`, `pycountry`, `scipy` (for optimization)  
- Standard library: `sys`, `os`, `datetime`, `pathlib`  
