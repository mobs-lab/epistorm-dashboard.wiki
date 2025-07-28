# Component: NowcastStateThermo

## 1. Purpose

This component provides a visual summary of the hospitalization "Activity Level" for a selected location. It consists of three main parts:

1.  **A small map:** Shows the selected state (or the entire US) colored by its forecasted activity level for the `userSelectedWeek`.
2.  **A thermometer:** A vertical bar segmented into "Low", "Medium", and "High" risk levels, with lines indicating the activity level for the previous week (ground truth) and the current selected week (nowcast).
3.  **An Activity Level information panel:** A panel divided into two cells, showing forecasted & previous (reference) activity level produced by model. The exact date of these two weeks are shown to user.

And a static part:

- Three color box legend items, displaying activity level-color mapping for reference.

---

## 2. Dependant Filters (from Redux)

This component is controlled by the `forecastSettings` slice:

- `userSelectedWeek`: `Date` - The "current" week for the nowcast.
- `USStateNum`: `string` - The selected location.
- `selectedStateName`: `string` - Used for rendering the single-state map.
- `userSelectedRiskLevelModel`: `string` - The model used to get the nowcast prediction.

---

## 3. Data Requirements (The Contract)

This component requires a combination of time-series data, thresholds, and location data to perform its calculations.

### Primary Data Sources:

- **`mainData.timeSeriesData`**: To get the ground truth (`weeklyRate`) for `userSelectedWeek - 1 week` and the nowcast prediction (`median` admissions for horizon 0) for the `userSelectedWeek`.
- **`mainData.thresholds`**: To determine the boundaries for "Low", "Medium", and "High" activity levels for the selected state.
- **`mainData.locations`**: To get the `population` for the selected state, which is needed to convert the predicted `median` admissions into a `weeklyRate` for comparison with the thresholds.

### Client-Side Selector Logic (`selectNowcastActivityData`):

A smart selector will perform all the necessary lookups and calculations.

1.  **Inputs:** `selectTimeSeriesData`, `selectThresholds`, `selectLocations`, `selectForecastFilters`.
2.  **Transform Logic:**
    - Using the filters, it performs direct lookups to get the state's `thresholds` and `population`.
    - It looks up the ground truth `weeklyRate` for the previous week from `timeSeriesData`.
    - It looks up the `horizon: 0` prediction for the `userSelectedWeek` from `timeSeriesData`.
    - It calculates the predicted `weeklyRate` = `(median_admissions / population) * 100000`.
    - It compares both rates against the thresholds to determine the risk levels (e.g., "Low", "Medium").
    - Returns a clean object: `{ previousWeekLevel: "Low", currentWeekLevel: "Medium", ... }`.

---

## 4. Implementation Details

- The map rendering uses `D3.js` and `topojson-client` with a pre-fetched `states-10m.json` file.
- The thermometer is rendered using D3, with a `d3.scaleLinear` to map the risk level boundaries to pixel positions on the SVG.
