To further optimize the initial loading time for [ForecastPage](ForecastPage) and [EvaluationsPage](EvaluationsPage), the final output JSON produced in `data_processing.py` is further split.

## Final output structure, `/public/data/` file hierarchy

```console
public/
└── data/
    ├── auxiliary/
    │   ├── locationsData.json
    │   ├── thresholdsData.json
    │   └── seasonMetadata.json
    ├── season-2021-2022/
    ├── season-2022-2023/
    ├── season-2023-2024/
    ├── current_season-2024-2025/ (Different name prefix for frontend to easily distinguish)
    │   ├── groundTruthData.json
    │   ├── predictionsData.json (all predictions data)
    │   ├── defaultDatePredictionsData.json (Redundantly stores pred data for that to-be-selected date ONLY)
    │   ├── nowcastTrendsData.json (nowcastTrendsData itself will be re-engineered to be season-keyed)
    │   └── evaluationsPrecalculatedData.json (contains `iqr`, `stateMap_aggregates`, and `detailedCoverage_aggregates`)
    │   └── evaluationsRawScoreData.json (contains corresponding season's evaluations `rawScores`)
    ├── dynamic-time-periods/ (only contains evaluations data)
    │   ├── last-2-weeks.json
    │   ├── last-4-weeks.json
    │   └── last-8-weeks.json (each contains iqr, stateMap_aggregates, and detailedCoverage_aggregates, no `rawScores`)
    └── historical-ground-truth-data/
        └── historical-ground-truth-data.json (contains all in one collection, lazy-loaded together when toggle is on)
```

## Current Page Rendering Order Flowchart

```mermaid.js
flowchart TD
    Start(["User Navigates to Site"]) --> Layout["Root Layout.tsx"]
    Layout --> ClientLayout["ClientLayout with Redux Provider"]
    ClientLayout --> DataProvider["DataProvider Component"]
    DataProvider --> FetchCore["Fetch app_data_core.json<br>~Large File with ALL seasons"] & FetchAux["Fetch app_data_auxiliary.json<br>Locations, Thresholds, Metadata"]
    FetchCore --> StoreCore["Store in Redux:<br>- Ground Truth ALL seasons<br>- Predictions ALL seasons<br>- Nowcast Trends"]
    FetchAux --> StoreAux["Store in Redux:<br>- Locations<br>- Thresholds<br>- Season Metadata"]
    StoreCore --> CheckRoute{"Route?"}
    StoreAux --> CheckRoute
    CheckRoute -- /forecasts --> ForecastPage@{ label: "ForecastPage<br>'use client'" }
    CheckRoute -- /evaluations --> EvalPage@{ label: "EvaluationsPage<br>'use client'" }
    ForecastPage --> ForecastRender["Render Components:<br>- NowcastThermo<br>- NowcastGauge<br>- ForecastChart<br>- SettingsPanel"] & LazyHist["Lazy Load Historical Data<br>via useHistoricalGroundTruthData"]
    LazyHist --> FetchHist["Fetch app_data_historical.json <br> Large File"]
    FetchHist --> ForecastChartRenderHist["Render Historical Data branch in <br> -Forecastchart"]
    EvalPage --> LazyEval["Lazy Load Evaluations<br>via useEvaluationsData"]
    LazyEval --> FetchEval["Fetch app_data_evaluations.json<br>~Large File"]
    FetchEval --> TabRender["Render Active Tab:<br>- Season Overview<br>- Single Model"]
    n1[" "] --> n2[" "]

    ForecastPage@{ shape: rect}
    EvalPage@{ shape: rect}
    n1@{ shape: anchor}
    n2@{ shape: anchor}
    style FetchCore fill:#ff9999
    style FetchAux fill:#ff9999
    style ForecastPage fill:#ffcc99
    style EvalPage fill:#ffcc99
    style FetchEval fill:#ff9999
    style FetchHist fill:#ff9999
```

## (TODO: update the strategy to not use SSR) Optimized Loading Strategy Flowchart

