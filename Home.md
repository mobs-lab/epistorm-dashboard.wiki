# epistorm-dashboard

## Project Overview

Web-based Data Visualization platform built on:

- [Next.js](https://nextjs.org/) for framework, routing and CSR (Client-Side Rendering)
- [D3.js](d3js.org) for visualization
- [Tailwind](https://tailwindcss.com/) and [material-tailwind](https://material-tailwind.com) for Styling
- [TypeScript](https://typescriptlang.org) for type-checking, Union type, Unknwon type, etc. Also better for debugging.
- [Redux Toolkit](https://redux-toolkit.js.org/) for state management
- [GitHub Actions](https://github.com/features/actions) for CI/CD and data pipeline

## Getting Started:

### Requirements:

- [Node.js (npm) version 21+](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## How to spin up the site locally:

1. Install latest version of [Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

2. Clone the repository to your local machine:

```git clone https://github.com/mobs-lab/epistorm-dashboard.git --recurse-submodules```

_Note_: The `--recurse-submodules` flag is used to clone the submodule, which is the FluSight-forecast-hub repository.

3. Go to project root directory and install the dependencies:

```cd epistorm-dashboard```

```npm install```

4. Start the development server:

```npm run dev```

Then go to [http://localhost:3000](http://localhost:3000) in your browser.

_5. Or, Start the server, in production mode, after building the project:_

```npm run build && npm run start```