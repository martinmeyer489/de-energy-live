<div align="center">

# ⚡ DE Energy Live

**Real-time German & European electricity markets, grid flows, and the full 9.7M-unit MaStR power plant & battery registry — in one self-contained Python & Leaflet stack.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-energy.martin--agent.win-38bdf8?style=for-the-badge&logo=leaflet&logoColor=white)](https://energy.martin-agent.win)
[![CI](https://img.shields.io/github/actions/workflow/status/martinmeyer489/de-energy-live/ci.yml?branch=main&style=for-the-badge&label=Tests)](https://github.com/martinmeyer489/de-energy-live/actions)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-34d399?style=for-the-badge&logo=python&logoColor=white)](#quick-start)
[![Zero Core Deps](https://img.shields.io/badge/Core_Deps-Stdlib_Only-fbbf24?style=for-the-badge)](#architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=for-the-badge)](LICENSE)

<br>

![DE Energy Live — Unified Energy Map](docs/screenshots/energy-map.png)

</div>

---

## Highlights

- **Unified Energy Map (`/`)** — Interactive dark-mode Leaflet map combining 72-hour European day-ahead prices (15-min playback), world carbon intensity & renewable share layers, live animated cross-border exchange flows, and a real-time German grid KPI header (load, renewables %, CO₂ intensity).
- **MaStR Power Plant & Battery Registry** — Streams Germany's official *Marktstammdatenregister* (~9.7 million registered units) into a local SQLite index with zero API keys. Toggle utility-scale batteries, solar parks, wind (onshore/offshore), coal, gas, hydro, biomass, and nuclear markers, filter by minimum MW, view per-Bundesland choropleths, and compare registered storage discharge power against live grid demand.
- **European Price & Germany TSO Drill-Down (`/price/`)** — Electricity Maps-style bidding zone explorer with 72h price charts, generation mix, cross-border flows, and a dedicated Germany drill-down (`#de`) across all 16 Bundesländer and 4 TSO control areas (**50Hertz, Amprion, TenneT, TransnetBW**).
- **Zero-Dependency Python Core** — Pure Python 3.10+ standard library for data fetching, streaming XML parsing, CLI, and HTTP JSON API (`matplotlib` is optional, used only for PNG chart rendering).

---

## Visual Tour

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/carbon-flows.png" alt="Carbon intensity and animated exchange flows" />
      <br><sub><b>Carbon Intensity &amp; Exchange Flows</b> — Global carbon choropleth with animated interconnector particles and German utility-scale storage overlay.</sub>
    </td>
    <td width="50%">
      <img src="docs/screenshots/price-tso-drilldown.png" alt="European Price Map with Germany TSO drill-down" />
      <br><sub><b>Germany TSO Control Area Drill-Down</b> — Click Germany (or open <code>/price/#de</code>) for live SMARD control-area load, generation mix, and per-state renewable share.</sub>
    </td>
  </tr>
</table>

---

## Quick Start

### 1. Run the Full Web Stack (Docker)

```bash
git clone https://github.com/martinmeyer489/de-energy-live.git
cd de-energy-live
docker compose up -d
# Open http://127.0.0.1:8090/
```

The single container starts the reverse proxy (`:8000` → host `127.0.0.1:8090`), the backend API, the price map, and background refresh loops for live European/world data.

### 2. Use the CLI Locally (No Docker Required)

```bash
# Pure stdlib — works out of the box on Python 3.10+
python3 main.py now                    # live DE snapshot: load, generation mix, spot price
python3 main.py today                  # today's energy totals per source (GWh)
python3 main.py smard                  # official BNetzA grid load & realised generation
python3 main.py regions                # snapshot per German TSO control area
python3 main.py watch -i 60            # auto-refreshing terminal dashboard
python3 main.py web --port 8000        # standalone JSON API server

# Optional: matplotlib for PNG charts + `de-energy` console script
pip install -r requirements.txt
pip install -e .
de-energy chart -o out.png
```

### 3. Populate the MaStR Register (Optional, Offline SQLite)

```bash
python3 main.py mastr update           # HTTP-range downloads needed XMLs -> data/mastr/mastr.db
python3 main.py mastr summary          # installed capacity totals per category
python3 main.py mastr top -n 10        # largest units per category
python3 main.py mastr batteries -n 15  # largest battery storage installations
python3 main.py mastr plz 10115        # units & consumers at a German postcode
python3 main.py mastr plz --top -n 20  # postcodes ranked by registered capacity
```

> **Note:** `mastr update` uses HTTP range reads against `download.marktstammdatenregister.de` to fetch only the required members (~1.8 GB of the ~3.3 GB daily export) and caches them under `data/mastr/` (gitignored). Subsequent runs reuse unchanged members.
>
> **Demand-by-PLZ caveat:** MaStR registers consumer *units* (Stromverbraucher/Gasverbraucher) without consumption in MW, so `mastr plz --top` ranks postcodes by registered generation + storage capacity and lists consumer counts separately.

---

## Architecture

Everything runs cleanly in one lightweight container (or locally via `serve.sh`):

```text
Browser ──▶ proxy.py (:8000 → 127.0.0.1:8090)
             ├── / & /map/*          → map/            Unified Leaflet layer map (no build step)
             ├── /price/*            → :8004 price/    European price & Germany TSO map
             └── /api/*, /geo/*,     → :8001 web.py    Stdlib HTTP JSON API + MaStR SQLite
                 /chart.png, /healthz
```

### Repository Layout

```text
de-energy-live/
├── de_energy_live/
│   ├── model.py                 # TimeSeries container
│   ├── regional.py              # Per-TSO control area snapshots (load, mix, CO₂)
│   ├── cli.py                   # CLI (now/today/smard/chart/regions/web/watch/mastr)
│   ├── web.py                   # Stdlib http.server JSON API (~55s upstream cache)
│   ├── bundeslaender.geo.json   # German state polygons (deutschlandGeoJSON, CC-BY)
│   └── sources/
│       ├── energy_charts.py     # Fraunhofer ISE energy-charts client
│       ├── smard.py             # Bundesnetzagentur SMARD client
│       └── mastr.py             # Remote-ZIP range reader + streaming XML → SQLite
├── map/                         # Unified layer map (HTML/CSS/JS + vendored Leaflet)
│   └── build/                   # World zone builder & live refresh loop
├── price/                       # European price map & Germany TSO drill-down
├── tests/                       # Stdlib unittest suite
├── proxy.py                     # Path-routing reverse proxy
├── serve.sh                     # Container entrypoint
├── Dockerfile & docker-compose.yml
└── main.py                      # CLI entry point
```

### Engineering Deep-Dive

- **Seekable Remote ZIP64 over HTTP Range Requests (`de_energy_live/sources/mastr.py`)** — Rather than downloading the full ~3.3 GB daily Bundesnetzagentur archive, `RemoteZip` reads the final 200 KB (`PK\x05\x06` EOCD) and central directory (`PK\x01\x02` + `0x0001` ZIP64 extra fields) via byte-range requests, fetching only the required XML shards and caching raw deflate streams on disk.
- **Constant-Memory Streaming Ingestion (9.7M Units on 3.8 GB RAM)** — MaStR shards arrive as multi-gigabyte UTF-16 XML files that would exhaust memory under DOM/ElementTree parsers. The ingestion pipeline streams 4 MB compressed chunks through `zlib` + incremental UTF-16 decoding + flat record boundary scanning into batched SQLite transactions (`mastr.db`), indexed by unit category, Bundesland, postcode, and net capacity (`min_mw`).
- **Multi-Source Grid Reconciliation & Upstream Caching** — Combines 15-minute Fraunhofer ISE `energy-charts` day-ahead spot prices and physical interconnector flows with official BNetzA `SMARD` realised generation across all four German TSO control areas (converting MWh interval series to instantaneous MW) behind a 55-second in-memory TTL cache so public endpoints stay responsive without hammering upstream APIs.

---

## HTTP API

| Endpoint | Description |
|---|---|
| `GET /api/data` | Live German grid snapshot (`load_mw`, `renewable_share_pct`, `co2_intensity_gkwh`, generation mix) |
| `GET /api/regions` | Live load, generation mix, CO₂, and self-sufficiency per TSO control area |
| `GET /api/mastr` | Top MaStR units per category (requires `mastr update`) |
| `GET /api/mastr/capacity` | Installed capacity per source (`?bundesland=BY\|Bayern` optional) |
| `GET /api/mastr/batteries` | Paginated battery storage units (`?limit=&offset=&plz=&bundesland=&sort=&all_types=1`) |
| `GET /api/mastr/map?type=<slug>` | Per-Bundesland aggregation + geolocated markers (`battery`, `storage`, `solar`, `solar-park`, `onshore`, `offshore`, `coal`, `gas`, `biomass`, `hydro`, `nuclear`; supports `&markers=` and `&min_mw=`) |
| `GET /geo/states` | German Bundesländer GeoJSON |
| `GET /chart.png` | Live generation vs. load PNG chart |
| `GET /healthz` | Health check |

---

## Data Sources

All data is fetched from public, keyless, open endpoints:

| Source | Data | License / Notes |
|---|---|---|
| [energy-charts.info](https://api.energy-charts.info/) (Fraunhofer ISE) | 15-min generation mix, load, renewable share, day-ahead prices, cross-border physical flows | CC BY 4.0 |
| [SMARD](https://www.smard.de/) (Bundesnetzagentur) | Official German grid load (*Netzlast*) & realised generation per TSO control area | Public / Open Data (MWh intervals converted to average MW) |
| [MaStR](https://www.marktstammdatenregister.de/) (Bundesnetzagentur) | Full German electricity generation & storage unit register (daily bulk export) | Open Data |
| [Esri World Dark Gray](https://www.arcgis.com/) & deutschlandGeoJSON | Keyless dark basemap tiles & German state boundaries | Esri / CC-BY |

---

## Testing

```bash
python3 -m unittest discover -s tests -v   # stdlib only, no extra deps
```

---

## License

MIT — see [LICENSE](LICENSE).
