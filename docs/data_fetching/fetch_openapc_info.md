# Data Fetching – Enrich with OpenAPC

## fetch_openapc_info.py

Standalone enrichment step after generating `final_database.json`.

## Location

`data_fetching/fetch_openapc_info.py`

## Overview
Enhances the **final article-level database** with OpenAPC payment information and institution metadata.  
For each DOI, it checks whether the publication is listed in the OpenAPC dataset and appends APC-related attributes (spend, publisher, hybrid flag, paying institution, and country).  
The enriched dataset is saved as `enriched_final_db.json` in the base ISSN’s folder.

## Inputs

### Required
- **Base ISSN** (string) — provided via **STDIN**.
- **Files from base ISSN folder**
  - `final_database.json` (JSON Lines) — built by `generating_final_db.py`.

- **Side CSV files (from OpenAPC)**
  - `open_apc/csv_files/apc_de.csv` — article-level APC payment data (must include `doi` column).
  - `open_apc/csv_files/institutions.csv` — institution metadata (must include `institution` and `country`).

## Outputs

### Final dataset:
`data_fetching/data/<ISSN>/enriched_final_db.json` (JSON Lines)

Each record includes all columns from `final_database.json` plus these enrichments:

- `in_open_apc` — `"yes"` if DOI found in OpenAPC, `"no"` otherwise  
- `period` — APC payment year (integer)  
- `euro` — APC amount in EUR (float)  
- `is_hybrid` — boolean: whether the article was in a hybrid journal  
- `publisher` — publisher string from OpenAPC  
- `institution_full_name` — full name of paying institution (if listed in institutions.csv)  
- `institution_country` — country of paying institution (ISO‑compatible string)

If a DOI is not found, all enrichment fields are set to `null`/`no` as appropriate.

## Console output
- Warnings/errors if required input files are missing.  
- Step log for each chunk: number of base rows read, rows written, cumulative total.  
- Final summary: total rows read vs. written, and output path.

## Usage

### Data shaping
- Normalize DOIs before joining (stripping DOI prefixes such as `https://doi.org/`).  
- Load OpenAPC tables (`apc_de.csv` + `institutions.csv`), enrich APC rows with institution metadata.  
- Stream‑read `final_database.json` in chunks, join to OpenAPC table on normalized DOI.  
- Mark unmatched DOIs with `in_open_apc="no"`.  
- Drop helper columns (`doi_norm`, raw `institution`) before saving.  
- Append enriched rows chunk by chunk to `enriched_final_db.json` (JSON Lines).

### Dependencies
- Python packages: `pandas`, `numpy`  
- Standard library: `os`, `sys`
