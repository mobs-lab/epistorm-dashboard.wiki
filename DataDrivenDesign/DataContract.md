## Data Contract

## Optimized Final JSON format Data

### A. `app_data_core.json`

This file is fetched on the initial visit and contains everything needed for the **Forecasts page** and the **Single Model Evaluations** view.

```typescript
// Shape of app_data_core.json
interface AppDataCore {
  metadata: {
    // All season options, static and dynamic
    seasons: {
      fullRangeSeasons: SeasonOption[];
      dynamicTimePeriod: DynamicSeasonOption[]; // For Season Overview page ONLY
    }
    modelNames: string[];
    // Default start date for the "Ongoing" season, for filter initialization
    defaultSeasonTimeValue: string;
  };

  mainData: {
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
        /* full-prediction period dates boundary, using max/min across all models. */
        firstPredRefDate: string; // ISO Date string
        lastPredRefDate: string;
        lastPredTargetDate: string;
        // Redundantly store the important dates seen across all models, for some components to use
        // Models may vary in actual prediction output, so storing important dates for each model separately, for Evaluations components (especially Single-Model Page)
        [modelName: string]: {
          // Redundantly stored important dates for this specific model, may be different from the across-models dates
          firstPredRefDate?: string; // ISO Date string
          lastPredRefDate?: string; // ISO Date string
          lastPredTargetDate?: string; // ISO Date string

          partitions: {
            "pre-forecast": TimeSeriesPartition; //*See Below
            "full-forecast": TimeSeriesPartition;
            "forecast-tail": TimeSeriesPartition;
            "post-forecast": TimeSeriesPartition;
          };
        };
      };
    }
  };

  auxiliary-data:{
    // Locations and Thresholds are largely static, go see `CustomDataInterface.md` for the type definition.
      locations: LocationData[];
      thresholds: StateThresholds[];
  }
}; /* End of interface AppDataCore */

// *A partition contains all data for a specific period within a season
interface TimeSeriesPartition {
  // Keyed by State -> Reference Date -> Data
  [referenceDateISO: string]: {
    [stateNum: string]: {
      groundTruth?: { admissions: number; weeklyRate: number };
      // Predictions keyed by targetEndDate (equivalent to horizon) for both Forecast Chart & Single-Model components to use efficiently
      predictions?: {
        [targetEndDateISO: string]: {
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


```

### B. `app_data_evaluations.json`

```TypeScript
// Shape of app_data_evaluations.json
interface AppDataEvaluations {
  // Raw scores are no longer needed on the client, but could be added here if a new feature requires it.

  // NOTE: `seasonID` should contain options for both static and dynamic time periods.

  // Pre-aggregated stats for Season Overview charts
  precalculated: {
    // For box plots: seasonId -> metric -> model -> horizon -> BoxplotStats
    iqr: {
      // `seasonID` should include both static and dynamic seasons
      [seasonId: string]: {
         [metric: string]: {
           [model: string]: {
            // all possible horizon options are pre-calculated now, since calculation using stateAggregated data is fast
             [horizonKey: number]: BoxplotStats //*See Below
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
  }; // End of Pre-calculated score collection

  // Raw Evaluation Score for MAPE and WIS/Ratio keyed by targetEndDate
  rawScores: {
    // Keyed by seasonId -> metric -> model -> stateNum -> horizon -> array of scores
    [seasonId: string]: {
      [metric: string]: {  // "WIS_ratio" | "MAPE"
        [model: string]: {
          [stateNum: string]: {
            [horizon: number]: {
              referenceDate: string; // ISO date string
              targetEndDate: string; // ISO date string
              score: number;
            }
          }
        }
      }
    }
  }; // End of Raw Evaluation Score keyed by TargetEndDate

// *BoxplotStats interface, containing pre-calculated stats for keyed horizon
// One BoxPlotStats carry final to-be-rendered values averaged from pre-averaged state values.
interface BoxplotStats {
  q05: number;
  q25: number;
  median: number;
  q75: number;
  q95: number;
  min: number;
  max: number;
  mean: number;
  // Following two are carried along to validate the calculation of those above
  count: number; // Should normally be 52
  stateAverages: number[]; // List of all state-level averages used for IQR calculation, one for each state, calcualated using stateMap-aggregates
  }
}
```
