# Component: SeasonOverviewLocationAggregatedScoreChart

## 1. Purpose

Displays a series of horizontal box plots, one for each selected model. The component can render two types of charts based on the `type` prop:
1.  **WIS/Baseline Score:** Shows the distribution of WIS scores (relative to a baseline).
2.  **MAPE Score:** Shows the distribution of Mean Absolute Percentage Error scores.

The chart visualizes the 5th, 25th, 50th (median), 75th, and 95th percentiles of the selected scores.

---

## 2. Dependant Filters (from Redux)

This component is controlled by the following filters from the `evaluationsSeasonOverviewSettings` slice:

-   `selectedAggregationPeriod`: (string) The season or time period ID (e.g., "season-2023-2024").
-   `evaluationSeasonOverviewSelectedModels`: (string[]) An array of selected model names.
-   `evaluationSeasonOverviewHorizon`: (number[]) An array of selected horizons (e.g., `[0, 1, 3]`).
-   `wisChartScaleType` / `mapeChartScaleType`: (enum: "linear" | "log") Toggles the x-axis scale.

---

## 3. Data Requirements (The Contract)

To render, this component requires pre-aggregated statistical data to avoid client-side calculation on raw scores.

### Primary Data: `precalculated iqr data + raw data entries (ultra-organized)`

A deeply nested object providing direct lookup for box plot statistics for individual horizons.

-   **Shape:** `{ [seasonId]: { [metric]: { [model]: { [horizon]: { CalculatedStatByHorizon, [score] }} } } } }`

    The `CalculatedStatByHorizon` is an object with `IQR Stat` calculated for that horizon, ready to use.
-   **Example Lookup (for a single horizon's stats):** `data.precalculated.iqr['season-2023-2024']['WIS/Baseline']['FluSight-ensemble']['1']`
-   **Derivation (in Python script):**
    1.  Group the raw evaluation score value entries by `season`, `scoreMetric`, `modelName`, and `horizon`.
    2.  For each group, apply the `calculate_boxplot_stats` function to the `score` column, and record that information to `CalculatedStatByHorizon` object. Leave the entries intact so multiple horizon concatenations can work with raw data for accuracy.

#### Note on Client-Side's choice affecting this component:

-   **Single Horizon Selected:** If `evaluationSeasonOverviewHorizon` has one item (e.g., `[1]`), the component performs a direct lookup to get the pre-calculated `CalculatedStatByHorizon` and renders the box plot directly.
-   **Multiple Horizons Selected:** If `evaluationSeasonOverviewHorizon` has multiple `horizons` (e.g., `[0, 1]`), the component:
    1.  Loops through the *selected horizons*.
    2.  Selects and gets all raw data results from multiple horizons.
    3. Concatenate results and call `calculateIQRStat()` method to get final result.
    4. Use the final result to render the chart.

---

## 4. Current Implementation Pain Points (For Refactoring)

-   The `processedData` `useMemo` hook is the primary bottleneck. It filters the entire raw `evaluationsScoreData` array (up to ~200,000 objects) based on `scoreMetric`, `modelName`, `horizon`, and `date range`.
-   After filtering, it runs `calculateBoxplotStats` on the resulting (potentially large) array of scores.
-   This entire process is repeated for every selected model, on every filter change.
-   **Refactor Goal:** Replace the expensive filtering and calculation with the fast lookup-and-combine logic described in Section 3.