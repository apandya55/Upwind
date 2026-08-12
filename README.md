# Upwind

Upwind maps historical fine particulate matter (PM2.5) across the United States.
Search for a city or town to see its annual estimate, nearby EPA monitors, and
reported industrial emissions. You can download place summaries as CSV, GeoJSON,
or a printable report.

[Open the atlas](https://upwind-explorer.vercel.app) ·
[Methodology](https://upwind-explorer.vercel.app/methodology)

![Upwind atlas showing annual PM2.5 estimates on a map of the United States](docs/assets/explorer-overview.png)

## Quick start

Install Python 3.12 and Node.js 22.12+ or 24. From a clone of this repo:

```sh
bash scripts/setup.sh
bash scripts/dev.sh
```

Open [localhost:5173](http://localhost:5173). The local [investigation
workspace](http://localhost:5173/workspace) takes sensor and weather CSVs and
fits Gaussian plume models to compare possible sources. The hosted atlas is
read-only.

To populate the local atlas, follow the [national data build](DEPLOYMENT.md#acquire-and-build-data).
Then start the local API and frontend with the generated data:

```sh
UPWIND_NATIONAL_RELEASE_DIR=deployment-data/release \
  UPWIND_OSM_ROADS_DIR=deployment-data/osm_roads/raw \
  bash scripts/dev.sh
```

## Data and methods

The atlas uses EPA Air Quality System annual summaries from 2018 through 2025
(2025 is provisional), 2024 Census Gazetteer place points, and the 2023 EPA
National Emissions Inventory. The map has 32,333 searchable places. The 2024
release estimates PM2.5 at 31,523 of those points using the nearest eligible
monitor within the model's distance limit. Its ±4.12 µg/m³ error band comes from
the 90th percentile of absolute errors at held-out monitors. The release has
894 eligible monitor sites for 2024 and 76,404 mapped facilities. A place
estimate describes its Census point. A nearby facility's reported emissions
alone cannot explain what a monitor measured. OpenStreetMap road context
covers parts of Durham and Charlotte.

The [North Carolina research release](publication/README.md) contains 160 annual
observations from 23 stations. The [county report](reports/nc-school-corridors-2026.html)
describes the annual measurements and what data would be needed to estimate
commute-time peaks or school exposure. The snapshot has no weather measurements.
See the [benchmarks](BENCHMARKS.md),
[data dictionary](DATA_DICTIONARY.md), and [research downloads](https://upwind-explorer.vercel.app/research/).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for tests and reporting bugs, and
[DEPLOYMENT.md](DEPLOYMENT.md) for the API and frontend build. The
[architecture diagram](docs/assets/architecture.svg) shows how the data reaches the map.

For citations, see [CITATION.cff](CITATION.cff) or the
[Zenodo archive](https://doi.org/10.5281/zenodo.24229463). The North Carolina dataset
is also on [Hugging Face](https://huggingface.co/datasets/epple0/upwind-nc-air-quality).
The code is licensed under [Apache 2.0](LICENSE). Upstream datasets retain their
original terms.
