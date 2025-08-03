# epistorm-dashboard

## Deployment

### Google Cloud Platform w/ Dedicated Domain

[Epistorm Dashboard Deployed on Google Cloud](https://fluforecast.epistorm.org)
(DNS Managed on [Google Cloud](https://console.cloud.google.com))

## Project Overview

Web-based Data Visualization platform built on:

- [Next.js](https://nextjs.org/) for framework, routing and CSR (Client-Side Rendering)
- [D3.js](https://d3js.org) for visualization
- [Tailwind](https://tailwindcss.com/) and [material-tailwind](https://material-tailwind.com) for Styling
- [TypeScript](https://typescriptlang.org)
- [Redux Toolkit](https://redux-toolkit.js.org/) for state management
- [GitHub Actions](https://github.com/features/actions) for CI/CD and data pipeline

## Getting Started:

### Requirements:

- [Node.js (npm) version 20+](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### Run Locally:

1. Install latest version of [Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

2. Clone the repository to your local machine:

`git clone https://github.com/mobs-lab/epistorm-dashboard.git`

_**Note**: Run command with `--recurse-submodules` to force obtain newest data_

3. Go to project root directory and install the dependencies:

`cd epistorm-dashboard`

`npm install`

4. Start the development server:

`npm run dev`

Then go to [http://localhost:3000](http://localhost:3000) in your browser.

_5. Or, access the site, in production mode, after building the project:_

`npm run build && npm run start`


> [!IMPORTANT]
> When developing locally, you can keep your submodules up-to-date to ensure you are working with the latest data.
>
> ```bash
> # From the project root (epistorm-dashboard)
> git checkout main && git pull
> git submodule update
> git submodule update --remote
> git submodule foreach git pull origin main
> ```

**Then, please read [Project Structure](Project-Structure) for quick start**
