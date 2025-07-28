# Component: ForecastChart

## 1. Purpose

The `ForecastChart` is the primary visualization of the application. It displays a time-series chart of weekly hospital admissions for a selected location. It is designed to provide a comprehensive view by overlaying historical ground truth data, current ground truth data, and multi-model forecasts with their associated prediction intervals.

---

## 2. Dependant Filters (from Redux)

This component's view is controlled by the `forecastSettings` slice.

-   **`userSelectedWeek`**: `Date` - The currently selected `referenceDate` (forecast submission week). The chart displays predictions that *originate* from this week. This is controlled by the vertical indicator line.
-   **`USStateNum`**: `string` - The selected US state or territory code (e.g., "US", "01").
-   **`forecastModel`**: `string[]` - An array of selected model names to be rendered on the chart.
-   **`numOfWeeksAhead`**: `number` - The maximum forecast horizon (0-3 weeks) to display from the `userSelectedWeek`.
-   **`dateStart` / `dateEnd`**: `Date` - The visible date range on the x-axis, controlled by the season selector and date pickers.
-   **`yAxisScale`**: `"linear" | "log"` - Toggles the y-axis between linear and logarithmic scales.
-   **`confidenceInterval`**: `string[]` - An array of selected prediction intervals to display (e.g., `["50", "90"]`).
-   **`historicalDataMode`**: `boolean` - Toggles the display of historical ground truth data for comparison.

---

## 3. Key Interactions

-   **Hover:** Moving the mouse over the chart area displays a vertical "follow line" that snaps to the nearest weekly data point. A detailed corner tooltip appears, showing ground truth, historical data (if active), and prediction details for all selected models for that week.
-   **Click:** Clicking on the chart sets the main vertical indicator to that week. This updates the `userSelectedWeek` in Redux, which in turn causes the chart to re-render the forecast projections originating from that newly selected week. There can only be one selected week at all times.
-   **Click & Drag:** Clicking and dragging the mouse across the chart updates the vertical indicator in real-time, allowing users to step through different forecast weeks rapidly.

---

## 4. Data Requirements (The Contract)

This component is a primary consumer of the `referenceDate`-keyed `timeSeriesData` and also uses `historicalDataMap`.

### Primary Data Source: `mainData.timeSeriesData`

-   **Shape of Source Data:** The `referenceDate`-keyed, partitioned structure: `{ [seasonId]: { partitions: { ...data } } }`.
-   **Selector (`selectDataForForecastChart`):**
    1.  The selector receives the full `timeSeriesData` object and the `dateStart`, `dateEnd`, and `USStateNum` filters.
    2.  It intelligently traverses only the seasons and partitions that overlap with the user's selected date range.
    3.  It extracts all data points for the selected `USStateNum` within that range.
    4.  It returns a clean array of time-series objects: `[{ date: referenceDate, groundTruth: {...}, predictions: { modelA: {...}, modelB: {...} } }, ...]`.

### Secondary Data Source: `mainData.historicalDataMap`

-   **Shape:** `{ [isoAssociatedDate]: { [stateNum]: { ... } } }`.
-   **Selector (`selectHistoricalDataForWeek`):**
    1.  Takes the `userSelectedWeek` as input.
    2.  Calculates the associated historical date (`userSelectedWeek` - 1 week).
    3.  Performs a direct lookup into `historicalDataMap` to get the relevant historical data for that week and state.
    4.  Returns a simple array of `DataPoint`s.

### Component-Side Processing (Post-Refactor)

After receiving data from selectors, the component performs final, lightweight filtering inside its main `useEffect`:
-   It filters the `predictions` object within each data point to only include models the user has checked in `forecastModel`.
-   It identifies the data point corresponding to `userSelectedWeek` and extracts its predictions, filtering them by `horizon <= numOfWeeksAhead` to draw the forecast lines.

---

## 5. Implementation Details

-   **Rendering Engine:** The chart is rendered using `D3.js`. The main `useEffect` hook orchestrates the entire rendering pipeline, tearing down and rebuilding the chart on dependency changes.
-   **Axis Generation:** The x-axis is a `d3.scaleUtc` with dynamically generated Saturday ticks to prevent cluttering. The y-axis can be either `d3.scaleLinear` or `d3.scaleSymlog`.
-   **Interactivity:** A transparent `<rect>` overlay captures all mouse events (`mousemove`, `click`, `mousedown`, `mouseup`) to drive the interactive features like the tooltip and vertical indicator.