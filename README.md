# KYTHEREX field demo

How far can a sawmill afford to haul timber? This browser demo lets a procurement forester choose a mill in Montana or Idaho and see how distance, species price and season affect a modeled bid.

**[Open the live field demo](https://squirmywormy275.github.io/KYTHEREX-demo-app/)**

![The field demo showing procurement ranges around Deer Lodge, county inventory and species price ranges](docs/field-demo.png)

## Try a procurement decision

1. Open **Map**, select **Sun Mountain, MT**, and leave the season at **Normal (Dry)**. The rings show modeled procurement ranges around the mill. The map uses straight-line distance, so a winding road can make a real haul longer.
2. Select **Missoula County** and open the bid analysis. Change the diesel price or target margin to see how much stumpage the modeled sale can support. Select another species to compare its delivered price range.
3. Open **Competition**, toggle a mill and use the contested-only filter. The sale classifications are computed from the selected mills, distance and season. The sales are demo scenarios.
4. Open **Pricing** to see how an illustrative subscription estimate varies by mill throughput. Realized customer savings require purchasing records.

## What runs in the browser

The demo bundles its model inputs and county outlines in [index.html](index.html). It uses React and Leaflet. There is no application server to configure. The browser fetches libraries, fonts and map tiles on its first online visit. The service worker caches assets for subsequent use. [Offline behavior](sw.js) · [Design decisions](docs/solutions/architecture-decisions/)

Co-founder Alex Kaper maintains this field demo as a companion to the KYTHEREX Python engine. This repository contains the runnable browser experience, its data preparation scripts and offline tests. [Project history](https://github.com/SquirmyWormy275/KYTHEREX-demo-app/commits/main/)

## Install on iPhone

1. Open [squirmywormy275.github.io/KYTHEREX-demo-app](https://squirmywormy275.github.io/KYTHEREX-demo-app) in Safari
2. Tap the Share button (square with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add"

The app launches full-screen. After its first successful online load, the main
demo and competition controls/overlays work offline. The competition basemap
retains recently fetched tiles; new map areas may have no basemap while offline.

## Maintainer browser checks

The maintainer tests use Node.js 22 or later. From the repository root, run the following commands.

```bash
npm ci
npx playwright install chromium
npm test
```

Use `CHROMIUM_EXECUTABLE` to select an existing browser instead of Playwright's
managed Chromium. The test serves this checkout on loopback and uses disposable
browser contexts. It checks the GitHub Pages path and a local root path, offline
launch and competition overlays, actual font/Leaflet precaching, an HTML-only
update, and a worker update that preserves another project's cache. Screenshots
and receipts go to ignored `test-results/`. GitHub Actions runs the same check;
it does not deploy the demo or change a personal browser profile.

## Update the map

GitHub Pages serves the static application. The [browser checks](.github/workflows/offline.yml) exercise its offline behavior.

The MAP view's county geometry is generated. To change the extent or the FIA county list, edit
`scripts/build-geo.mjs` and run `npm ci && node scripts/build-geo.mjs`; it rewrites the `GEO` blob in
`index.html`. Do not hand-edit that blob.

## Data sources

| Source | Used for | Vintage in the demo |
|--------|----------|---------------------|
| UM Bureau of Business and Economic Research (BBER) sawlog price report | Delivered log price ranges (average low / average high) by species | Q3 2026 |
| BBER estimated trucking costs, Idaho and Montana | Haul cost by distance ($12.51/ton at 30 mi to $58.40/ton at 250 mi) | 2022 |
| Montana Dept. of Revenue | Stumpage estimates | FY2023 |
| Idaho Dept. of Lands (IDL) | Stumpage, rolling averages | Apr 2025 |
| USDA Forest Inventory & Analysis (FIA) | County-level sawtimber volume | Carried from earlier demo data |
| US Census Bureau cartographic boundaries (via us-atlas 3.0.1) | County and state outlines | 2017 vintage files |
| `mills_mt_pnw.json` (project research) | Mill coordinates | March 2026 |

Distances are straight-line. No road circuity factor is applied, so long winding hauls are understated.
