# Custom Data Interfaces

## Core Data Interfaces

### DataPoint

Represents an entry of surveillance (ground truth) data for a specific location and date.

```typescript
interface DataPoint {
  date: Date; // UTC date of the data point 
  stateNum: string; // State identifier (e.g., "06" for California)
  stateName: string; // Full state name
  admissions: number; // Number of hospital admissions
  weeklyRate: number; // Weekly admission rate per 100k population
}
```

**Notes:**

- United States as a whole is represented using "US" as `stateNum`
- Dates are converted from string to Date objects during data processing
- State numbers are maintained as strings for consistency
- Negative admission values (-1) indicate missing data
- Weekly rates are calculated using population data
- Raw data-slices contain state number and state's full name as strings
- Leap year issue in 2024 February is not automatically handled during conversion

### PredictionDataPoint

Represents a single forecast point with confidence intervals.

```typescript
interface PredictionDataPoint {
  referenceDate: Date; // Date when prediction was made
  targetEndDate: Date; // Date for which prediction is made
  stateNum: string; // State identifier
  confidence025: number; // 2.5th percentile
  confidence050: number; // 5th percentile
  confidence250: number; // 25th percentile
  confidence500: number; // Median
  confidence750: number; // 75th percentile
  confidence950: number; // 95th percentile
  confidence975: number; // 97.5th percentile
  confidence_low: number; // Lower bound
  confidence_high: number; // Upper bound
}
```

**Notes:**

- Supports multiple confidence interval levels
- Includes both reference and target dates
- Maintains consistent state identification
- Model information is stored outside of this shape (see ModelPrediction)

## Forecast Interfaces

### ModelPrediction

Aggregates prediction data for a specific model.

```typescript
interface ModelPrediction {
  modelName: string; // Name of the forecasting model
  predictionData: PredictionDataPoint[]; // Array of predictions
}
```

### NowcastTrend

Represents trend analysis for a specific location.

```typescript
interface NowcastTrend {
  location: string; // State identifier
  reference_date: Date; // Analysis date
  decrease: number; // Probability of decrease
  increase: number; // Probability of increase
  stable: number; // Probability of stability
}
```

### NowcastTrendByModel & NowcastTrendsCollection

Organizes nowcast data by model and collection.

```typescript
interface NowcastTrendByModel {
  modelName: string;
  data: NowcastTrend[];
}

interface NowcastTrendsCollection {
  allData: NowcastTrendByModel[];
}
```

### SeasonOption

Defines a flu season time period for filtering.

```typescript
interface SeasonOption {
  index: number; // Unique identifier
  displayString: string; // User-friendly season label
  timeValue: string; // Date range string
  startDate: Date; // Season start date
  endDate: Date; // Season end date
}
```

**Format Examples:**

- `displayString`: "2023-2024 (Ongoing)"
- `timeValue`: "2023-08-01/2024-05-18"

### StateThresholds

Defines risk level thresholds for each state.

```typescript
interface StateThresholds {
  location: string; // State identifier
  medium: number; // Medium risk threshold
  high: number; // High risk threshold
  veryHigh: number; // Very high risk threshold
}
```

## Geographic Data Interfaces

### LocationData

Manages geographic and demographic information for states/territories.

```typescript
interface LocationData {
  stateNum: string; // State numeric identifier
  state: string; // State abbreviation
  stateName: string; // Full state name
  population: number; // State population (used in nowcast threshold calculation)
}
```

**Use Cases:**

- Geographic data mapping
- Population-based rate calculations
- State selection functionality

## Historical Data Interface

### HistoricalDataEntry

Manages historical surveillance data snapshots.

```typescript
interface HistoricalDataEntry {
  associatedDate: Date; // Date of data snapshot
  historicalData: DataPoint[]; // Historical data points
}
```

**Notes:**

- Associated Date is used since for date X, its historical associated date should be X-1 week's

## Data Provider Interfaces

### LoadingStates

For DataProvider.ts to signal when each aspect of data is loaded.

```typescript
interface LoadingStates {
  groundTruth: boolean;
  predictions: boolean;
  locations: boolean;
  nowcastTrends: boolean;
  thresholds: boolean;
  historicalGroundTruth: boolean;
  seasonOptions: boolean;
  evaluationScores: boolean;
  evaluationDetailedCoverage: boolean;
}
```

