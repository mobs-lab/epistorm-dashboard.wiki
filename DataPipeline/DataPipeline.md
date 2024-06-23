# Data Pipeline

**_Update 2024-06-14: No longer need transform_archive.py, as historical data will be shifted to correct Saturdays as
surveillance dates._**

_~~Update 2024-06-07: Added another transform_archive.py that aims to transform historical data (<2023 October 11th)~~_


## Overview

The data pipeline for this project does not involve backend (for now).

The four teams and their synoptic models'
metadata are:

- [MOBS-GLEAM_FLUH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/MOBS-GLEAM_FLUH.yml)
- [CEPH-Rtrend_fluH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/CEPH-Rtrend_fluH.yaml)
- [MIGHTE-Nsemble](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/MIGHTE-Nsemble.yml)
- [NU_UCSD-GLEAM_AI_FLUH](https://github.com/cdcepi/FluSight-forecast-hub/blob/main/model-metadata/NU_UCSD-GLEAM_AI_FLUH.yml)

Of all these models, we are retrieving raw prediction data from [Source of Data](#source-of-data).

- This retrieval
  process is initiated by a custom GitHub Action Dispatcher
  called [Retrieval Scheduler.md](https://github.com/mobs-lab/epistorm-dashboard/blob/main/.github/workflows/retrieval-scheduler.yaml)
  on a schedule.
- The scheduler will delegate the task
  to [Data-Retrieval.md](https://github.com/mobs-lab/epistorm-dashboard/blob/main/.github/workflows/data-retrieval.yaml)
  to retrieve the
  prediction data from the source, after checking and making sure that origin and target location exist and are correct.
  Since we are using GitHub SubModule, this action also checks for submodule's update. If there is an update, it will
  pull the latest changes, and then check if new data (both surveillance and predictions) is available for all monitored
  models. If there is new data, it
  will download the data and put it in the correct location `${project-root}/public/data/unprocessed/*`. The
  surveillance data (ground truth data) will be downloaded to `${project-root}/public/data/ground-truth/*`. The
  auxiliary data, namely location data, is downloaded to `/public/data/*`. If any
  change
  were made, it will dispatch the task further. If no, then the process will end.
- The task is dispatched
  to [Data-Processing.md](https://github.com/mobs-lab/epistorm-dashboard/blob/main/.github/workflows/data-processing.yaml)
  to transform the raw data into csv files with proper
  format and needed headers. The processed files will be put in `${project-root}/public/data/processed/*`. It does so by
  utilizing
  a [Python Script that transforms](https://github.com/mobs-lab/epistorm-dashboard/blob/065cddd8f281d06bd8112f790c42bf2a2647c286/transform_data.py)
  the
  raw data into csv files with proper format and needed headers. This script is called "transform_data.py".

After transformation, the process is done, and will be reinitiated again when the scheduler runs at next scheduled time.

### Source of Data:

[CDC FluSight-forecast-hub GitHub Repository](https://github.com/cdcepi/FluSight-forecast-hub/tree/main)

Location and template names of models' prediction data: `FluSight-forecast-hub/model-output/${Model_Name}/${YYYY-MM-DD-Model_Name}.csv`

Location and name of surveillance data (ground truth data): `FluSight-forecast-hub/target-data/target-hospital-admissions.csv`

Location and name of auxiliary data: `FluSight-forecast-hub/auxiliary-data/locations.csv`