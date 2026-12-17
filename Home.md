# feedcase Wiki

**feedcase** (*Frost, fmi and smhi Extraction and Daily aggregation for CASE*) is the Python package that builds and maintains **CASE v3**—replacing the legacy R/gibson pipeline (**CASE v2**). It downloads Nordic station observations from Frost v1, FMI, and SMHI, stages and installs non-blended ECA&D releases, computes daily/monthly aggregations, and writes byte-compatible CASE v2 text files.

> **Golden Rule (11 Dec 2026):** **Never write anything to `/tmp`.** All temporary files, `TMPDIR`, `pytest --basetemp`, staging areas, and logs live on Lustre under `/lustre/storeB/project/metkl/senorge2`.

## Quick Links
* **Orientation:** [[Where Are the Files?|Where-Are-the-Files]] · [[Configuration & Environment|Configuration-and-Environment]]
* **Recipes:** [[Crontab & Automated Cycles|Crontab-and-Automated-Cycles]] · [[Checking Downloads & Health|Checking-Downloads-and-Health]] · [[Downloading by Source|Downloading-by-Source]] · [[ECA&D New Release|ECAD-New-Release]] · [[Gap Repair & Backfill|Gap-Repair-and-Backfill]]
* **Specs & Validation:** [[File Formats & Naming|File-Formats-and-Naming]] · [[Time Conventions|Time-Conventions]] · [[Creating Streams & Datasets|Creating-Streams-and-Datasets]] · [[CASE v2 vs v3 Comparison|CASE-v2-vs-v3-Comparison]] · [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] · [[History & Decisions|History-and-Decisions]]

---

## Basic Definitions & Glossary

### Systems & APIs
| Term | Definition |
|---|---|
| **CASE v2** | Legacy download system (`klimatop` crontab, `CASE.py`, R 4.1.3, `gibson`, Frost v0). Output in `.../case_real_v2/raw/`. Kept read-only during parallel run. |
| **CASE v3** | New system (`feedcase` in Python 3.12 + `uv`, Frost v1 + FMI + SMHI + ECA&D). Output in `.../case_real_v3/raw/`. |
| **Frost v0** | Legacy Frost API (`https://frost.met.no/observations/v0.jsonld`), used by `gibson` / CASE v2. |
| **Frost v1** | New Frost API (`https://frost-rc.met.no/api/v1/`), used by `feedcase`. |
| **feedcase** | The Python repository and CLI (`cristianlussana/feedcase`), cloned at `~klimatop/projects/r8/feedcase`. |
| **NGCD prep** | Downstream preparation (`ngcd_prepdata` + `titanlib`) that merges CASE day files into `ngcd_case_{var}_D.txt`. |

### Entities (adopting ECA&D's Station vs. Source split)
* **Provider:** Upstream organization/API serving observations (`Frost v1`, `FMI`, `SMHI`, `ECA&D`).
* **Station:** A physical observing site (e.g., Oslo-Blindern, `SN18700`).
* **Source (`sourceId`):** A specific measurement series written as one row in a CASE output file.
  * Frost v1: `METSN<stationid>:0` (sensor included)
  * FMI: `FMI<fmisid>:fmi`
  * SMHI: `SMHI<key>`
  * ECA&D: `ECA<souid>`
* **Datasets (File Tiers):** Output subfolders under `raw/`:
  * `hour01/` — hourly observations
  * `day/` — official daily values + window aggregations (`06to06`, `18to18`, `00to00`) + ECA&D
  * `month/` — monthly aggregations from daily files

### Metadata Definitions
Each observation row carries inline metadata (`sourceId;lon;lat;z;value`). We distinguish three metadata layers:
* **Location metadata (`lon`, `lat`, `z`):** Decimal degrees (WGS84) and elevation in meters a.s.l. Note provider quirks: FMI uses the local TSV station list with a `meps_gmted2010_1km_topo.nc` DEM fallback; SMHI elevation *must* come from `station.json` (never per-station `data.json`, where `station.height

