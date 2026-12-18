# Data pipeline

The map reads JSON files from `public/data/`. Four Python scripts in `scripts/` write them. The [README](../README.md) has the overview, and the [Data Sources](../README.md#data-sources) section says where the raw data comes from.

Install the Python packages first: `pip install -r scripts/requirements.txt` (pandas, openpyxl, numpy).

## Scripts

| Script | What it does | Input | Output |
|---|---|---|---|
| `scripts/process_bmrcl_data.py` | Turns the downloaded BMRCL spreadsheets into the map's data files | `data/raw/hourly_ridership.xlsx`, `data/raw/hourly_entry_exit.xlsx`, `data/raw/station_codes.csv` | `stations.geojson`, `ridership_hourly.json`, `ridership_weekday.json`, `ridership_weekend.json`, `od_flows.json`, `population_grid.json` |
| `scripts/fetch_metro_lines.py` | Fetches the Purple, Green and Yellow line paths from the OpenStreetMap Overpass API | The network | `metro_lines.json` |
| `scripts/process_data.py` | Older pipeline for one hourly XLSX file and a station codes CSV | `--input`, `--codes` | `ridership_hourly.json`, `ridership_weekday.json`, `ridership_weekend.json`, `od_flows.json`, and `stations.geojson` when it is not already there |
| `scripts/generate_placeholder_data.py` | Writes placeholder data so the interface runs before the real data arrives | None | Placeholder files in `public/data/` |

The header of `process_bmrcl_data.py` says it leaves `population_grid.json` unchanged. That file is synthetic.

## Flags for `process_data.py`

| Flag | Required | Meaning |
|---|---|---|
| `--input` | Yes | Path to the hourly ridership XLSX |
| `--codes` | Yes | Path to the station codes CSV |
| `--origin-col` | No | Column name for the origin station |
| `--dest-col` | No | Column name for the destination station |
| `--hour-col` | No | Column name for the hour |
| `--entries-col` | No | Column name for entries |
| `--exits-col` | No | Column name for exits |
| `--date-col` | No | Column name for the date |
| `--ridership-col` | No | Column name for the ridership count |

Without an override, the script guesses each column from its name.

## Data files

| File in `public/data/` | Loaded |
|---|---|
| `stations.geojson`, `metro_lines.json` | First, so the map is usable at once |
| `ridership_hourly.json`, `ridership_weekday.json`, `ridership_weekend.json`, `od_flows.json`, `population_grid.json` | Second, after the map shows |

If the second group is slow to load, the map stays usable with the first.

## Examples

Regenerate the line paths:

```bash
python scripts/fetch_metro_lines.py
```

Run the older pipeline with a column override:

```bash
python scripts/process_data.py --input data/raw/hourly.xlsx --codes data/raw/station_codes.csv --hour-col hour_slot
```
