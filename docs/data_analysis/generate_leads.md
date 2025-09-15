# Data Analysis – Generate Institutional Leads

## generate_leads.py

Standalone script that scores institutions for a **specific journal (base ISSN)** using the clustered institution dataset and institutional metrics.

## Location

`data_analysis/generate_leads.py`

## Overview
Reads the clustered institution list (`global_clusters.json`) and the institution-level metrics (`institutional_database.json`) for the selected base ISSN, prepares features, computes a composite **Lead Score (0–100)** from four components (Commitment, Ecosystem, Momentum, Open), assigns **tiers** (High/Medium/Low), and suggests an **agreement type** (TA / Waiver / Other).  
The output keeps region information (carried from the institutional DB when present or derived from country) and writes `institutional_leads.json` in the base ISSN’s folder.

## Inputs

### Required
- **Base ISSN** (string) — provided via **STDIN**.
- **Files from base ISSN folder** (`data_fetching/data/<ISSN>/`)
  - `global_clusters.json` — clustered institutions produced by `cluster.py` (JSON array).
  - `institutional_database.json` — institution-level metrics produced by `institution_database.py` (JSON or JSON Lines).

### CLI flags
- `--tier-mode {percentile,fixed}` — tiering strategy (default: `percentile`).
- `--high-cutoff <int>` — High tier cutoff when `--tier-mode fixed` (default: `70`).
- `--medium-cutoff <int>` — Medium tier cutoff when `--tier-mode fixed` (default: `45`).
- `--debug` — append component scores and RAW, pre-transformed values to the output JSON.

## Outputs

### Final dataset:
`data_fetching/data/<ISSN>/institutional_leads.json` (JSON array)

Each record represents one institution with fields:

- `institution` — institution name (normalized)
- `country` — ISO‑3166 alpha‑2 code (normalized)
- `region` — carried from institutional DB or derived from `country`
- `cluster` — integer cluster label if present in `global_clusters.json`
- **Core metrics** (carried/derived): `publications`, `journal_publications`, `paid_articles`, `oa_percentage`, `in_open_apc_institution`, `apc_total_euro`
- **Scores / labels**:
  - `Lead Score` — integer 0–100 from weighted components (Commitment 40% + Ecosystem 20% + Momentum 20% + Open 20%)
  - `Tier` — High / Medium / Low (percentile‑based by default, or fixed cutoffs)
  - `Agreement Suggestion` — **TA** (Transformative Agreement), **Waiver**, or **Other`**
  - `APC Confidence` — High / Low (based on OpenAPC presence or high paid_articles)

**Debug-only fields** (added with `--debug`): component scores (`Commitment`, `Ecosystem`, `Momentum`, `Open`) and RAW values (`publications_raw`, `journal_publications_raw`, `paid_articles_raw`, `apc_total_euro_raw`).

## Console output
- Step logs for path resolution, input loading, roster/metrics join, scoring, tiering, suggestion assignment, and file write.
- A printed `DataFrame.info()` and `head()` of the final output.

## Usage

### Data shaping
- **Input reading**: auto-detects JSON vs JSON Lines for both inputs.
- **Normalization & hygiene**: trims and normalizes `institution` / `country`; drops rows with empty institution or country (matches clustering hygiene).
- **Roster construction**: takes the deduplicated set of institutions from `global_clusters.json`; merges institutional metrics from `institutional_database.json`.
- **Region**: carried over if present in metrics; otherwise derived from ISO2 country via a lightweight mapping.
- **Defaulting & clipping**:
  - Fill missing numeric metrics with defaults (e.g., `months_since_last_pub=60`, `growth_rate=0.0`).
  - Clamp fraction fields to `[0,1]` (auto‑downscale 0..100 inputs).
  - Floor non‑negative metrics to `>=0`.
- **Transforms**:
  - Winsorize `publications`, `journal_publications`, `paid_articles`, `apc_total_euro` to 1st–99th pct.
  - Apply `log1p` to the same variables to stabilize skew.
- **Component construction**:
  - **Commitment** = mean( `log1p_journal_publications` (min‑max), `1 − months_since_last_pub/48` (clipped to 0..1), `leadership_percentage` )
  - **Ecosystem** = mean( `log1p_publications` (min‑max), `journal_publications / publications` )
  - **Momentum** = mean( winsorized+min‑max **positive** `growth_rate`, winsorized+min‑max `consecutive_years` )
  - **Open** = max( `in_open_apc_institution`, 0.6·min‑max(`log1p_paid_articles`) + 0.4·`oa_percentage` )
- **Scoring & tiering**:
  - **Lead Score** = 0.40·Commitment + 0.20·Ecosystem + 0.20·Momentum + 0.20·Open (scaled to 0–100, rounded to int).
  - **Tier**: default **percentile** mode (P75=High, P40=Medium); optional **fixed** mode via cutoffs.
- **Agreement suggestions** (updated rules):
  - **TA**: `journal_publications ≥ 10` **AND** (`oa_percentage < 0.5` **OR** `in_open_apc_institution` **OR** `paid_articles ≥ P60`).
  - **Waiver**: `1..9` journal publications **AND** `oa_percentage ≥ 0.4` **AND** **NOT** `in_open_apc_institution` **AND** `paid_articles < P60`.
  - **Other**: otherwise.
- **APC Confidence**:
  - **High** if `in_open_apc_institution` is true **or** `paid_articles ≥ P60`; otherwise **Low**.
- **Output**: select visible columns (plus debug columns if `--debug`), sort by (`Tier`, `Lead Score` desc), and write JSON.

### Dependencies
- Python packages: `pandas`, `numpy`, `argparse`
- Standard library: `json`, `io`, `math`, `os`, `sys`
