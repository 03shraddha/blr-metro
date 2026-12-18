<h1 align="center">🚇 Bengaluru Metro Intelligence Map</h1>

<p align="center"><b>Shows where Bengaluru's metro riders go, and which parts of the city the metro misses.</b></p>

<p align="center"><img src="assets/readme/hero.png" alt="The map in its station traffic view at 8 AM, with a ranked list of the busiest stations" width="900"></p>

<p align="center"><b><a href="https://03shraddha.github.io/blr-metro/">Open the live map</a></b></p>

<p align="center"><a href="https://github.com/03shraddha/blr-metro"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/blr-metro?logo=github&label=stars"></a> <a href="https://03shraddha.github.io/blr-metro/"><img alt="Live page status" src="https://img.shields.io/website?url=https%3A%2F%2F03shraddha.github.io%2Fblr-metro%2F&label=live&logo=githubpages"></a></p>

## Features

Interactive web map of Namma Metro with real station ridership, passenger corridor flows, and coverage gap analysis.

<p align="center">🚉<br><b>Station traffic</b><br>how many people use each station, hour by hour</p>

<p align="center">🏢<br><b>Job vs home</b><br>is this station where people arrive or leave from?</p>

<p align="center">🧭<br><b>Busiest routes</b><br>which station pairs have the most trips between them</p>

<p align="center">📅<br><b>Weekday vs weekend</b><br>does ridership change when the work week ends?</p>

<p align="center">🗺️<br><b>Coverage gaps</b><br>how much of the city is actually within walking distance?</p>

<p align="center">🔍<br><b>Caveats stated</b><br>every data source lists where it is weak, so you know what to trust</p>

## Data Sources

### BMRCL Station-Level Ridership

- BMRCL does not publish station-level data publicly
  - The opencity.in team got it by filing an RTI (Right to Information) request - a formal legal request for government data
  - Hosted at data.opencity.in/dataset/bmrcl-station-wise-ridership-data
- What came out: hourly ridership per station (Aug-Sep 2025), which station to which station for Aug 1-18 only (18 days), and a station codes lookup table
- The only other public BMRCL number is a single daily total on their website, which they do not archive themselves - a community project has been scraping and saving it since October 2024

**Accuracy issues:**

- Short, atypical window:
  - The Yellow Line opened August 10, 2025 - its first weeks are in this dataset
  - Independence Day (Aug 15) and the Lalbagh Flower Show also fall in the window
  - There is no pre-2025 station-level data anywhere publicly - this RTI is the entire historical record
- Interchange stations are undercounted:
  - At Majestic and RV Road, passengers can switch lines without checking out
  - Those transfers are either counted as two separate short trips or not counted at all, making terminal stations look busier than they are relative to interchange hubs
- Station names changed mid-history:
  - Several Phase 2 stations were renamed (e.g. "HSR Layout" is now "Bommanahalli")
  - Matching on station names will silently fail for any old name; the codes lookup table is the only reliable join key
  - Getting updated data requires filing a new RTI - there is no regular publication

### Metro Line Geometry (OpenStreetMap)

- Line paths are pulled from OpenStreetMap (OSM), a crowdsourced map, via its public query API
- Identified by internal OSM IDs for Purple, Green, and Yellow lines

**Accuracy issues:**

- Yellow Line is likely incomplete or missing:
  - OSM's own documentation for Bengaluru only lists Purple and Green
  - New lines typically take weeks or months for volunteers to map after opening
  - If geometry is missing, it fails silently
- Station names can lag official renames by weeks - volunteers update OSM, and OpenCity's station dataset is itself sourced from OSM, so both share the same lag

### Origin-Destination Flows

- Who traveled from which station to which - from the same RTI, Aug 1-18 only (18 days)
- Narrowed to the top 200 station pairs; only the top 15 are shown on the map at any time
- 18 days is not enough to establish reliable weekly or seasonal patterns
- The data sometimes only gives a total passenger count per station, not separate entry and exit numbers. The map fills this gap by assuming half the count entered and half exited
  - This breaks down at stations at the ends of a line: in the morning rush, almost everyone is arriving - exits dominate. In the evening, almost everyone is leaving - entries dominate. A 50/50 assumption misses this entirely
  - The map uses the entry vs. exit ratio to decide if a station is a "job hub" or a "residential area" - so a station at the end of a line, where the ratio is forced to 50/50, can end up with the wrong label

