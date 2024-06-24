# Pages Overview

## Page Routing using Next.js App Router

This project is using the latest version of Next.js and also its new App Router. According to Next.js documentation, all
different pages should have a designated folder in directory `src/app/${pageName}`. For this project's usage of App
Router and the current structuring, see the current project structure in [Quick Start Guide](QuickStartGuide/#srcapp).

Every designated folder's name will be used as the route for the page, parsed starting from the `src/app`. For example,
the folder `src/app/Home` will have the respective URL route `https://domain.com/Home`.

Inside every designated folder, there should be a file named `page.tsx` which contain the actual page content. This file
is inserted into the `layout.tsx` in the same folder. This `layout.tsx` that exist for every available routed page is
considered a "child layout" that
the ["Root Layout"](https://nextjs.org/docs/app/building-your-application/routing/pages-and-layouts) will render
according to defined Routes. The Root Layout for this project is located at `src/app/layout.tsx`.

## Note On Client-Side Rendering

All `page.tsx` should have `use client` declaration at the top of the file. This is to ensure that all client-side
rendered components, which are nested inside `page.tsx` (99% of the time) are rendered correctly.