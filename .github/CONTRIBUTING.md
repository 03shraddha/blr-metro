# Contributing

The [README](../README.md) says what the map shows. This page says how to run it, change it and ship it.

## Run it

Install the packages and start the dev server:

```bash
npm install
npm run dev
```

Open `http://localhost:5173/blr-metro/`

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite dev server |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves the built site |
| `npm run lint` | Runs ESLint |
| `npm run deploy` | Builds, then publishes `dist/` to the `gh-pages` branch with the `gh-pages` package |

## Regenerate the data

To regenerate data from raw BMRCL spreadsheets:

```bash
pip install -r scripts/requirements.txt
python scripts/process_bmrcl_data.py
python scripts/fetch_metro_lines.py
```

[docs/data-pipeline.md](../docs/data-pipeline.md) lists every script, its input and its output.

## How the pieces fit

The page is a React app. It draws a MapLibre map with deck.gl layers on top. The data files load at start, and the layer the reader picks decides what draws.

| Part | Where | Job |
|---|---|---|
| Entry and page shell | `index.html`, `src/main.jsx`, `src/App.jsx` | Mounts the app, picks the map style, wires the controls |
| Data loading | `src/hooks/useMetroData.js` | Loads stations and lines first, then ridership, flows and the population grid |
| Map | `src/components/MapContainer.jsx` | Holds the MapLibre map and the deck.gl overlay |
| Layers | `src/layers/` | One file per view: station traffic, job versus home, busiest routes, weekday versus weekend, coverage gaps, metro lines |
| Controls and panels | `src/components/` | Layer tabs, time slider, legends, station panel, station ranking, headlines, crowding lookup |
| Calculations | `src/utils/dataTransforms.js`, `src/utils/colorScales.js` | Time phases, headlines, colour scales |
| Theme | `src/context/ThemeContext.jsx` | Light and dark mode, saved in the browser |
| Data files | `public/data/` | The JSON and GeoJSON the map reads |
| Data scripts | `scripts/` | Python that writes `public/data/` |
| Audit list | `src/utils/auditChecklist.js` | A checklist of interface checks, kept as a document |

## Deploy

The workflow `.github/workflows/deploy.yml` runs on every push to `master`. It installs with `npm ci`, runs `npm run build` and publishes `dist/` to GitHub Pages. The site base path is set in `vite.config.js` and must match the repository name.

## Order of work

1. Change the code or the data scripts.
2. Run `npm run lint` and `npm run build`.
3. Check the change in `npm run dev`, on a narrow screen as well.
4. Push to `master`. The workflow deploys.
