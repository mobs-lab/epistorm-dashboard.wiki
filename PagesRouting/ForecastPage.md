# Forecasts Page Documentation

## Overview

The Forecasts page (`/forecasts`) is a core page component of the Epistorm Dashboard, responsible for visualizing and analyzing flu-related hospitalization predictions from various models.

Child Components include [Forecast Components](ForecastComponents)
and [Nowcast Components](NowcastComponents)

## Component Structure

The page is structured as a client-side rendered component with the following main sections:

- Selected State & Nowcast Info Header
- Nowcast US-Map + Thermometer + Activity Level Information
- Nowcast Gauge (General Trend)
- Settings Panel
- Forecast Chart Header
- Forecast Graph (Weekly Hospitalization Forecast)

### Layout and Design

The component uses a [custom CSS Grid layout](ForecastPageCustomGrid) system with the following structure:
```
+------------------+-----------------+------------------+|
|             Nowcast Header         |                   |
+------------------+-----------------+                   |
| Nowcast Thermo   | Nowcast Gauge   |                   |
+------------------+-----------------+                   |
|          Forecast Header           |  Settings Panel   |
+------------------+-----------------+                   |
|           Forecast Chart           |                   |
+------------------+-----------------+------------------+|


```

### State Management

The component utilizes Redux for state management with the following slices:
- `groundTruthSlice`: Surveillance data
- `predictionsSlice`: Model predictions
- `locationSlice`: Geographic data
- `nowcastTrendsSlice`: Trend analysis
- `filterSlice`: User interface filters
- `stateThresholdsSlice`: Risk thresholds
- `historicalGroundTruthSlice`: Historical data

## Interfaces

The component uses several TypeScript interfaces (see [Data Interfaces](CustomDataInterface)) including:
- `DataPoint`: Ground truth data structure
- `PredictionDataPoint`: Model prediction structure
- `LocationData`: Geographic information
- `ModelPrediction`: Model output structure
- `SeasonOption`: Season selection options

## Related Components

- [[ForecastChart]]: Main visualization component
- [[SettingsPanel]]: User interface controls
- [[NowcastStateThermo]]: State-level risk visualization
- [[NowcastGauge]]: National risk visualization
- [[NowcastHeader]]: Contextual information
- [[ForecastChartHeader]]: Chart context and controls

## Usage

To use this component:

1. Ensure all required data files are present in the correct locations
2. Set up Redux store with required slices
3. Import and mount the component in your Next.js application

```tsx
import ForecastPage from './forecasts/page';

// Mount within your app
<ForecastPage />
```

## Development Notes

- Component uses Client-Side Rendering
- Requires proper setup of data pipeline for CSV files
- Depends on specific date-fns functionality for date handling

## See Also

- [Data Pipeline](DataPipeline)
- [Redux Based State Management](StateManagement)