```mermaid
flowchart TD
    Start([User Navigates to Site]) --> RouteCheck{Initial Route?}
    
    RouteCheck -->|/forecasts| ForecastFlow[Forecast Page Flow]
    RouteCheck -->|/evaluations| EvalFlow[Evaluations Page Flow]
    
    %% Forecast Page Flow
    ForecastFlow --> FAux[Load Auxiliary Data<br/>~16KB]
    FAux --> FCritical[Load Current Season Critical Data<br/>- groundTruthData.json ~160KB<br/>- defaultDatePredictionsData.json ~200KB<br/>- nowcastTrendsData.json ~612KB]
    FCritical --> FInteractive[Page Interactive!<br/>~800KB total]
    FInteractive --> FBackground[Background Load:<br/>- Full predictionsData.json ~3.5MB<br/>- Previous seasons on demand]
    FBackground --> FLazy[User Actions:<br/>- Toggle Historical → Load historical data<br/>- Change date → Use cached or load on demand<br/>- Navigate to Evaluations → Check cache]
    
    %% Evaluations Page Flow  
    EvalFlow --> EAux{Auxiliary<br/>Cached?}
    EAux -->|No| ELoadAux[Load Auxiliary Data ~16KB]
    EAux -->|Yes| ESeasonOverview[Load Season Overview Data<br/>dynamic-time-periods/last-2-weeks.json ~500KB]
    ELoadAux --> ESeasonOverview
    ESeasonOverview --> EInteractive[Season Overview Tab Interactive!<br/>~500KB total]
    EInteractive --> EBackground[Background Load:<br/>- Other dynamic periods<br/>- Current season precalculated data]
    EBackground --> ETabSwitch{User Clicks<br/>Single Model Tab?}
    ETabSwitch -->|Yes| ELoadRaw[Load Raw Scores<br/>evaluationsRawScoreData.json ~Large]
    ETabSwitch -->|No| EStay[Stay on Season Overview]
    ELoadRaw --> ESingleModel[Single Model Tab Interactive]
    
    %% Shared Intelligence
    FLazy -.->|Navigate to /evaluations| SharedCache{Check What's<br/>Already Loaded}
    SharedCache -->|Auxiliary cached| ESeasonOverview
    SharedCache -->|Nothing cached| ELoadAux
    
    EStay -.->|Navigate to /forecasts| SharedCache2{Check What's<br/>Already Loaded}
    SharedCache2 -->|Auxiliary + current season cached| FInteractive
    SharedCache2 -->|Only auxiliary cached| FCritical
    SharedCache2 -->|Nothing cached| FAux
    
    style FInteractive fill:#90EE90
    style EInteractive fill:#90EE90
    style ESingleModel fill:#90EE90
    style SharedCache fill:#FFE4B5
    style SharedCache2 fill:#FFE4B5
```

## Loading Strategy by Page

### Forecast Page

**Initial Load (Critical Path)**:

- `auxiliary/*.json` - All auxiliary data
- `current_season-*/groundTruthData.json` - Current season surveillance
- `current_season-*/defaultDatePredictionsData.json` - Current season predictions associated with the default selected Date (latest Date with valid Predictions)
- `current_season-*/nowcastTrendsData.json` - Current season nowcast
  > 2024-2025 season data are together ~800KB, organized into above structure

**Deferred Loads**:

- `current_season-*/predictionsData.json` - Current season predictions
- Previous seasons - Loaded when user selects different season
- Historical ground truth - Loaded when user toggles historical mode

### Evaluations Page (Season Overview Tab Page)

**Initial Load (Critical Path)**:

- `auxiliary/*.json` - All auxiliary data (if not already cached)
- `dynamic-time-periods/last-2-weeks.json` - Most recent dynamic time period precalculated data

**Deferred Loads**:

- Dynamic time periods - Loaded in background
- Previous season evaluations - Loaded on season selection
- Raw scores for Single Model tab - Prefetched in background
