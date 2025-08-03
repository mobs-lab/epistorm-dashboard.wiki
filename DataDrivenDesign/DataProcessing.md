# Data Processing

# Note: WIP doc containing migration plan rn, will change to actual name later

# Data Processing Architecture

## 1. Executive Summary

This document outlines the architectural refactor for the application's data pipeline. The new architecture shifts all heavy computation to a build-time pre-processing step. A master Python script (`main_preprocess.py`) ingests all raw data sources and produces a set of highly optimized, structured JSON files, which are consumed by the frontend.

---

## 2. The Master Pre-processing Script (`main_preprocess.py`)

This Python script is the single source of truth for all data transformation.

### Responsibilities:

1.  **Ingest:** Reads all raw CSV files (locations, thresholds, ground truth, historical truth, all model predictions, all evaluation scores).
2.  **Clean:** Handles missing values, converts data types (especially dates), and standardizes column names.
3.  **"Fix" Ground Truth:** Identifies the full time-series range and inserts placeholder data points for any missing Saturdays in the surveillance data.
4.  **Generate Metadata:** Creates a definitive list of all season options, including static seasons (e.g., "2023-2024") and dynamic, rolling periods (e.g., "Last 4 Weeks").
5.  **Partition:** For each season, partitions the time-series data into `pre-forecast`, `full-forecast`, `forecast-tail`, and `post-forecast` periods based on the presence of prediction data, as defined in [AboutDateTime](AboutDateTime).
6.  **Pre-aggregate:** Calculates all necessary statistics for the evaluation components (`sum` and `count` for averages, full `BoxplotStats` for quantiles).
7.  **Output:** Writes two final, optimized JSON files: `app_data_core.json` and `app_data_evaluations.json` to the `/public/data/` directory.

---

## 3. The Optimized JSON Data Structure

### A. `app_data_core.json`

This file is fetched on the initial visit and contains everything needed for the **Forecasts page** and the **Single Model Evaluations** view.

```typescript
// Shape of app_data_core.json
interface AppDataCore {
  metadata: {
    // All season options, static and dynamic
    seasons: SeasonOption[];
    modelNames: string[];
    // Default start date for the "Ongoing" season, for filter initialization
    defaultSeasonTimeValue: string;
  };
  mainData: {
    // Locations and Thresholds are largely static, go see `CustomDataInterface.md` for the type definition.
    locations: LocationData[];
    thresholds: StateThresholds[];

    nowcastTrends: {
      // Keyed for fast lookup: [modelName][isoDate][stateNum]
      [modelName: string]: {
        [isoDate: string]: {
          [stateNum: string]: { decrease: number; increase: number; stable: number };
        };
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
        // Critical dates for this specific season
        firstPredRefDate?: string; // ISO Date string
        lastPredRefDate?: string; // ISO Date string
        lastPredTargetDate?: string; // ISO Date string

        partitions: {
          "pre-forecast": TimeSeriesPartition;
          "full-forecast": TimeSeriesPartition;
          "forecast-tail": TimeSeriesPartition;
          "post-forecast": TimeSeriesPartition;
        };
      };
    };
  };
}

// A partition contains all data for a specific period within a season
interface TimeSeriesPartition {
  // Keyed by State -> Reference Date -> Data
  [stateNum: string]: {
    [referenceDateISO: string]: {
      groundTruth?: { admissions: number; weeklyRate: number };
      // Predictions keyed by targetEndDate (equivalent to horizon) for both Forecast Chart & Single-Model components to use efficiently
      predictions?: {
        [targetEndDateISO: string]: {
          [modelName: string]: {
            horizon: number;
            median: number; // confidence500
            q25: number; // confidence250
            q75: number; // confidence750
            q05: number; // confidence050
            q95: number; // confidence950
          };
        };
      };
    };
  };
}
```

### B. `app_data_evaluations.json`

```TypeScript
// Shape of app_data_evaluations.json
interface AppDataEvaluations {
  // Raw scores are no longer needed on the client, but could be added here if a new feature requires it.

  // Pre-aggregated stats for Season Overview charts
  precalculated: {
    // For box plots: seasonId -> metric -> model -> horizon -> BoxplotStats
    iqr: {
      [seasonId: string]: {
         [metric: string]: {
           [model: string]: {
             [horizon: number]: BoxplotStats
           }
         }
      }
    };

    // For the state map: seasonId -> metric -> model -> stateNum -> horizon -> { sum, count }
    stateMap_aggregates: {
       [seasonId: string]: {
         [metric: string]: {
           [model: string]: {
             [stateNum: string]: {
               [horizon: number]: { sum: number; count: number }
             }
           }
         }
       }
    };

    // For the PI chart: seasonId -> model -> horizon -> pi_level -> { sum, count }
    detailedCoverage_aggregates: {
       [seasonId:string]: {
         [model: string]: {
           [horizon: number]: {
             [pi_level: number]: { sum: number; count: number }
           }
         }
       }
    };
  };
}
```
