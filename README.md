# Myanmar Earthquake Swarm (May 18 – 22, 2026)

An interactive web map visualising the earthquake swarm that struck Myanmar between **18 May 2026 and 22 May 2026**, using data reported by the Thai Meteorological Department (TMD) Earthquake Monitoring Division.

🌐 **Live application:** https://geonet-myanmar.github.io/mm-quakes-20260518-20260522/

---

## Overview

A magnitude **5.3** mainshock occurred near the south coast of Myanmar on **18 May 2026 at 02:05 UTC**, triggering a series of aftershocks over the following four days. The swarm was concentrated in the Bago–Yangon coastal region (approximately 16°N, 96°E), with additional isolated events recorded further north inside Myanmar.

This application maps all 12 events captured in the TMD bulletin for that period and lets users explore each event individually.

---

## Earthquake Catalogue

Data extracted directly from the TMD bulletin image for the period 18–22 May 2026.

| # | Date (UTC) | Time (UTC) | Magnitude | Depth (km) | Latitude | Longitude | Location |
|---|-----------|-----------|-----------|------------|----------|-----------|----------|
| 1 | 2026-05-22 | 10:26:12 | **4.2** | 10 | 16.378°N | 96.289°E | Near South Coast of Myanmar |
| 2 | 2026-05-22 | 06:38:02 | **3.6** | 10 | 22.272°N | 96.268°E | Myanmar |
| 3 | 2026-05-20 | 10:56:55 | **2.3** | 10 | 16.810°N | 96.279°E | Myanmar |
| 4 | 2026-05-19 | 19:35:56 | **2.1** |  1 | 20.576°N | 99.339°E | Myanmar |
| 5 | 2026-05-19 | 07:14:28 | **2.6** | 10 | 19.874°N | 96.199°E | Myanmar |
| 6 | 2026-05-19 | 07:04:24 | **3.1** | 10 | 21.780°N | 96.137°E | Myanmar |
| 7 | 2026-05-19 | 00:55:17 | **2.8** | 10 | 16.393°N | 96.577°E | Near South Coast of Myanmar |
| 8 | 2026-05-18 | 21:20:47 | **3.0** | 10 | 16.471°N | 96.124°E | Near South Coast of Myanmar |
| 9 | 2026-05-18 | 12:36:34 | **2.8** | 10 | 16.346°N | 96.417°E | Near South Coast of Myanmar |
| 10 | 2026-05-18 | 04:36:49 | **2.7** | 10 | 16.611°N | 97.062°E | Near South Coast of Myanmar |
| 11 | 2026-05-18 | 02:18:26 | **3.2** | 10 | 16.187°N | 96.272°E | Near South Coast of Myanmar |
| 12 | 2026-05-18 | 02:05:23 | **5.3** | 10 | 16.351°N | 96.286°E | Near South Coast of Myanmar *(mainshock)* |

All times are in **UTC**. Depths listed as 10 km indicate the TMD default fixed-depth solution.

---

## Data Source

| Field | Details |
|-------|---------|
| **Agency** | Earthquake Monitoring Division, Thai Meteorological Department (TMD) |
| **Website** | https://earthquake.tmd.go.th/ |
| **Coverage** | Thailand and neighbouring countries (including Myanmar, Laos, Cambodia) |
| **Network** | National seismograph network — broadband, strong-motion, GNSS, and sea-level stations across Thailand |
| **Bulletin type** | Regional earthquake bulletin (image/PDF format) |
| **Magnitude type** | Local magnitude (M<sub>L</sub>) / body-wave magnitude as reported by TMD |

The TMD Earthquake Monitoring Division operates a continuous 24-hour seismic monitoring service and is the authoritative source for earthquake information in Thailand and the surrounding region.

---

## Features

- **Interactive map** — Leaflet.js map with OpenStreetMap base tiles
- **Magnitude-scaled markers** — circle size and colour reflect earthquake magnitude
- **Pulsing animation** — the M 5.3 mainshock pulses red to draw immediate attention
- **Tectonic fault overlay** — Myanmar tectonic fault traces (2011 dataset) displayed for geological context
- **Clickable event list** — sidebar panel lists all events; clicking any row flies the map to that location and opens its popup
- **Responsive layout** — bottom-sheet on mobile, fixed sidebar on desktop
- **Magnitude colour legend**

### Magnitude Colour Scale

| Colour | Range |
|--------|-------|
| 🟡 Yellow | M < 3.0 |
| 🟠 Amber | M 3.0 – 3.9 |
| 🔶 Orange | M 4.0 – 4.9 |
| 🔴 Red (pulsing) | M ≥ 5.0 |

---

## Technology Stack

| Library / Service | Version | Purpose |
|-------------------|---------|---------|
| [Leaflet.js](https://leafletjs.com/) | 1.9.4 | Interactive map rendering |
| [Tailwind CSS](https://tailwindcss.com/) | CDN | UI styling |
| [OpenStreetMap](https://www.openstreetmap.org/) | — | Base map tiles |
| [Myanmar Tectonic Map 2011](https://github.com/drtinkooo/myanmar-earthquake-archive) | GeoJSON | Fault line overlay |

The application is a **single self-contained HTML file** (`index.html`) with no build step, no server-side dependencies, and no API keys required.

---

## Repository Structure

```
mm-quakes-20260518-20260522/
└── index.html   # Complete application (map + data + UI)
```

---

## Usage

### View online
Open the live site: https://geonet-myanmar.github.io/mm-quakes-20260518-20260522/

### Run locally
No installation needed — just open the file in any modern browser:

```bash
# Clone the repository
git clone https://github.com/geonet-myanmar/mm-quakes-20260518-20260522.git
cd mm-quakes-20260518-20260522

# Open in browser (macOS / Linux)
open index.html

# Open in browser (Windows)
start index.html
```

> **Note:** The tectonic fault overlay is fetched from GitHub at runtime; an internet connection is required for that layer. All earthquake data is embedded directly in `index.html` and works offline.

---

## Tectonic Context

The mainshock epicentre (~16.35°N, 96.29°E) is located near the **Sittaung Valley / Bago Yoma** region of southern Myanmar. This area sits in proximity to the **Sagaing Fault**, one of Southeast Asia's most seismically active right-lateral strike-slip faults, though the precise fault association of this swarm requires further analysis.

---

## Disclaimer

This application is for **informational and educational purposes only**. Earthquake parameters (location, magnitude, depth) are reproduced from the TMD bulletin and may differ from solutions published by other agencies (USGS, GFZ, etc.). Always refer to official agency sources for authoritative information.

---

## License

The **code** in this repository is released under the [MIT License](https://opensource.org/licenses/MIT).

Earthquake **data** is sourced from the Thai Meteorological Department (TMD) — please refer to [https://earthquake.tmd.go.th/](https://earthquake.tmd.go.th/) for TMD's own usage terms.

---

## Acknowledgements

- [Thai Meteorological Department (TMD)](https://earthquake.tmd.go.th/) — earthquake data
- [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) — base map tiles
- [Leaflet.js](https://leafletjs.com/) — open-source mapping library
- Myanmar Tectonic Map 2011 — fault geometry data
