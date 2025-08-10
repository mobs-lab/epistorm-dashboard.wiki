## Graph of how Forecast Seasons works, and what each season is partitioned into, for visualization components

![Diagram of timeline, important dates and season parsing](assets/dateTimeDocAio.png)

## Forecast Seasons & Technical Implementation Detail

### Premise:

- We are using the combined entirety of surveillance/ground-truth data and all models' predictions data.
- All date objects ultimately come from either `date` (in ground-truth data), `referenceDate` or `targetEndDate` (in prediction data), or similar in other data domain.

### In the entire dataset:

`earliestDate` and `latestDate` mark the very first (chronologically oldest) and the last (newest) date that is present, no matter which column in the raw data it is from, which brings us to:

> **_Date Metadata Task 1:_**  
> Data Processing module first combines the dataset, get these two dates, then check for any missing Saturday within the `surveillance` data part; if any, create `placeholder ground truth data point` (which contains `-1` as admisison value as a placeholder flag) for that date and insert it back in, to fix the dataset.

Afterwards, we can use the fixed dataset and start parsing them into...

### Seasons:

Each Forecast Season starts on `Year 202X August 1st` (`SeasonStartDate`) and end on `Year 202Y July 31st` (`SeasonEndDate`). Each will be transformed into `SeasonOption` for both Forecast & Evaluation components.
Within each season (Between `SeasonStartDate` and `SeasonEndDate`):

- `firstPredRefDate`: first Saturday where any model has produced any prediction. Meaning that entry's `referenceDate` is the earliest presence in prediction data.

- `firstPredTargetDate`: first Saturday where any model's prediction targets. Meaning that entry's `targetEndDate` is the earliest presence in prediction data. **In our Project, this is not needed, as it will always be after `firstPredRefDate`, since we ignore `horizon<0` data.**

- `lastPredRefDate`: last Saturday where any model has produced any prediction. meaning that entry's `referenceDate` is the latest presence in predictions data.

- `lastPredTargetDate`: last Saturday where any model's prediction targets. Meaning that entry's `targetEndDate` is the latest one in the prediction. NOTE: This is usually `lastPredRefDate` + 3 (horizon) \* 7 (days).

- Also, between `lastPredRefDate` and `lastPredTargetDate`, are usually 2 more weeks where `horizon` 1 and 2 prediction forecast usually targets.

> **Optimizations**
> We can partition all data into four groups:

1. `pre-forecast`: From `SeasonStartDate` to `firstPredRefDate`, with no `prediction` data, only `ground-truth` data
2. `full-forecast`: From `firstPredRefDate` to `lastPredRefDate`, containing dates that have outgoing predictions
3. `forecast-tail`: A small special grouping containing just the three special dates (if they are ever present):
   - `lastPredRefDate + 1 (horizon) * 7 (days)`
   - `lastPredRefDate + 2 (horizon) * 7 (days)`
   - `lastPredTargetDate`, also `lastPredRefDate + 3 (horizon) * 7 (days)`
4. `post-forecast`: From `lastPredTargetDate` to `SeasonEndDate`.

Then:

- In Forecast Page's [`Weekly Hospitalization Forecast Chart`](ForecastChart), since user can freely select dates, a smart selector (that handles on-the-fly partition-checking and calculation and retrieving correct portion) handles selecting this new-partitioned data.

- In Evaluations Single-Model Page's [SingleModelHorizonPlot](SingleModelHorizonPlot), since the rendered dates are actually using `targetEndDate`, a new smart selector uses `full-forecast` and `forecas-tail` dynamically by incorporating `horizon` selected by users.

- In Evaluations Single-Model Page's [SingleModelScoreLineChart](SingleModelScoreLineChart), same as above.

**IMPORTANT**: Every season's `full-forecast` plus `forecast-tail` are portions called "valid Evaluations period", and these ranges are what is used by Single-Model page's line chart component, and in season overview page. The dynamic ones are also sub-sets of these ranges, but they must be stored redundantly in main data JSON & evaluation data JSON.
> **_Date Metadata Task 2:_**  
> Data Processing module parses through the entirety of combined dataset, this time cutting them into seasons using the convention. Within each season, iterate through the data to find these important dates, and store them according to grouping.

There are static seasons:

- Partial 2021-2022
- 2022-2023
- 2023-2024
- 2024-2025 (Ongoing as of July 28th 2025)

These are used by [Forecast Page](ForecastPage) and [EvaluationsPage](EvaluationsPage)

And Dynamic Seasons, that requires knowing `latestDate` first (which it should)

- Last 8 Weeks 
- Last 4 Weeks
- Last 2 Weeks

> **_Date Metadata Task 3:_**  
> At the same time of season parsing, in the latest season it found, it should also (left-bounded, meaning never go over the current season to back-traverse to previous season) use the `full-forecast` and `forecast-tail` portion to establish & save information on these `last XXX weeks` options, and put them in the data as well.
