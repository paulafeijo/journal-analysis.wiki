# Journal Analysis — Wiki Home

Welcome! This wiki documents the **Journal Analysis** project: what it does, how the data‑fetching pipeline works, and how to run or extend it.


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

- [Main script](docs/main_script.md)
  1. [Fetch Articles](docs/fetch_articles.md)
  2. [Fetch Authors](docs/fetch_authors.md)
  3. [Fetch References and Citations](docs/references_citations.md)
  4. [Top competitors](docs/top_competitors_citations.md)
  5. [Fetch Competitor Articles](docs/fetch_competitor_articles.md)
  6. [Fetch Competitor Authors](docs/fetch_competitor_authors.md)
  7. [Generate Final Database](docs/fetch_competitor_articles.md)
  7. [Error Tracking Report](docs/error_tracking.md)

## Data Analysis



