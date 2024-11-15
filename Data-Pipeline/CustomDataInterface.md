# Custom Data Interfaces

## Core Data Interfaces

### DataPoint
Represents an entry of surveillance (ground truth) data for a specific location and date.

```typescript
interface DataPoint {
    date: Date;          // UTC date of the data point (down to hour level)
    stateNum: string;    // State identifier (e.g., "06" for California)
    stateName: string;   // Full state name
    admissions: number;  // Number of hospital admissions
    weeklyRate: number;  // Weekly admission rate per 100k population
}
```

**Notes:**
- United States as a whole is represented using "US" as `stateNum`
- Dates are converted from string to Date objects during data processing, see [ForecastPage's data fetching responsibility](ForecastPage)
- State numbers are maintained as strings for consistency
- Negative admission values (-1) indicate missing data
- Weekly rates are calculated using population data

### PredictionDataPoint
Represents a single forecast point with confidence intervals.

```typescript
interface PredictionDataPoint {
    referenceDate: Date;   // Date when prediction was made
    targetEndDate: Date;   // Date for which prediction is made
    stateNum: string;      // State identifier
    confidence025: number; // 2.5th percentile
    confidence050: number; // 5th percentile
    confidence250: number; // 25th percentile
    confidence500: number; // Median
    confidence750: number; // 75th percentile
    confidence950: number; // 95th percentile
    confidence975: number; // 97.5th percentile
    confidence_low: number;  // Lower bound
    confidence_high: number; // Upper bound
}
```

**Note:**
- Supports multiple confidence interval levels
- Includes both reference and target dates
- Maintains consistent state identification
- Information on which model this prediction comes from stored outside of this shape. See below ⬇⬇

## Forecast Interfaces

### ModelPrediction
Aggregates prediction data for a specific model.

```typescript
interface ModelPrediction {
    modelName: string;                     // Name of the forecasting model
    predictionData: PredictionDataPoint[]; // Array of predictions
}
```

### NowcastTrend
Represents trend analysis for a specific location.

```typescript
interface NowcastTrend {
    location: string;      // State identifier
    reference_date: Date;  // Analysis date
    decrease: number;      // Probability of decrease
    increase: number;      // Probability of increase
    stable: number;        // Probability of stability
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
    index: number;         // Unique identifier
    displayString: string; // User-friendly season label
    timeValue: string;     // Date range string
    startDate: Date;       // Season start date
    endDate: Date;        // Season end date
}
```

**Format Examples:**
- `displayString`: "2023-2024 (Ongoing)"
- `timeValue`: "2023-08-01/2024-05-18"

### StateThresholds
Defines risk level thresholds for each state.

```typescript
interface StateThresholds {
    location: string;   // State identifier
    medium: number;     // Medium risk threshold
    high: number;       // High risk threshold
    veryHigh: number;  // Very high risk threshold
}
```
## Geographic Data Interfaces

### LocationData
Manages geographic and demographic information for states/territories.

```typescript
interface LocationData {
    stateNum: string;    // State numeric identifier
    state: string;       // State abbreviation
    stateName: string;   // Full state name
    population: number;  // State population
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
    associatedDate: Date;        // Date of data snapshot
    historicalData: DataPoint[]; // Historical data points
}
```

## Utility Functions


### isUTCDateEqual
Compares two dates for UTC equality.

```typescript
const isUTCDateEqual = (a: Date, b: Date): boolean => {
    return a.getUTCFullYear() === b.getUTCFullYear() && 
           a.getUTCMonth() === b.getUTCMonth() && 
           a.getUTCDate() === b.getUTCDate();
}
```

## Usage Examples

### Data Processing
```typescript
// Processing raw CSV data into typed structure
const processGroundTruth = (rawData: any[]): DataPoint[] => {
    return rawData.map(row => ({
        date: parseISO(row.date),
        stateNum: row.location,
        stateName: row.location_name,
        admissions: +row.value,
        weeklyRate: +row.weekly_rate
    }));
};
```

### Model Integration
```typescript
// Organizing prediction data by model
const organizePredictions = (rawPredictions: any[]): ModelPrediction => {
    return {
        modelName: "MOBS-GLEAM_FLUH",
        predictionData: rawPredictions.map(/* ... */)
    };
};
```

### Visualization Components
```typescript
// Using interfaces in components
interface ChartProps {
    data: DataPoint[];
    predictions: ModelPrediction[];
    thresholds: StateThresholds;
}
```

## Development Note

1. **Date Handling**
   - Always use UTC dates for consistency
   - Convert string dates using parseISO
   - Use isUTCDateEqual for comparisons

2. **State Identification**
   - Maintain state numbers as strings
   - Use consistent identification across interfaces
   - Include both codes and full names

3. **Numerical Data**
   - Convert string numbers using the + operator
   - Handle missing data with sentinel values
   - Validate numerical ranges

## Related Documentation

- [Data Processing Pipeline](DataPipeline)
- [State Management](StateManagement)
