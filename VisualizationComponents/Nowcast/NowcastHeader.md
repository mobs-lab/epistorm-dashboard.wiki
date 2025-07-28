# Component: NowcastHeader

## 1. Purpose

This auxiliary component acts as the main header for the "Nowcast" section of the Forecasts page. It displays the currently selected location's name and provides a dropdown to select the model used for the `NowcastStateThermo` and `NowcastGauge` widgets.

---

## 2. Dependant Filters (from Redux)

This component reads from and writes to the `forecastSettings` slice:

-   **Reads:**
    -   `USStateNum`: `string` - Used to look up the full state name.
    -   `userSelectedRiskLevelModel`: `string` - To set the current value of the model dropdown.
-   **Writes:**
    -   `updateUserSelectedRiskLevelModel`: Dispatched when the user selects a new model from the dropdown.

---

## 3. Data Requirements (The Contract)

### Primary Data Source: `mainData.locations` & `mainData.nowcastTrends`

-   **`locations`**: The component needs the `locations` array to map the `USStateNum` code to a human-readable `stateName`. This is sourced via a simple Redux selector.
-   **`nowcastTrends`**: The component needs the list of model names that have nowcast data. A selector will extract the top-level keys (`Object.keys`) from the `nowcastTrends` object to populate the model dropdown options.

### Client-Side Selector Logic (`selectNowcastMetadata`):

A selector can be created to provide all necessary data for this header.
1.  **Inputs:** `selectLocations`, `selectNowcastTrends`, `selectForecastFilters`.
2.  **Transform Logic:**
    -   Looks up the `stateName` from the `locations` array based on `USStateNum`.
    -   Extracts the model names from the keys of the `nowcastTrends` object.
    -   Returns an object: `{ stateName: "California", modelOptions: ["ModelA", "ModelB", ...] }`.

---

## 4. Implementation Details

-   The component is a standard React component with no complex state or effects.
-   The model dropdown is a controlled `<select>` element tied to the `userSelectedRiskLevelModel` state.