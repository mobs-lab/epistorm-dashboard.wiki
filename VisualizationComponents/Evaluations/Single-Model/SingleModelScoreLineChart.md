# TODO: SingleModelScoreLineChart's logic is as follows, but WIP on the date range handling: the start boundary can be found in TimeSeriesData's partitioning scheme,

# Component: SingleModelScoreLineChart

## 1. Purpose

Displays a time-series line chart of a single model's performance score (WIS/Baseline or MAPE) over time. The x-axis represents the `targetDate` of the forecast, allowing a user to see how the score for predicting a specific week evolved.

---

## 2. Dependant Filters (from Redux)

Controlled by the `evaluationsSingleModelSettings` slice:
-   `evaluationsSingleModelViewSelectedStateCode`: (string)
-   `evaluationsSingleModelViewModel`: (string)
-   `evaluationSingleModelViewHorizon`: (number)
-   `evaluationSingleModelViewScoresOption`: (enum: "WIS/Baseline" | "MAPE")
-   `evaluationsSingleModelViewDateRange`: (string) The Season ID.

---

## 3. Data Requirements (The Contract)

This component requires the time-series of evaluation scores, structured for fast retrieval.

### Primary Data Source: `evaluationData.scoresForCharts`

The component's selector reads from the pre-structured score data object.

-   **Shape of Source Data:** `{ [metric]: { [model]: { [stateNum]: { [horizon]: ScorePoint[] } } } }` where `ScorePoint` is `{ targetDate, referenceDate, score }`. The innermost array is pre-sorted by `targetDate`.
-   **Derivation (in Python script):** The Python script calculates scores and organizes them into this deeply nested structure for fast access.

### Client-Side Selector Logic (`selectScoreChartData`):

1.  **Input Selectors:**
    -   `selectScoresForChartsData` from `evaluationsSlice`.
    -   `selectSingleModelViewFilters`.
2.  **Transform Logic:**
    -   Performs a series of fast, direct key lookups on the `scoresForCharts` object using the selected filters (`metric`, `model`, `stateNum`, `horizon`) to instantly retrieve the correct pre-sorted array of scores.
    -   Performs a final, fast `.filter()` on this small array to select only the scores that fall within the user's selected season date range.
    -   Returns a simple, clean array ready for rendering.

---

## 4. Current Implementation Pain Points (For Refactoring)

-   `processScoreData` filters the large, global `evaluationsScoreData` array, creates a Map, and iterates through a generated list of Saturdays to find matches. This is a complex client-side workaround.
-   `findActualDataRange` adds further unnecessary computation on the client.
-   **Refactor Goal:** Replace all `useMemo` logic with a single `useAppSelector(selectScoreChartData)`. The selector will perform a near-instantaneous lookup and a trivial final filter.