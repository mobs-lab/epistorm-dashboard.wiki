## Below are preview of shapes of raw data, containing header row and a few lines below them. So won't likely see all possible values in this doc.

## Ground Truth (Surveillance) Raw Data Shape

From `/public/data/ground-truth/compare/target-hospital-admissions.csv`

```csv
"date","location","location_name","value","weekly_rate"
2023-11-25,"04","Arizona",209,2.8124118598197
2025-06-14,"04","Arizona",17,0.22876077328677
2024-06-29,"11","District of Columbia",2,0.294562956940787
2022-10-29,"27","Minnesota",37,0.644833532737937
2024-09-21,"34","New Jersey",27,0.29060878342445
2024-11-09,"34","New Jersey",30,0.322898648249389
```

## Predictions Raw Data Shape

From a file of path `/public/data/unprocessed/{model_name}/*.csv`

```csv
reference_date,target,horizon,target_end_date,location,output_type,output_type_id,value
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.01,11.0
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.025,13.0
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.05,15.0
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.1,18.0
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.15,21.0
2025-05-24,wk inc flu hosp,-1,2025-05-17,01,quantile,0.2,22.0
```

## Prediction Archive Raw Data Shape

From `/public/data/archive/{some_model_name}/*.csv`

```csv
forecast_date,target,target_end_date,quantile,type,location,value
2023-05-15,1 wk ahead inc flu hosp,2023-05-20,,point,US,811.7
2023-05-15,1 wk ahead inc flu hosp,2023-05-20,0.01,quantile,US,146.0
2023-05-15,1 wk ahead inc flu hosp,2023-05-20,0.025,quantile,US,214.2
2023-05-15,1 wk ahead inc flu hosp,2023-05-20,0.05,quantile,US,275.1
2023-05-15,1 wk ahead inc flu hosp,2023-05-20,0.1,quantile,US,365.1
```

## Location Raw Data Shape

From `/public/data/locations.csv`

```csv
abbreviation,location,location_name,population,,count_rate1,count_rate2,count_rate2p5,count_rate3,count_rate4,count_rate5
US,US,United States,332200066,,3322,6644,8305,9966,13288,16610
AL,01,Alabama,5063778,,51,101,127,152,203,253
AK,02,Alaska,711426,,7,14,18,21,28,36
AZ,04,Arizona,7341018,,73,147,184,220,294,367
AR,05,Arkansas,3041878,,30,61,76,91,122,152
CA,06,California,38886551,,389,778,972,1167,1555,1944
CO,08,Colorado,5803748,,58,116,145,174,232,290
CT,09,Connecticut,3621089,,36,72,91,109,145,181
DE,10,Delaware,1014872,,10,20,25,30,41,51
```

## Thresholds Raw Data Shape

From `/public/data/thresholds.csv`

```csv
Location,Epidemic,Medium,High,Very High
US,1.439234008563087,2.1780811860523666,7.2162702265979215,12.253325432197263
01,1.6669611438958847,1.5833154108174934,7.712734434915341,15.528873134665044
02,1.2223173950557324,1.2057819102106069,9.552024919921848,23.84346394434986
04,2.445620317665478,3.864682339318034,12.899222513266931,21.97475052381178
05,2.527054799237199,4.079638843686591,13.270544674324134,22.351491375932017
06,0.6372093054599648,1.0974490200985259,6.731178041239078,15.00551427323028
08,0.7748175927989669,2.6078969113662533,5.456536337104661,7.561907326203034
09,1.4827546086828538,2.527119041912585,9.021282039039148,15.831850000341621
10,0.690376765715356,1.7052444791464798,5.955512790887969,10.350926011354717
```

## Historical Ground Truth Raw Data Shape

```csv
date,location,location_name,value,weekly_rate
2023-09-23,02,Alaska,5,0.7028137852707098
2023-09-23,01,Alabama,11,0.21722911233470346
2023-09-23,05,Arkansas,6,0.1972465693890419
2023-09-23,04,Arizona,9,0.12259880032987251
2023-09-23,06,California,51,0.13115074155072276
2023-09-23,08,Colorado,8,0.13784196005753524
2023-09-23,09,Connecticut,16,0.44185602728902823
2023-09-23,11,District of Columbia,1,0.14957162686067105
```

## Evaluations-MAPE Raw Data Shape

From `/public/data/evaluations-score/MAPE.csv`

```csv
Model,Location,MAPE,horizon,reference_date
Stevens-GBR,01,0.2853531172751687,1.0,2024-02-17
FluSight-ensemble,01,0.2863942595571296,0.0,2023-04-01
FluSight-ensemble,02,1.79082848397498,0.0,2023-04-01
FluSight-ensemble,04,0.4782608695652174,0.0,2023-04-01
FluSight-ensemble,05,0.2222222222222222,0.0,2023-04-01
FluSight-ensemble,06,0.2024161280515276,0.0,2023-04-01
```

## Evaluations-WIS/Ratio Raw Data Shape

From `/public/data/evaluations-score/WIS_ratio.csv`

```csv
Model,location,horizon,reference_date,target_end_date,wis,baseline,wis_baseline,wis_ratio
MIGHTE-Nsemble,15,-1.0,2024-03-30,2024-03-23,3.5951189205357617,FluSight-baseline,0.0,inf
MIGHTE-Nsemble,55,3.0,2023-10-28,2023-11-18,6.685853134592734,FluSight-baseline,7.189586904325564,0.9299356449214402
CU-ensemble,15,1.0,2023-12-16,2023-12-23,1.6641930434782612,FluSight-baseline,1.3177762720453294,1.2628798065207654
UVAFluX-Ensemble,41,2.0,2024-12-21,2025-01-04,157.10913043478263,FluSight-baseline,280.83,0.5594456804286673
Gatech-ensemble_prob,02,1.0,2024-11-23,2024-11-30,3.5900000000000003,FluSight-baseline,1.5621739130434786,2.2980795992207064
```

## Evaluations-Coverage Raw Data Shape

From `/public/data/evaluations-score/coverage.csv`

```csv
10_cov,20_cov,30_cov,40_cov,50_cov,60_cov,70_cov,80_cov,90_cov,95_cov,98_cov,horizon,Model,reference_date,location
0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,SigSci-TSENS,2024-12-21,19
0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,-1.0,MIGHTE-Nsemble,2024-03-30,15
1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,3.0,MIGHTE-Nsemble,2023-10-28,55
0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,CU-ensemble,2023-12-16,15
0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,2.0,UVAFluX-Ensemble,2024-12-21,41
0.0,0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,cfa-flumech,2023-11-25,41
0.0,0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,Gatech-ensemble_prob,2024-11-23,02
0.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,FluSight-ensemble,2024-02-10,08
0.0,0.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,3.0,UGA_flucast-Scenariocast,2025-01-11,05
1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,-1.0,UVAFluX-Ensemble,2025-02-01,56
0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,2.0,LUcompUncertLab-chimera,2023-10-14,US
0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,1.0,1.0,1.0,0.0,FluSight-ensemble,2024-01-20,31
```
