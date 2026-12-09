<div align="center">

# RHMZ portal redesign demo

**Weather, water and climate for Serbia, at a glance.**

An independent redesign proposal for the portal of the Republic Hydrometeorological Service of Serbia
(_Republički hidrometeorološki zavod Srbije_, RHMZ), built on real, regularly refreshed public data.

[**Open the live demo →**](https://danilo3110.github.io/rhmz-demo/)

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?logo=reactrouter&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

</div>

> [!IMPORTANT]
> This is **not** the official RHMZ website. It has no institutional approval and is not an operational
> warning system. For current warnings and alarm levels, always use the official service at
> [hidmet.gov.rs](https://www.hidmet.gov.rs/).

![Home page with current weather in Belgrade and the station map](./.github/screenshots/desktop.jpg)

## Features

- **Weather overview** — current observations with station search, a map and a list of real measurements, and a
  five-day forecast for six cities with a temperature chart.
- **Meteorological stations** — search, sorting and a choice of wind-speed unit.
- **Hydrology** — water-level stations, river filters, station details and a seven-day chart for the Zemun station.
- **Every area of the official main menu** — forecasts, warnings, advisories, climate, about the service, news,
  projects and services, with 143 structured views of official sources, full-content search and a viewer for
  official PDF documents.
- **Languages and themes** — Serbian Cyrillic (default), Serbian Latin and English; light and dark theme.
- **PWA** — add it to the home screen; the app shell and the last validated data snapshot work offline, with
  their original source timestamps.
- No accounts, analytics or tracking.

### On a phone

<p align="center"><img src="./.github/screenshots/mobile.jpg" alt="The home page on a phone" width="300"></p>

## Data

All data comes from public RHMZ sources. The workflow `.github/workflows/rhmz-data-refresh.yml` runs every hour:
`pipeline/refresh.mjs` takes new snapshots from a fixed list of official sources, and `pipeline/publish-data.mjs`
commits only `data/weather.json`, `data/products.json` and `data/content.json`, then asks GitHub Pages for a new
build.

If a source doesn't answer or changes its format, the last good snapshot stays with its original timestamps and an
error status. The app always shows how old the data is, and it never invents values the sources don't provide.
Original images and documents are loaded directly from RHMZ.

## Built with

- React 19 and TypeScript (strict), built with Vite
- React Router 7 with hash-based routes, so direct links work on static hosting
- Sass with design tokens for the light and dark theme
- Zod for runtime validation of all loaded data
- A Node.js data pipeline (cheerio, fast-xml-parser), bundled with esbuild

## About this repository

This repository holds only the published static build that GitHub Pages serves. The source code is maintained
privately.

```
.
├── index.html                # app entry
├── assets/                   # hashed JS/CSS bundles and fonts
├── data/                     # weather, products and content snapshots, refreshed hourly
├── pipeline/                 # refresh.mjs and publish-data.mjs, run by the workflow
├── icons/                    # PWA and Apple touch icons
├── manifest.webmanifest      # PWA manifest (scope: /rhmz-demo/)
├── sw.js                     # service worker (scope: /rhmz-demo/)
├── rhmz-logo.png, serbia-flag.png
├── licenses/                 # font license
├── .github/
│   ├── screenshots/          # images used in this README
│   └── workflows/            # hourly data refresh
└── .nojekyll                 # tells GitHub Pages to serve files as-is
```

## License

No license has been specified; all rights reserved by the author. The data, images and documents shown in the
demo belong to RHMZ.
