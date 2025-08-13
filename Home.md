# Journal Analysis — Wiki Home

Welcome! This wiki documents the **Journal Analysis** project: what it does, how the data‑fetching pipeline works, and how to run or extend it.

For a detailed overview of the project, check [Project information](README)

## What this project does so far
- For a base ISSN (input from user), it collects articles, authors, citation and competitors data.
- Builds a clean, final database for analysis.
- Tracks issues with an error report
- Runs a clustering analysis to identify institutional and regional trends.

## Next steps to be impletemented
- Institutional lead generating model.

## Pipeline (in order)
These pages document each step of the data‑fetching pipeline. Work through them from top to bottom:

### Data Fetching

- [Main script](docs/data_fetching/main_script)
  1. [Fetch Articles](docs/data_fetching/fetch_articles)
  2. [Fetch Authors](docs/data_fetching/fetch_authors)
  3. [Fetch References and Citations](docs/data_fetching/references_citations)
  4. [Top competitors](docs/data_fetching/top_competitors_citations)
  5. [Fetch Competitor Articles](docs/data_fetching/fetch_competitor_articles)
  6. [Fetch Competitor Authors](docs/data_fetching/fetch_competitor_authors)
  7. [Generate Final Database](docs/data_fetching/fetch_competitor_articles)
  7. [Error Tracking Report](docs/data_fetching/error_tracking)

## Data Analysis

- [Clustering script](docs/data_analysis/clustering)

