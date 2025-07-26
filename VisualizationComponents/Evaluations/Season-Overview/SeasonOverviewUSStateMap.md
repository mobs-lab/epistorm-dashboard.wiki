# Component: SeasonOverviewUSStateMap

## 1. Purpose

Displays a choropleth map of the United States. Each state is colored based on the average performance score of a selected model over a specific time (aggregation) period. A color legend and a selector panel are also rendered along side it.

---

## 2. Dependant Filters (from Redux)

This component is controlled by the following user-selected filters from the `evaluationsSeasonOverviewSettings` slice:

-   `selectedAggregationPeriod`: (string) The season or time period ID (e.g., "season-2023-2024").
-   `mapSelectedModel`: (string) The name of the forecast model.
-   `mapSelectedScoringOption`: (enum: "WIS/Baseline" | "MAPE" | "Coverage") The performance metric to display.
-   `evaluationSeasonOverviewHorizon`: (number[]) An array of horizons to include in the average calculation.
-   `useLogColorScale`: (boolean) Toggles the color scale between linear and logarithmic.

---

## 3. Data Requirements

Render this component requires the following data. The pre-processing script is responsible for providing this.

### Primary Data: `stateMapScores`

A nested object providing a direct lookup for the average score.

-   **Shape:** `{ [seasonId]: { [metric]: { [model]: { [stateNum]: {[horizon] : {[sum, count]  } } } } } }`
-   **Example Lookup:** `data.precalculated.stateMap['season-2023-2024']['WIS/Baseline']['FluSight-ensemble']['US'][1,2,3]`  
-   **Derivation:** This value is pre-calculated in the Python script by:
    1.  Filtering the raw `eval_scores_df` for the given season, metric, model, and state.
    2.  Further filtering to include only scores from the horizons specified in the `evaluationSeasonOverviewHorizon` filter.
    3.  Calculating the average by concatenating all `sum` and `count` for each slice-by-horizon.

### Auxiliary Data:

-   **US Map TopoJSON:** Fetched from `/states-10m.json`.
-   **Location Data:** Used to map `stateNum` to `stateName` for tooltips. Needs the full `locations` array.

---
## 4. Current Implementation Pain Points (For Refactoring)

-   The `modelPerformanceData` `useMemo` hook currently performs the entire derivation described in section 3 on the client-side.
-   This involves filtering a large `evaluationsScoreData` array multiple times for each of the 50+ locations.
-   **Refactor Goal:** Replace the `useMemo` with a direct lookup into the pre-calculated `stateMapScores` object, keyed by the filter values.