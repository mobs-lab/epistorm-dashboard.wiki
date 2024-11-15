# ForecastChart Component

ForecastChart (Weekly Hospital Admissions Forecast) is a D3.js-based visualization component for displaying hospital admissions forecasts. It renders both historical data and model predictions with interactive features and confidence intervals.

## Component Architecture

### State Management
```typescript
// Component State managed using UseState
interface ChartState {
    chartDimensions: {
        width: number;
        height: number;
    };
    initialDataLoaded: boolean;
    zoomLevel: number;
}

// Redux State Dependencies
interface ReduxState {
    groundTruthData: DataPoint[];
    predictionsData: ModelPrediction[];
    historicalGroundTruthData: HistoricalDataEntry[];
    filter: {
        userSelectedWeek: Date;
        USStateNum: string;
        forecastModel: string[];
        numOfWeeksAhead: number;
        dateStart: Date;
        dateEnd: Date;
        yAxisScale: string;
        confidenceInterval: string[];
        historicalDataMode: boolean;
    };
}
```

## Core Functions

### Margin Calculation
```typescript
function calculateMargins() {
    // Dynamically calculates chart margins based on zoom level
    const zoomFactor = Math.max(1, zoomLevel);
    return {
        marginTop: Math.max(20 + (zoomFactor * 12), height * 0.1),
        marginBottom: Math.max(20 + (zoomFactor * 25), height * 0.15),
        marginLeft: Math.max(20 + (zoomFactor * 25), width * 0.038),
        marginRight: Math.max(20 - (zoomFactor * 12), width * 0.02)
    };
}
```

### Data Processing Functions

#### Ground Truth Data Filtering
```typescript
function filterGroundTruthData(data: DataPoint[], state: string, dateRange: [Date, Date]) {
    // Filters data by state and date range
    return data
        .filter(d => d.stateNum === state)
        .filter(d => d.date >= dateRange[0] && d.date <= dateRange[1]);
}
```

#### Prediction Data Processing
```typescript
function processPredictionData(
    allPredictions: ModelPrediction[], 
    selectedModels: string[], 
    state: string, 
    selectedWeek: Date, 
    weeksAhead: number, 
    confidenceIntervals: string[]
) {
    /* Creates a structured object containing:
     * - Filtered predictions by model
     * - Confidence interval calculations
     * - Date-aligned predictions
     * Handles DST transitions with 2-hour buffer
     */
}
```

### Scale and Axis Creation
```typescript
function createScalesAndAxes(
    ground: DataPoint[], 
    predictions: {}, 
    chartWidth: number, 
    chartHeight: number, 
    yAxisScale: string
) {
    /* Creates and configures:
     * - Time-based X-axis with Saturday ticks
     * - Linear or logarithmic Y-axis
     * - Axis formatting and styling
     * - Dynamic tick generation
     */
}
```

### Y-Axis Tick Generation
```typescript
function generateYAxisTicks(minValue: number, maxValue: number, isLogScale: boolean): number[] {
    /* Generates appropriate tick values based on:
     * - Scale type (linear/log)
     * - Data range
     * - Desired tick count (8)
     * Includes special handling for both scale types
     */
}
```

### Rendering Functions

#### Ground Truth Data Rendering
```typescript
function renderGroundTruthData(
    svg: Selection<BaseType, unknown, HTMLElement, any>,
    data: DataPoint[],
    xScale: ScaleTime<number, number>,
    yScale: ScaleLinear<number, number> | ScaleLogarithmic<number, number>,
    marginLeft: number,
    marginTop: number
) {
    /* Renders:
     * - White line for ground truth data
     * - Data point circles
     * - Handles missing data points
     */
}
```

#### Historical Data Rendering
```typescript
function renderHistoricalData(
    svg: d3.Selection<SVGSVGElement, unknown, null, undefined>,
    historicalData: HistoricalDataEntry[],
    xScale: d3.ScaleTime<number, number>,
    yScale: d3.ScaleLinear<number, number> | d3.ScaleLogarithmic<number, number>,
    marginLeft: number,
    marginTop: number
) {
    /* Renders:
     * - Orange line for historical data
     * - Larger data point circles
     * - Filters by selected state
     * - Handles one-week offset for comparison
     */
}
```

#### Prediction Data Rendering
```typescript
function renderPredictionData(
    svg: d3.Selection<null, unknown, null, undefined>,
    predictionData: {},
    xScale: d3.ScaleTime<number, number>,
    yScale: d3.ScaleLinear<number, number>,
    marginLeft: number,
    marginTop: number,
    confidenceInterval: string[],
    isGroundTruthDataPlaceHolderOnly: boolean
) {
    /* Renders:
     * - Model prediction lines
     * - Confidence interval areas
     * - Data point indicators
     * - Handles multiple models
     * - Manages color and opacity
     */
}
```

### Interactive Features

#### Vertical Indicator
```typescript
function renderVerticalIndicator(
    svg: d3.Selection<SVGSVGElement, unknown, null, undefined>,
    xScale: d3.ScaleTime<number, number>,
    marginLeft: number,
    marginTop: number,
    height: number,
    marginBottom: number
) {
    /* Creates:
     * - Vertical line indicator
     * - Date tooltip
     * - Week number display
     */
}
```

#### Tooltip Management
```typescript
function updateCornerTooltip(
    data: DataPoint,
    groundTruthData: DataPoint[],
    predictionData: any,
    xScale: d3.ScaleTime<number, number>,
    chartWidth: number,
    marginLeft: number,
    marginTop: number,
    cornerTooltip: d3.Selection<SVGGElement, unknown, null, undefined>
) {
    /* Manages:
     * - Tooltip content generation
     * - Position calculation
     * - Model prediction display
     * - Confidence interval information
     */
}
```

## Effects and Lifecycle

### Dimension Management
```typescript
useEffect(() => {
    // Handles chart dimension updates
    // Manages window resize events
    // Updates zoom level detection
}, []);
```

### Chart Rendering
```typescript
useEffect(() => {
    /* Main rendering pipeline:
     * 1. Clear existing elements
     * 2. Calculate dimensions
     * 3. Process data
     * 4. Create scales
     * 5. Render components
     * 6. Setup interactions
     */
}, [chartDimensions, groundTruthData, /* other dependencies */]);
```

## Event Handling
```typescript
interface ChartEvents {
    handleMouseMove: (event: any) => void;
    handleClick: (event: any) => void;
    handleMouseDown: (event: any) => void;
    handleMouseUp: () => void;
    handleMouseOut: () => void;
}
```

## Performance Optimizations
- Efficient data filtering and processing
- Memoized calculations for scales and axes
- Optimized rendering pipeline
- Controlled component updates
- Smart event handling

## Styling Details
```css
/* Key Style Elements */
.ground-truth-path {
    stroke: white;
    stroke-width: 1.5;
}

.historical-ground-truth-path {
    stroke: #FFA500;
    stroke-width: 3;
}

.confidence-area {
    pointer-events: none;
}
```

## Note On Error Handling
- Data validation checks
- Date range validation
- Null data handling
- Empty dataset messaging
- Scale boundary checks


## Usage Example
```jsx
// Basic implementation
<div className="chart-container h-[500px]">
  <ForecastChart />
</div>

// With header and controls
<div className="flex flex-col">
  <ForecastChartHeader />
  <div className="chart-container h-[500px]">
    <ForecastChart />
  </div>
</div>
```

## Dependencies
```json
{
  "dependencies": {
    "d3": "^7.8.5",
    "date-fns": "^3.6.0",
    "@reduxjs/toolkit": "^2.2.3"
  }
}
```