## About Data

This project visualizes influenza hospitalization forecasts from a consortium of modeling teams. The data is sourced from two primary public repositories, which are integrated into this project as Git Submodules.

### Data Sources

1.  **[CDC FluSight Forecast Hub](https://github.com/cdcepi/FluSight-forecast-hub/tree/main):** Provides raw forecast data from all models (`model-output`), as well as the official surveillance (ground truth) data (`target-data`).
2.  **[Epistorm Evaluations](https://github.com/epistorm/epistorm-evaluations):** Provides pre-calculated evaluation scores (WIS, MAPE, Coverage) for the forecasts.

The metadata for the primary models can be found here:

- [MOBS-GLEAM_FLUH](...)
- [CEPH-Rtrend_fluH](...)
- [MIGHTE-Nsemble](...)
- [NU_UCSD-GLEAM_AI_FLUH](...)
- [Flusight-ensemble](...)
- ...

### The Data Pipeline

The entire process of retrieving, cleaning, transforming, and preparing the data for visualization is automated. For a detailed, step-by-step explanation of the entire workflow, from data retrieval to final deployment, please see the **[Data Pipeline Architecture Documentation](DataPipeline.md)**.

The pipeline culminates in two key outputs:

1.  **A master Python script** that handles all data transformation logic. See a summary of its responsibilities here: [Data Processing Script Overview](DataProcessing.md).
2.  **Optimized JSON files** that are consumed by the frontend. The structure of this data serves as a contract for the application, defined here: [Custom Data Interfaces](CustomDataInterface.md).
