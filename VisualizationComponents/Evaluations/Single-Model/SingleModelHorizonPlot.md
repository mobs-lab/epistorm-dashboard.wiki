# TODO: WIP, need to incorporate the new Dates-manipulation implementation, coordinate this with the new Forecast-side data
# Component: SingleModelHorizonPlot

## 1. Purpose

Displays a time-series chart that visualizes a single model's forecast performance for a specific state and a fixed forecast horizon. It renders the model's prediction intervals (50% and 90% PI) as stacked boxes and the median prediction as a line for each week. It overlays the actual ground truth (surveillance data) as points for direct comparison.

---

## 2. Dependant Filters (from Redux)

This component is controlled by the following filters from the `evaluationsSingleModelSettings` slice:

-   `evaluationsSingleModelViewSelectedStateCode`: (string) The selected US state or territory code.
-   `evaluationsSingleModelViewModel`: (string) The single forecast model to display.
-   `evaluationSingleModelViewHorizon`: (number) The fixed forecast horizon to visualize (e.g., 0, 1, 2, or 3).
-   `evaluationsSingleModelViewDateStart`: (Date) The start of the selected time period (from the season selector).
-   `evaluationSingleModelViewDateEnd`: (Date) The end of the selected time period.

__Note: ~~The `DateStart` and `DateEnd` are statically fixed-options for all archived seasons. For the ongoing season, the start date is fixed, end date is dynamically calculated in Python then joined together with other options.~~ See [Important Dates and Usage](/AboutDateTime)

---

## 3. Data Requirements (The Contract)

This component needs both ground truth surveillance data and detailed prediction quantile data, filtered by the user's selections. The key challenge is aligning prediction data (keyed by `referenceDate`) with ground truth data (keyed by `date`, which is equivalent to `targetEndDate`).

### Primary Data: `mainData.groundTruth` and `mainData.predictions`

The component needs access to the "raw" (but cleaned and structured) time-series data. The data should be pre-structured to allow for fast filtering.

-   **Shape for `groundTruth`**: An array of `DataPoint` objects, `[{ date, stateNum, admissions, ... }]`, pre-sorted by date.
-   **Shape for `predictions`**: An array of `PredictionDataPoint` objects, `[{ referenceDate, targetEndDate, stateNum, modelName, confidence500, ... }]`, pre-sorted by date.

### Client-Side Logic (with `reselect`):

A smart selector will be created to perform the complex alignment and filtering logic efficiently.

1.  **Input Selectors:**
    -   `selectGroundTruthData`
    -   `selectPredictionsData`
    -   `selectSingleModelViewFilters` (gets state, model, horizon, date range)
2.  **Transform Logic:** The selector's transform function will:
    -   First, perform a fast filter on `groundTruthData` to get all data points for the selected state and date range.
    -   Second, perform a fast filter on `predictionsData` to get all predictions for the selected model and state.
    -   **Crucially**, it will then iterate through the filtered predictions and create a lookup map keyed by the `targetEndDate` (as an ISO string). The values in this map will only be predictions that match the selected `horizon`. A prediction matches if `(targetEndDate - referenceDate) / 7 days === horizon`.
    -   Finally, it will merge these two datasets. It iterates through the filtered ground truth data and, for each data point, uses the lookup map to find the corresponding prediction for that week.
    -   The selector returns a single, clean array of combined data points ready for rendering: `[{ date, groundTruthValue, median, q05, q25, q75, q95 }, ...]`.

---

## 4. Current Implementation Pain Points (For Refactoring)

-   The component currently contains multiple complex data processing functions: `filterGroundTruthData`, `processVisualizationData`, and `findActualDataRange`. This logic is tightly coupled with the rendering code.
-   `processVisualizationData` has particularly complex logic involving grouping and date math to find the correct horizon, which is computationally expensive to run in the component on every re-render.
-   `findActualDataRange` is another expensive calculation that iterates through large datasets to determine the renderable domain.
-   **Refactor Goal:**
    1.  Move all the filtering, horizon calculation, and data merging logic into a memoized `reselect` selector.
    2.  The component will then receive a simple, clean array of data to render via `useAppSelector(selectHorizonPlotData)`.
    3.  The pre-structured JSON from the Python script will make the initial filtering steps inside the selector much faster.