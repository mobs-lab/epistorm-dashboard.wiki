# Forecasts Page

### The Forecasts Page has these main responsibilities:

### 1. Exist for Routing to `${domain}/forecasts` and show respective elements

### 2. Display the Forecasts Dashboard by nesting five components:

- ForecastChart: the main line chart that renders forecast data, and allow user
  interaction—see [ForecastChart](#ForecastChart)
- FiltersPane: the panel located on the right-side of page, that allows users to select/change a variety of options that
  change the way `ForecastChart` behaves. See [FiltersPane](#FiltersPane) for detail and the list of options and their
  meaning.
- SingleStateMap: located at the upper-left corner of the page, it shows the map of the US, or a spacious view of the
  selected state. See [SingleStateMap](#SingleStateMap) for detail.
- RiskLevelGauge: WIP, will show the predicted trend of the epidemic risk level of selected state. See
  [RiskLevelGauge](#RiskLevelGauge) for detail.

### 3. Import processed forecast data, the surveillance data (ground truth data), and location data; then perform a pre-processing procedure to prepare data specifically for the `ForecastChart` component.

### 4. Reference, manages, and dispatches the update of global state of the application, to Redux store.