### Population Grid (Coverage Gap Analysis)

- The density layer is built from 10 manually chosen cluster centers based on local knowledge of where Bengaluru's population is concentrated: Whitefield, BTM/Koramangala, Electronic City, Hebbal, Rajajinagar, JP Nagar, Marathahalli, Kalyan Nagar, Jayanagar, Shivajinagar
- Each cluster spreads outward as a smooth gradient, which is a reasonable rough approximation - these are genuinely dense areas and the gradient captures the idea that density fades as you move away from a center
- Where it breaks down: it cannot capture the actual shape of that density - a neighborhood that is dense only along one corridor, or one that has a sharp edge (a lake, a highway), will look smoother and more uniform than it really is
- Replacing this with real WorldPop 100m satellite data (free, openly licensed) would sharpen the analysis - though WorldPop also underestimates population in dense informal settlements in Indian cities

## What Would Make This More Accurate

Three specific data sources that exist and are publicly accessible, in order of impact:

- **BBMP 2023 ward boundaries + Census 2011 ward population**
  - The 2023 BBMP delimitation produced 225 ward polygons (KML, at data.opencity.in/dataset/bbmp-ward-information); the Census 2011 ward-wise population CSV for Bangalore is at the same portal
  - Caveat: the census is from 2011; there are no publicly available ward-level projections for 2023 or 2025. But that is what every Bangalore planning document uses too

- **BMTC GTFS - bus stop locations and route alignments**
  - ~9,600 BMTC stop locations with coordinates and ~2,000+ bus routes are available as an unofficial but validated GTFS dataset at github.com/Vonter/bmtc-gtfs; an official version was published by DULT through the TUMI Datahub (hub.tumidata.org/dataset/gtfs-bengaluru, June 2024 vintage)
  - First and last mile is the biggest driver of ridership variation between metro stations in Bangalore - but this map currently has no bus layer at all
  - Adding BMTC stops would let you show which stations have dense bus feeder coverage and which are effectively bus-deserts, and identify high-density areas that lack both metro access and connecting bus service - the real coverage gaps

- **DULT Comprehensive Mobility Plan - Traffic Analysis Zones**
  - DULT's 2020 plan divided Bangalore into planning zones, each with data on how many trips start there and what share of those trips currently use public transport (data.opencity.in/dataset/bengaluru-mobility-indicators)
  - Each zone tells you: how many people travel, and how many of them are already using buses or metro vs. driving
  - Comparing these zones against metro station catchment areas would show where lots of people travel but few use public transport - areas where demand exists but the network is not reaching them

## Fit

Use it when:

- You want to see which Namma Metro stations are busy at each hour.
- You want to see which station pairs carry the most passengers.
- You want to see which dense parts of Bengaluru sit far from a station.

Look elsewhere when:

- You need ridership after September 2025: the data covers August and September 2025, and station pairs cover August 1-18 only.
- You need ridership from before 2025: no public station-level data exists.

It needs no install: open the live page in a browser. The Data Sources section above lists where each number comes from and where it is weak.

## How it compares

| | [03shraddha/blr-metro](https://github.com/03shraddha/blr-metro) | [Vonter/bmrcl-ridership-hourly](https://github.com/Vonter/bmrcl-ridership-hourly) | [Manubhargav/NammaMetroMap](https://github.com/Manubhargav/NammaMetroMap) | [RCB13/namma-metro-analysis](https://github.com/RCB13/namma-metro-analysis) |
|---|---|---|---|---|
| Interactive map | ✅ | ❌ | ✅ | ❌ |
| Station ridership | ✅ | ✅ | ❌ | ❌ |
| Station pairs | ✅ | ✅ | ❌ | ❌ |
| Coverage gaps | ✅ | ❌ | ❌ | ❌ |
| Output | Web map | Dataset | Web map | Notebooks |

## Security and limits

No credential. The page runs in your browser, loads map tiles from OpenFreeMap and calls no model.

- ❌ sends telemetry
- ❌ sends your data anywhere
- ❌ asks for an account or a key
- ❌ stores anything but your light or dark choice, which stays in your browser
