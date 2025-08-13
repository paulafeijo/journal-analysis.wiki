# Journal Analysis — Wiki Home

Welcome! This wiki documents the **Journal Analysis** project: what it does, how the data‑fetching pipeline works, and how to run or extend it.

For a detailed overview of the project, check [Project information](Project information).

## What this project does so far
- For a base ISSN (input from user), it collects articles, authors, citation and competitors data.
- Builds a clean, final database for analysis.
- Tracks issues with an error report
- Runs a clustering analysis to identify institutional and regional trends.
- Publishes the results in a Tableau Public dashboard.

## Next steps to be implemented
- Institutional lead generating model.

## Pipeline (in order)
These pages document each step of the data‑fetching pipeline. Work through them from top to bottom:

### Data Fetching

- [Main script](main_script)
  1. [Fetch Articles](etch_articles)
  2. [Fetch Authors](fetch_authors)
  3. [Fetch References and Citations](eferences_citations)
  4. [Top competitors](top_competitors_citations)
  5. [Fetch Competitor Articles](fetch_competitor_articles)
  6. [Fetch Competitor Authors](fetch_competitor_authors)
  7. [Generate Final Database](fetch_competitor_articles)
  8. [Error Tracking Report](error_tracking)

## Data Analysis

- [Clustering script](clustering)

