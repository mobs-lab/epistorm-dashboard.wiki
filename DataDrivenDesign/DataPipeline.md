# Data Pipeline Architecture

This document outlines the end-to-end data pipeline, from raw data retrieval via Git submodules to the final, optimized JSON files served to the frontend application. The entire process is automated by the `Weekly Data Update` GitHub Actions workflow.

## I. Data Retrieval (Automated by GitHub Actions)

The pipeline begins with the `data_retrieval.sh` script, executed by the GitHub Actions workflow.

**Trigger:** Weekly schedule (`cron`) or manual dispatch (`workflow_dispatch`).

**Responsibilities:**

1.  **Checkout & Update:** Checks out the main repository and recursively updates the Git submodules (`FluSight-forecast-hub`, `epistorm-evaluations`) to pull the latest data commits.
2.  **Compare & Copy:** The script intelligently compares the new files from the submodules against the existing raw data in the `/public/data` directory.
3.  **Staging Raw Data:** If a file is new or has changed, it is copied into a designated "staging" area within the main repository. This acts as a signal that new data is available for processing. The key destinations are:
    *   **Raw Predictions:** New forecast CSVs are copied to `/public/data/unprocessed/{model_name}/`.
    *   **Raw Surveillance (Current):** The latest `target-hospital-admissions.csv` is copied to `/public/data/ground-truth/compare/`.
    *   **Raw Evaluation Scores:** `WIS_ratio.csv`, `MAPE.csv`, and `coverage.csv` are copied to `/public/data/evaluations-score/`.
4.  **Set Environment Flags:** The script sets environment variables (`NEW_PREDICTION_DATA_COPIED`, etc.) within the GitHub Actions runner to signal which types of data have been updated.

## II. Data Pre-processing (The Master Script)

If the `data_retrieval.sh` script detects any new or changed data, the GitHub Actions workflow proceeds to execute the master Python script: `scripts/data_processing.py`.

**This script combines functionalities from previous scripts (`transform_data.py`, `clean_surveillance_data.py`, `transform_predictions_archive.py`).**

**Responsibilities:**

1.  **Ingestion:** Reads all necessary raw data from the staging locations populated in the previous step, including:
    *   `/public/data/unprocessed/{model_name}/*.csv` (Raw Predictions)
    *   `/public/data/ground-truth/compare/target-hospital-admissions.csv` (Raw Surveillance)
    *   `/public/data/evaluations-score/*.csv` (Raw Evaluation Scores)
    *   `/public/data/locations.csv` (Static geographical data)
    *   `/public/data/thresholds.csv` (Static threshold data)

2.  **Cleaning & Standardization:**
    *   **Surveillance:** Removes rows with 'NA' values, implementing the logic from the old `clean_surveillance_data.py`.
    *   **Predictions:** Standardizes column names (`forecast_date` -> `reference_date`), filters for the correct target (`wk_inc_flu_hosp`), and pivots the data from long format (one row per quantile) to wide format (one row per forecast with quantile columns). This consolidates logic from the old `transform_data.py` and `transform_prediction_archive.py`.

3.  **Nowcast Trend Extraction:**
    *   Scans the raw, long-format prediction data for the `wk_flu_hosp_rate_change` target *before* it is filtered out.
    *   Calculates the nowcast trends (increase, decrease, stable) for relevant models and structures them for the final JSON. This incorporates the nowcast-specific logic from the old `transform_data.py`.

4.  **Processing Combined Dataset & Gap-Filling:**
    *   Determines the absolute earliest and latest dates across all surveillance and prediction data.
    *   Generates a complete sequence of all Saturdays within this range.
    *   Merges the clean surveillance data with this complete sequence, filling any missing Saturdays with placeholder values (`admissions: -1`) to ensure a continuous time series. This is a critical step detailed in [AboutDateTime](AboutDateTime).

5.  **Metadata Generation & Partitioning:**
    *   Generates all static and dynamic season definitions based on the complete date range.
    *   For each season, it identifies critical dates (e.g., `firstPredRefDate`, `lastPredRefDate`) and partitions the entire time-series dataset into `pre-forecast`, `full-forecast`, `forecast-tail`, and `post-forecast` segments. Also see [AboutDateTime](AboutDateTime).

6.  **Aggregation & Structuring:**
    *   **Time-Series Data:** Structures the partitioned ground truth and prediction data into a deeply nested object keyed by `seasonId -> stateNum -> referenceDateISO` for instantaneous frontend lookups.
    *   **Evaluation Data:** Calculates all necessary pre-aggregated statistics for the Season Overview charts (IQR box plot data including raw scores, sum/count for state maps, and sum/count for PI charts).

7.  **Output Generation:**
    *   Writes all core data (metadata, locations, thresholds, nowcasts, and partitioned time-series) to `/public/data/app_data_core.json`.
    *   Writes all pre-aggregated evaluation statistics to `/public/data/app_data_evaluations.json`.

## III. Deployment (Automated by GitHub Actions)

The final stage of the workflow handles versioning and deployment.

1.  **Commit & Tag:** If the Python script runs and generates new JSON files, the workflow commits the changes (including the updated raw data and the new JSONs) to the `main` branch and creates a timestamped tag.
2.  **Branch & Merge:** It creates a `release/data-update/...` branch from the updated `main` and then merges this release branch into the `production` and `demo` branches. This ensures a clean, auditable history of data updates.
3.  **Trigger Deployments:** The successful push to the `production` and `demo` branches triggers separate deployment workflows, which build the Next.js application and deploy it to Google App Engine. The deployed application now serves the new static JSON files.