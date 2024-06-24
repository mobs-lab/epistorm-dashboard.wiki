## Quick Start Guide

### Project Layout

[//]: # (![root-structure.png]&#40;/assets/root-structure.png&#41;)

```text
.
├── FluSight-forecast-hub
├── node_modules
├── public
├── src
├── README.md
├── next-env.d.ts
├── package-lock.json
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── transform_data.py
└── tsconfig.json
```

_This is generated using `tree -L 1 --dirsfirst --sort=name` command in the root directory of the project._

From Top to Bottom:

- #### FluSight-forecast-hub

```text
.
├── auxiliary-data
├── hub-config
├── model-metadata
├── model-output
├── target-data
├── LICENSE
└── README.md
```

`FluSight-forecast-hub`: [Git Submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for CDC's FluSight
Forecast Hub, where surveillance data and prediction data are
stored.

`model-output` contains the csv files of multiple prediction models' forecasts.

`target-data` contains the csv files of ground truth values, or surveillance data.

`auxiliary-data` is used for US state-number mapping and other auxiliary information.

When developing locally, follow this workflow to make sure that submodule is up-to-date:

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

GitHub Actions are used to retrieve raw data from this submodule, then transform them, then put into `public`
folder. See [DataPipeline.md](Data-Pipeline%2FDataPipeline.md) for more information.

- #### node_modules

`node_modules`: Stores actual Node.js dependencies.

- #### public

```text
.
├── data
│   ├── ground-truth
│   │   └── target-hospital-admissions.csv
│   ├── processed
│   │   ├── CEPH-Rtrend_fluH
│   │   ├── MIGHTE-Nsemble
│   │   ├── MOBS-GLEAM_FLUH
│   │   └── NU_UCSD-GLEAM_AI_FLUH
│   ├── unprocessed
│   │   ├── CEPH-Rtrend_fluH
│   │   ├── MIGHTE-Nsemble
│   │   ├── MOBS-GLEAM_FLUH
│   │   └── NU_UCSD-GLEAM_AI_FLUH
│   └── locations.csv
├── Routes.png
├── about.md
├── gz_2010_us_040_00_20m.json
├── gz_2010_us_040_00_5m.json
└── placeholder_logo.png
```

`public` folder stores all static assets that the website needs.

`data/ground-truth`: `target-hospital-admissions.csv` contains ground truth data (surveillance data) that shows actual
infection cases for given pathogen in given dates.

`data/processed`: This folder stores multiple model's forecasts in CSV format, each model in a separate file, with
unneeded information filtered out by [`transform_data.py`](TransformDataScript)

`data/unprocessed`: Stores multiple model's forecasts in CSV format, before transformation and handling.

`locations.csv`: The file with the mapping and listing of all US state code, abbreviation and full name.

Locations, the shapes of surveillance data and prediction data are parsed by frontend and adhere to custom Interfaces
located at [`/src/app/Interfaces/forecast-interfaces.tsx`](CustomDataInterface).

- #### src/app

```text
.
└── app
    ├── CSS
    │   ├── globals.css
    │   └── material-tailwind-wrapper.tsx
    ├── Components
    │   ├── dashboard
    │   ├── Footer.tsx
    │   ├── Header.tsx
    │   ├── HomePageWelcome.tsx
    │   └── InfoPage.tsx
    ├── Interfaces
    │   └── forecast-interfaces.tsx
    ├── background
    │   ├── layout.tsx
    │   └── page.tsx
    ├── contact
    │   ├── layout.tsx
    │   └── page.tsx
    ├── evaluations
    │   ├── layout.tsx
    │   └── page.tsx
    ├── forecasts
    │   ├── layout.tsx
    │   └── page.tsx
    ├── store
    │   ├── filterSlice.ts
    │   ├── groundTruthSlice.ts
    │   ├── hooks.ts
    │   ├── index.ts
    │   ├── locationSlice.ts
    │   └── predictionsSlice.ts
    ├── layout.tsx
    ├── loading.tsx
    ├── not-found.tsx
    └── page.tsx
```

_Note: The project is using Next.js's new App Router instead of their previous page router.
See [Next.js App Router Documentation](https://nextjs.org/docs/app) for more information._

In `/src/app` folder are all the components, the layouts (see Next.js Layout), the custom styling, the custom
interfaces, Redux Store and the pages.

`/Component` stores all the React components, including both static and dynamic components. All components
use `use client` in this project since data are attached to bundled website during build.

`/Interfaces` stores all the custom interfaces used in the project. These interfaces are used to type-check the data
that are being passed around the components.

`/background`, `/contact`, `/evaluations`, `/forecasts` are the folders that contain the layout and page components for
each page of the website.

`/store` contains the Redux store, which is used to manage the state of the application. The store is divided into
slices, each slice is responsible for managing a specific part of the state.

`/layout.tsx` is the layout component that wraps around all the pages. It contains the header and footer components.

`/loading.tsx` is the loading component that is displayed when the website is loading.

`/not-found.tsx` is the 404 page that is displayed when the user navigates to a page that does not exist.

`/page.tsx` is the main page component that is used to render the pages.

- #### Project Configuration Files

`next-env.d.ts`: TypeScript declaration file for Next.js.

`package-lock.json`: Lock file for Node.js dependencies, generated by npm.

`package.json`: Node.js project configuration file, contains the list of declared dependencies and scripts to run, build
or test the project.

`postcss.config.js`: Tailwind CSS is added into postcss configurations as a plugin.

`tailwind.config.js`: Tailwind CSS configuration file. Configured according
to [Tailwind CSS with Next.js](https://tailwindcss.com/docs/guides/nextjs). In here, we are declaring what file to scan
for Tailwind CSS classes, using regex. Theme, extension, and other plugins or other configurations should be declared
here.

`transform_data.py`: Python script to transform raw data from FluSight Forecast Hub into a format that can be used by
project's data visualization component [(`ForecastChart.tsx`)](ForecastChart) after being imported into it
by [`src/app/forecasts/page.tsx`](ForecastsPage)

`tsconfig.json`: TypeScript configuration file for the project.