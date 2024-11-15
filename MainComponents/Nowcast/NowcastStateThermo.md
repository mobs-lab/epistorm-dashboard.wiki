# NowcastStateThermo Component

## Overview
The NowcastStateThermo component combines a state map visualization with a thermometer-style risk level indicator. It provides a comprehensive view of current and forecasted COVID-19/Flu activity levels for selected states.

## Key Features
- Interactive state map visualization
- Vertical thermometer risk level indicator
- Color-coded risk levels
- Dynamic tooltips with detailed information
- Comparison between current and previous week
- Legend for risk levels and time periods


## Components
### Main Components
1. `NowcastStateThermo`: Primary component
2. `ThermoLegendBoxes`: Risk level legend
3. `ThermoLegendArea`: Time period and risk level comparison
4. `LegendItem`: Individual legend entry

### Color Scheme
```typescript
const riskColors = ['#363b43', '#7cd8c9', '#2bafe2', '#435fce'];
const riskLevels = ['No Data', 'Low', 'Medium', 'High'];
```

## State Management
Uses Redux state for:
- `groundTruth.data`
- `predictions.data`
- `location.data`
- `stateThresholds.data`
- Various filter states

## Key Functions

### Map Visualization
- `drawMap`: Renders state map with risk level coloring
- `updateMapColor`: Updates map based on risk level changes

### Thermometer Visualization
- `drawThermometer`: Creates thermometer visualization
- `updateThermometer`: Updates based on new data
- `calculateLinePosition`: Determines indicator positions

### Data Processing
- `getFormattedDateRanges`: Formats date ranges for display
- `calculateRiskLevel`: Determines risk level based on thresholds

## Usage Example
```jsx
import NowcastStateThermo from './components/NowcastStateThermo';

function RiskDisplay() {
  return (
    <div className="thermo-container">
      <NowcastStateThermo />
    </div>
  );
}
```

## Interactive Features
1. Tooltips showing detailed risk information
2. Visual comparison between current and previous week
3. Dynamic updates based on state selection
4. Hover effects on risk level bands

## Styling
- Tailwind CSS for layout and responsive design
- Custom color scheme for risk levels
- Responsive SVG viewBox implementation
- Custom tooltip styling

## Data Requirements
### State Thresholds Format
```typescript
interface StateThresholds {
    location: string;
    medium: number;
    high: number;
    veryHigh: number;
}
```

### Prediction Data Format
```typescript
interface PredictionDataPoint {
    referenceDate: Date;
    targetEndDate: Date;
    stateNum: string;
    confidence500: number;
    // ... other confidence levels
}
```

## Performance Considerations
- Uses React useRef for D3 manipulations
- Implements ResizeObserver for responsive updates
- Optimizes tooltip rendering
- Efficient data filtering and processing

## Known Limitations
- Requires specific GeoJSON/TopoJSON data format
- Limited to US states visualization
- Single model display at a time
- Fixed risk level thresholds
