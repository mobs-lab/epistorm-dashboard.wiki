## Overview

The Evaluations page (`/evaluations`) is the central hub for assessing the performance of various flu forecast models. It provides a comprehensive suite of tools for both high-level seasonal comparisons and detailed, granular analysis of individual model predictions against ground truth data.

The page is split into two primary views, accessible via tabs:

1.  **Season Overview:** Presents aggregated performance metrics across entire flu seasons or other time periods, allowing for quick comparison of models.
2.  **Single Model:** Offers a deep dive into a specific model's performance for a selected location and forecast horizon over time.

## Component Structure

The page uses a tabbed interface to switch between its two main functionalities. The overall layout is managed by a custom CSS Grid (`evaluations-page-grid.css`), which allocates space for a settings/filter panel and a main content area.

```
+------------------------------------+------------------+
|      Tab Bar (Season / Single)     |                  |
+------------------------------------+  Settings Panel  |
|                                    | (Context-         |
|         Main Content Area          |  specific)       |
|      (Displays content for         |                  |
|        the active tab)             |                  |
|                                    |                  |
+------------------------------------+------------------+
```

### Season Overview Tab Components

- **[SeasonOverviewSettings](SeasonOverviewSettingsPanel)**: A settings panel for filtering by models, forecast horizons, and aggregation periods.
- **[SeasonOverviewLocationAggregatedScoreChart](SeasonOverviewLocationAggregatedScoreChart)**: Displays box plots for `WIS/Baseline` and `MAPE` scores, summarizing score distributions for selected models.
- **[SeasonOverviewPIChart](SeasonOverviewPIChart)**: A calibration plot showing empirical vs. nominal coverage for prediction intervals.
- **[SeasonOverviewUSStateMap](SeasonOverviewUSStateMap)**: A choropleth map visualizing the average performance score of a single model across all states.

### Single Model Tab Components

- **[SingleModelSettingsPanel](SingleModelSettingsPanel)**: A settings panel for selecting a single model, location, forecast horizon, season, and score metric.
- **[SingleModelHorizonPlot](SingleModelHorizonPlot)**: A detailed time-series chart comparing a model's prediction intervals and median forecast against actual surveillance data for a specific target week.
- **[SingleModelScoreLineChart](SingleModelScoreLineChart)**: A line chart that tracks a model's performance score (`WIS/Baseline` or `MAPE`) over time for a given horizon.

## State Management

The page relies heavily on Redux for managing state, utilizing several key slices:

- `evaluationData`: Contains all pre-processed and pre-aggregated evaluation scores (`WIS/Baseline`, `MAPE`, `Coverage`) after the refactor.
- `evaluationsSeasonOverviewSettings`: Manages user filter selections for the Season Overview tab.
- `evaluationsSingleModelSettings`: Manages user filter selections for the Single Model tab.
- `groundTruthSlice`: Provides surveillance data used in the `SingleModelHorizonPlot`.
- `predictionsSlice`: Provides model prediction data used in the `SingleModelHorizonPlot`.
- `locationSlice`: Used by settings panels for state selection.

## Interfaces

This page and its children utilize evaluations data structures (see [Data Interfaces](CustomDataInterface)). After the data pipeline refactor, the most critical interfaces are:

- `AppDataEvaluations`: The top-level object for all pre-calculated evaluation data.
- `PrecalculatedEvaluationData`: The nested object containing pre-aggregated stats for `iqr`, `stateMap_aggregates`, and `detailedCoverage_aggregates`.
- `BoxplotStats`, `SumCount`: The specific shapes for the pre-calculated statistics.
- `DataPoint`, `PredictionDataPoint`: Used by the Single Model view to show raw forecast and surveillance data.

## Related Components

- [[SeasonOverviewUSStateMap]]
- [[SeasonOverviewPIChart]]
- [[SeasonOverviewLocationAggregatedScoreChart]]
- [[SingleModelHorizonPlot]]
- [[SingleModelScoreLineChart]]
- [[MapSelectorPanel]]
- [[SeasonOverviewSettingsPanel]]
- [[SingleModelSettingsPanel]]

## Usage

The component is the primary entry point for the `/evaluations` route and is mounted within the evaluations layout.

```tsx
// /src/app/evaluations/layout.tsx
import EvaluationsPage from "./page";

export default function EvaluationsLayout({ children }) {
  return (
    <section>
      <EvaluationsPage />
    </section>
  );
}
```

## Development Notes

- The components are rendered client-side (`"use client"`).
- The layout is defined by `/src/css/evaluations/evaluations-page-grid.css`.
- After the refactor, most of the heavy data processing is offloaded to a build-time Python script, with the frontend components relying on performant `reselect` selectors for data retrieval.
