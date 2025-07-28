# Component: ForecastChartHeader

## 1. Purpose

This is an auxiliary component that serves as the title and control bar for the `ForecastChart`. It provides context for the chart and contains the slider toggle for `historicalDataMode`.

---

## 2. Dependant Filters (from Redux)

This component reads from and writes to a single state variable in the `forecastSettings` slice:

-   **`historicalDataMode`**: `boolean` - Reads this value to set the state of the toggle switch. Dispatches `updateHistoricalDataMode` on change.

---

## 3. Key Interactions

-   **Toggle Switch:** Clicking the switch toggles the `historicalDataMode` boolean in the Redux store. This causes the `ForecastChart` to re-render and either show or hide the historical data overlay.
-   **Info Button:** Clicking the info button displays a modal with explanatory text about the weekly hospital admissions forecast.

---

## 4. Data Requirements (The Contract)

This component has **no direct dependency on the main application data (`app_data_*.json`)**. It only interacts with the user-settings state within Redux.