# Journal Analysis — Wiki Home

Welcome! This wiki documents the **Journal Analysis** project: what it does, how the data-fetching and analysis pipeline works, and how to run or extend it.

For a detailed overview of the project, check [Project Information](README).

## What this project does
- For a base ISSN (input from user), it collects articles, authors, citation and competitor data.
- Builds a clean, **final article-level database** for analysis.
- Tracks issues with an error report.
- Enriches with **OpenAPC payment and institution data**.
- Builds an **institution-level database** with aggregated metrics and APC spend features.
- Runs **clustering analysis** to identify institutional and regional trends.
- Generates **institutional leads** with scoring, tiering, and agreement suggestions.

## Pipeline
These pages document each step of the pipeline. Work through them from top to bottom:

### Data Fetching
- [Main script](main_script)
  1. [Fetch Articles](docs/data_fetching/fetch_articles)
  2. [Fetch Authors](docs/data_fetching/fetch_authors)
  3. [Fetch References and Citations](docs/data_fetching/references_citations)
  4. [Top competitors](docs/data_fetching/top_competitors_citations)
  5. [Fetch Competitor Articles](docs/data_fetching/fetch_competitor_articles)
  6. [Fetch Competitor Authors](docs/data_fetching/fetch_competitor_authors)
  7. [Generate Final Database](docs/data_fetching/generating_final_db)
  9. [Error Tracking Report](docs/data_fetching/error_tracking)
  9. [Enrich with OpenAPC](docs/data_fetching/fetch_openapc_info)

### Data Analysis
- [Institution Database](docs/data_analysis/institution_database)
- [Cluster Institutions](docs/data_analysis/cluster)
- [Generate Leads](docs/data_analysis/generate_leads)
