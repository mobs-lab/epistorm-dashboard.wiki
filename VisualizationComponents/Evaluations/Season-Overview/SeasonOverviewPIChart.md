# Component: SeasonOverviewPIChart

## 1. Purpose

Displays a line chart comparing the nominal prediction interval (e.g., 95% PI) to the empirical coverage (the actual percentage of times the true value fell within that interval). This is a measure of a model's calibration. A perfectly calibrated model would fall on the `y=x` line.

---

## 2. Dependant Filters (from Redux)

This component is controlled by the following filters from the `evaluationsSeasonOverviewSettings` slice:

-   `selectedAggregationPeriod`: (string) The season or time period ID.
-   `evaluationSeasonOverviewSelectedModels`: (string[]) An array of selected model names.
-   `evaluationSeasonOverviewHorizon`: (number[]) An array of selected horizons.

---

## 3. Data Requirements (The Contract)

This component requires pre-calculated average coverage values for each prediction interval level.

### Primary Data: `precalculated.detailedCoverage`

A deeply nested object providing direct lookup for the average coverage at each PI level.

-   **Shape:** `{ [seasonId]: { [model]: { [horizon]: { [pi_level]: { sum: X, count: Y } } } } }`
    -   `pi_level`: A number like `10`, `20`, ..., `90`, `95`, `98`.
-   **Example Lookup:** `data.precalculated.detailedCoverage['season-2023-2024']['FluSight-ensemble']['1']['95']` would return the sum and count of 95% PI coverage for that model, season, and horizon.
-   **Derivation (in Python script):**
    1.  Use the `coverage_long_df` which has columns `season`, `modelName`, `horizon`, `coverage_level`, and `score` (the coverage value).
    2.  Group by `season`, `modelName`, `horizon`, and `coverage_level`.
    3.  Calculate the `sum` and keep track of `count` for each group.
    4.  Store the result in the nested structure.

#### Note on Multi-horizon selection:

Similar to the box plot chart, the client must combine results when multiple horizons are selected. Since coverage is an average, this combination doesn't affect final data accuracy.

1.  The Python script should pre-calculate `sum` and `count` for each group, not just the mean.
    -   **New Shape:** `{ [seasonId]: ... { [horizon]: { [pi_level]: { sum: X, count: Y } } } }`
2.  The client loops through the selected horizons.
3.  For each PI level (10, 20, ...), it sums the `sum` and `count` values from each selected horizon's pre-calculated object.
4.  It then calculates the final average for each PI level: `totalSum / totalCount`.
5.  This final array of points `[{ covLevel: 10, coverageValue: X }, ...]` is used to draw the line.

---

## 4. Current Implementation Pain Points (For Refactoring)

-   The `processedData` `useMemo` hook filters the entire `detailedCoverageData` array based on selected models, horizons, and the date range of the aggregation period.
-   It manually calculates the average for each of the 11 coverage levels by summing and counting inside the loop.
-   **Refactor Goal:** Replace the filtering and manual averaging with the fast lookup and combination of pre-calculated `sum` and `count` aggregates.