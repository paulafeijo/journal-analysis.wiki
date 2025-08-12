# Journal Analysis — Wiki Home

Welcome! This wiki documents the **Journal Analysis** project: what it does, how the data‑fetching pipeline works, and how to run or extend it.


## What this project does
- Collects articles, authors, competitors, and citation data
- Builds a clean, final database for analysis
- Tracks issues with an error report

If you’re new, start with **Overview** and then follow the **Pipeline** in order.


## Quick start
- Read the project overview → [[README.md]]
- Run the main orchestrator → [[data_fetching/main_script.py]]
- Licenses → [[License]] · [[NCSA Open Source License]]


## Pipeline (in order)
These pages document each step of the data‑fetching pipeline. Work through them from top to bottom:

### Data Fetching

- Main Script - main_script  
  1. fetch_articles.py
  2. fetch_authors 
  3. references_citations
  4. top_competitors_citations
  5. fetch_competitor_articles
  6. fetch_competitor_authors
  7. generating_final_db
  8. error_tracking



## How to navigate
Use the sidebar for the full table of contents. Can’t see it? Create or edit **`_Sidebar.md`** to control the left‑hand navigation.


## Contributing
- Propose improvements or fixes in the main repository via Pull Requests.
- For doc changes, edit pages directly here or open a docs PR.

---

*Last updated: <!-- update date here -->* 12 Aug. 2025.