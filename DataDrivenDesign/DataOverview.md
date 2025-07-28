> [!WARNING]
> Project undergoing migration to Google Cloud Platform, content subject to frequent change

## About Data

The four teams and their synoptic models' metadata are:
- [MOBS-GLEAM_FLUH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/MOBS-GLEAM_FLUH.yml)
- [CEPH-Rtrend_fluH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/CEPH-Rtrend_fluH.yaml)
- [MIGHTE-Nsemble](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/MIGHTE-Nsemble.yml)
- [NU_UCSD-GLEAM_AI_FLUH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/NU_UCSD-GLEAM_AI_FLUH.yml)
- [Flusight-ensemble](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/FluSight-ensemble.yml)

Of all these models, we are retrieving raw prediction data from their respective source.

### Source of Data:

[CDC FluSight-forecast-hub GitHub Repository](https://github.com/cdcepi/FluSight-forecast-hub/tree/main)

Location and template names of models' prediction
data: `FluSight-forecast-hub/model-output/${Model_Name}/${YYYY-MM-DD-Model_Name}.csv`

Location and name of surveillance data (ground truth
data): `FluSight-forecast-hub/target-data/target-hospital-admissions.csv`

Location and name of auxiliary data: `FluSight-forecast-hub/auxiliary-data/locations.csv`

#### FluSight-forecast-hub

Using the power of [Git Submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules), the data source is recursively contained within this project to allow easier syncing of data and better integration with GitHub CI/CD.

What's inside:

```bash
.
├── auxiliary-data
├── hub-config
├── model-metadata
├── model-output
├── target-data
├── LICENSE
└── README.md
```

`model-output` contains the csv files of multiple prediction models' forecasts.

`target-data` contains the csv files of ground truth values, or surveillance data.

`auxiliary-data` is used for location data and other kinds of helpful non-essential data.

> [!IMPORTANT]
> When developing locally, follow this workflow below to make sure that submodule is up-to-date.  
```bash
cd epistorm-dashboard
git checkout main && git pull # Make sure you are in the main branch
git submodule update && git submodule update --remote # Update submodule tracking
git submodule foreach git pull origin main # Pull latest changes for submodule

# After some changes...
git add .
git commit -m "message"
git push
```

## Data Fetching

See []()

## Data Preparation

See [how a Python data processing module prepares, pre-processes](/DataProcessing) the above data;

And passes them on to [the frontend state management (Redux)](/StateManagement).