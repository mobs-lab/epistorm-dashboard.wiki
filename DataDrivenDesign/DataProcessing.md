# Data Processing

# Note: WIP doc containing migration plan rn, will change to actual name later

## Data Architecture Refactor: Pre-processing & Frontend State

<!-- TODO: Change wording after Migration is done -->

## 1. Executive Summary

This document outlines the architectural refactor for the application's data pipeline. The current client-side data fetching and processing model is a significant performance bottleneck, leading to slow initial page loads and UI lag during interaction.

The new architecture will shift this computational load to a build-time pre-processing step. A master Python script will ingest all raw data sources and produce a set of highly optimized, structured JSON files. The frontend will fetch this pre-processed data, populate a restructured Redux store, and use memoized `reselect` selectors to feed clean, minimal data to the visualization components.

Hopefully this will result in a dramatic improvement in both perceived and actual performance, while also improving code maintainability and creating a clear "data contract" between the backend processing and the frontend components.

---

## 2. The Master Pre-processing Script (`main_preprocess.py`)

This Python script is the single source of truth for all data transformation. It replaces all previous `transform_*.py` and `clean_*.py` scripts.

### Responsibilities:

1.  **Ingest:** Read all raw CSV files (locations, thresholds, ground truth, historical truth, all model predictions, all evaluation scores).
2.  **Clean:** Handle missing values, convert data types (especially dates), and standardize column names across different data sources (e.g., current vs. archive predictions).
3.  **Transform:** Pivot quantile data, calculate horizons (`targetEndDate - referenceDate`), passes and updates a list of critical dates for all time-series data.
4.  **Structure & Partition:** Assemble the final, deeply nested JSON objects as defined in Section 3. This includes partitioning time-series data into `pre-forecast`, `forecast`, and `post-forecast` periods.
5.  **Pre-aggregate:** Calculate all necessary statistics for the evaluation components (`sum` and `count` for averages, full `BoxplotStats` for quantiles).
6.  **Generate Metadata:** Create the list of season options and determine the optimal default filter settings for the initial page load.
7.  **Output:** Write the final, optimized JSON files (`app_data_core.json`, `app_data_evaluations.json`) to the `/public/data/` directory.

### Note: On point 3 and 4, see [**Critical Dates**](AboutDateTime) for more information on what they are, and how they are extracted and used to partition the dataset, for better performance.

## 3. The Optimized JSON Data Structure

The data will be split into two files to optimize initial load time.

### A. `app_data_core.json`

This file is fetched on the initial visit to the site. It is designed to be small and provide everything needed for the default **Forecasts page** view.

```typescript
// Shape of app_data_core.json
interface AppDataCore {
  defaultSettings: {
    userSelectedWeek: string; // ISO Date
    dateRange: string; // e.g., "2023-08-01/2024-07-31"
    dateStart: string; // ISO Date
    dateEnd: string; // ISO Date
    // ... other default filter values
  };
  metadata: {
    seasons: SeasonOption[];
    modelNames: string[];
    // ... other static metadata
  };
  mainData: {
    locations: LocationData[];
    thresholds: StateThresholds[];
    nowcastTrends: {
      // Keyed for fast lookup
      [modelName: string]: {
        [isoDate: string]: { decrease: number; increase: number; stable: number };
      };
    };
    historicalDataMap: {
      // Keyed by associatedDate, then stateNum
      [isoDate: string]: {
        [stateNum: string]: { admissions: number; weeklyRate: number };
      };
    };
    timeSeriesData: {
      [seasonId: string]: {
        fullSeasonStartDate: string; // ISO Date
        fullSeasonEndDate: string; // ISO Date
        partitions: {
          "pre-forecast": TimeSeriesPartition;
          forecast: TimeSeriesPartition;
          "post-forecast": TimeSeriesPartition;
        };
      };
    };
  };
}

// Structure for a time-series partition
interface TimeSeriesPartition {
  startDate: string; // ISO Date
  endDate: string; // ISO Date
  data: {
    [stateNum: string]: {
      [referenceDate: string]: {
        // Keyed by target date
        groundTruth?: { admissions: number; weeklyRate: number };
        predictions?: {
          [modelName: string]: {
            [horizon: number]: {
              // ** Keyed by horizon**
              targetEndDate: string; // This should always be equal to referenceDate + horizon
              median: number;
              q25: number;
              q75: number;
              // ... all other quantile values
            };
          };
        };
      };
    };
  };
}
```

### B. `app_data_evaluations.json`

This file is fetched on the initial visit to the site. It is designed to be small and provide everything needed for the default **Forecasts page** view.

```TypeScript
// Shape of app_data_evaluations.json
interface AppDataEvaluations {
  // Raw scores, pre-structured for fast filtering in Single Model View charts
  scoresForCharts: {
    [metric: string]: {
      [model: string]: {
        [stateNum: string]: {
          [horizon: number]: {
            targetDate: string; // ISO Date
            referenceDate: string; // ISO Date
            score: number;
          }[]; // Pre-sorted array of scores
        };
      };
    };
  };
  // Pre-aggregated stats for Season Overview charts
  precalculated: {
    // For box plots: season -> metric -> model -> horizon -> BoxplotStats
    iqr: {
      [seasonId: string]: {
         [metric: string]: {
           [model: string]: {
             [horizon: number]: BoxplotStats } } } };

    // For the state map: season -> metric -> model -> state -> horizon -> { sum, count }
    stateMap_aggregates: {
       [seasonId: string]: {
         [metric: string]: {
           [model: string]: {
             [stateNum: string]: {
               [horizon: number]: {
                 sum: number; count: number } } } } } };

    // For the PI chart: season -> model -> horizon -> pi_level -> { sum, count }
    detailedCoverage_aggregates: {
       [seasonId: string]: {
         [model: string]: {
           [horizon: number]: {
             [pi_level: number]: {
               sum: number; count: number } } } } };
  };
}
```
