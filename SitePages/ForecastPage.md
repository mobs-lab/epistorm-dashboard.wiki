> [!WARNING]
> Project undergoing migration to Google Cloud Platform, content subject to frequent change

## Forecast Page

### 1. Establish routing to `${domain}/forecasts`

### 2. Mount & display child components on Forecasts and Nowcasts

  For complete information on components, see [Forecast Components](ForecastComponents) and [Nowcast Components](NowcastComponents)

### 3. Fetch, parse and transform processed forecast data, the surveillance data (ground truth data), nowcast data and location data. 

### 4. Use data to generate placeholder data for missing+referenced weekly entry for surveillance (ground truth) data; generate season options and put all data into Redux.

---

## Other Note

- This page uses promises to handle the asynchronous data fetching and processing. The `useEffect` hook is used to
  trigger
  the fetching and preparation of data, as well as dispatching to Redux.

- **In this page you can find the implementation of `addBackEmptyDatesWithPrediction()` method which is crucial to
  handle
  current data where a Saturday may have no ground truth data, yet has prediction data falling on it.**