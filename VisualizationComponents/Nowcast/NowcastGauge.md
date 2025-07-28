# NowcastGauge Component

## Overview

The NowcastGauge component is a semi-circular gauge visualization that displays trend forecasts for COVID-19/Flu hospital admissions. It provides an intuitive way to visualize trend directions (decrease, stable, increase) with corresponding probability distributions.

## Key Features

- Semi-circular gauge visualization
- Color-coded trend segments
- Interactive tooltips with detailed probability information
- Legend for trend categories
- Dynamic updates based on selected date and location
- Responsive design

## Props

```typescript
interface RiskLevelGaugeProps {
  riskLevel: string;
}
```

## State Management

Uses Redux state for:

- `nowcastTrends.allData`: Collection of trend data
- `filter.USStateNum`: Selected state
- `filter.userSelectedRiskLevelModel`: Selected model
- `filter.userSelectedWeek`: Selected date

## Components

### Main Components

1. `NowcastGauge`: Primary component
2. `LegendBoxes`: Supplementary component for trend category legend

### Color Scheme

- Decrease: `#478791`
- Stable: `#b9d6d6`
- Increase: `#eae78b`

## Key Functions

### Visualization

- `drawGauge`: Main function for rendering the gauge
- `getPageCoordinates`: Handles tooltip positioning
- Updates gauge segments based on probability distributions

### Data Handling

- Processes trend data for the selected state and date
- Formats dates for display
- Calculates probability distributions

## Usage Example

```jsx
import NowcastGauge from "./components/NowcastGauge";

function RiskDisplay() {
  return (
    <div className='gauge-container'>
      <NowcastGauge riskLevel='medium' />
    </div>
  );
}
```

## Styling

- Uses Tailwind CSS for layout and basic styling
- Custom colors for trend categories
- Responsive design with flex layout
- Tooltips styled with absolute positioning

## Interactive Features

1. Hover effects on gauge segments
2. Tooltips showing detailed probability information
3. Dynamic updates based on state/date selection

## Performance Considerations

- Uses React useRef for D3 manipulations
- Implements useCallback for optimized event handling
- Handles window resize events efficiently

## Known Limitations

- Requires specific data structure for trends
- Limited to three trend categories
- Single model display at a time