### ProcessedDataWithDateRange

For data-slices provider to pass processed fetched data-slices into helper functions.

```typescript
interface ProcessedDataWithDateRange {
  data: DataPoint[];
  earliestDate: Date;
  latestDate: Date;
}
```

## Evaluation Interfaces

### EvaluationsScoreDataCollection

Container for scoring options data organized by model.

```typescript
interface EvaluationsScoreDataCollection {
  modelName: string;
  scoreMetric: string; // In our case, "WIS_Ratio" and "MAPE"
  scoreData: EvaluationsScoreData[];
}
```

### EvaluationsScoreData

Individual evaluation score data point.

```typescript
interface EvaluationsScoreData {
  referenceDate: Date;
  score: number; // For Coverage metric, this will be the average coverage (across all columns)
  location: string; // Using US state code
  horizon: number;
}
```

### CoverageScoreData

Detailed coverage score data with multiple confidence interval percentiles.

```typescript
interface CoverageScoreData {
  referenceDate: Date;
  location: string;
  horizon: number;
  coverage10: number;
  coverage20: number;
  coverage30: number;
  coverage40: number;
  coverage50: number;
  coverage60: number;
  coverage70: number;
  coverage80: number;
  coverage90: number;
  coverage95: number;
  coverage98: number;
}
```

### DetailedCoverageCollection

Stores detailed coverage data organized by model.

```typescript
interface DetailedCoverageCollection {
  modelName: string;
  coverageData: CoverageScoreData[];
}
```

## Season Overview Interfaces

### ~~EvaluationsSeasonOverviewSeasonOption~~

~~Season options used by Season Overview Page.~~
```typescript
// interface EvaluationsSeasonOverviewSeasonOption {
//   displayString: string;
//   startDate: Date;
//   endDate: Date;
// }
```

~~### AggregationPeriod~~

~~Aggregated format for Evals-Season-Overview-SettingsPanel to use.~~

```typescript
// interface AggregationPeriod {
//   id: string;
//   label: string;
//   startDate: Date;
//   endDate: Date;
//   isDynamic?: boolean; // Optional flag for dynamic periods
// }
```

**Updated**: Unified interface for dynamic Time Period options, logic & display.
```
interface DynamicSeasonOption {
  index: number,
  label: string,
  displayString: string,
  isDynamic: boolean,
  subDisplayValue: string,  // Display subtext next to the time period option
  startDate: Date;
  endDate: Date;
}
```


## Utility Functions

### isUTCDateEqual

Compares two dates for UTC equality.

```typescript
const isUTCDateEqual = (a: Date, b: Date): boolean => {
  return a.getUTCFullYear() === b.getUTCFullYear() && a.getUTCMonth() === b.getUTCMonth() && a.getUTCDate() === b.getUTCDate();
};
```

## Usage Examples

### Data Processing

```typescript
// Processing raw CSV data into typed structure
const processGroundTruth = (rawData: any[]): DataPoint[] => {
  return rawData.map((row) => ({
    date: parseISO(row.date),
    stateNum: row.location,
    stateName: row.location_name,
    admissions: +row.value,
    weeklyRate: +row.weekly_rate,
  }));
};
```

### Model Integration

```typescript
// Organizing prediction data by model
const organizePredictions = (rawPredictions: any[]): ModelPrediction[] => {
  return [
    {
      modelName: "MOBS-GLEAM_FLUH",
      predictionData: rawPredictions.map((row) => ({
        referenceDate: parseISO(row.reference_date),
        targetEndDate: parseISO(row.target_end_date),
        stateNum: row.location,
        confidence025: +row.quantile_0_025,
        confidence050: +row.quantile_0_05,
        confidence250: +row.quantile_0_25,
        confidence500: +row.quantile_0_5,
        confidence750: +row.quantile_0_75,
        confidence950: +row.quantile_0_95,
        confidence975: +row.quantile_0_975,
        confidence_low: +row.quantile_0_025,
        confidence_high: +row.quantile_0_975,
      })),
    },
  ];
};
```
