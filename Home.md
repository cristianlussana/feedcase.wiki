# feedcase Wiki

**feedcase** (*Frost, fmi and smhi Extraction and Daily aggregation for CASE*) is the Python package that builds and maintains **CASE v3**—replacing the legacy R/gibson pipeline (**CASE v2**). It downloads Nordic station observations from Frost v1, FMI, and SMHI, stages and installs non-blended ECA&D releases, computes daily/monthly aggregations, and writes byte-compatible CASE v2 text files.

> **Golden Rule (11 Dec 2026):** **Never write anything to `/tmp`.** All temporary files, `TMPDIR`, `pytest --basetemp`, staging areas, and logs live on Lustre under `/lustre/storeB/project/metkl/senorge2`.

## Quick Links
* **Orientation:** [[Where Are the Files?]] · [[Configuration & Environment]]
* **Recipes:** [[Crontab & Automated Cycles]] · [[Checking Downloads & Health]] · [[Downloading by Source]] · [[ECA&D New Release]] · [[Gap Repair & Backfill]]
* **Specs & Validation:** [[File Formats & Naming]] · [[Time Conventions]] · [[Creating Streams & Datasets]] · [[CASE v2 vs v3 Comparison]] · [[Troubleshooting & FAQ]] · [[History & Decisions]]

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
* **Location metadata (`lon`, `lat`, `z`):** Decimal degrees (WGS84) and elevation in meters a.s.l. Note provider quirks: FMI uses the local TSV station list with a `meps_gmted2010_1km_topo.nc` DEM fallback; SMHI elevation *must* come from `station.json` (never per-station `data.json`, where `station.height` is sensor height above ground).
* **Element / Variable metadata:** Internal CASE code (`TA`, `RR_1`, `TAMRR`, `TAX`, `TAN`, etc.), upstream provider ID (e.g., Frost `elementids`, FMI WFS parameter, SMHI parameter id, ECA&D `ELEID`), and time period/label convention.
* **Provenance / Selection metadata:** Which upstream series supplied the value (e.g., Frost v1 `base` vs. `ranked`, `sensor=0`, `level=200 cm`).

### Quality Control (QC) Definitions
* **Provider QC (Ingestion filter):** Upstream flags used to decide whether a value is written to `case_real_v3/raw/`.
  * *Frost v1:* `qualitycode` ∈ `{0, 1, 2, 5, 6, missing}` kept (`4` dropped; `5`/`6` require `qualitycodes=all`).
  * *FMI:* No native code returned; treated as `0` (all kept).
  * *SMHI:* `G`, `Y`, `missing` kept (`R` dropped).
  * *ECA&D:* Flag `0` (valid) only.
* **CASE / Aggregation QC (Derived rules):** Local rules during file creation and aggregation (`-1` → `0` for FMI/Frost RR, single-gap linear interpolation in hourly windows, `≥ 5/6` for `RR_010`, `≥ 90%` per station for daily windows).
* **Downstream QC (`dqc`, NGCD prep):** Spatial/climatological checks applied after reading CASE files (TITAN/`titanlib`: duplicates within 3 km, elevation 0–2500 m, plausibility, climatological limits, buddy check, SCT), stored in the `dqc` column of `ngcd_case_{var}_D.txt`.
```[cite: 1, 2, 3]

---

## Page 2: `Where-Are-the-Files.md`

```markdown
# Where Are the Files?

All operational runs execute as user **`klimatop`** on `ppi-r8login-b2` (SGE queue `operational-r8.q`, project `NVE-Flom`). Store B is the primary system; Store A mirrors the same layout under `/lustre/storeA/`.

## 1. Code, Environment & Credentials (Home)
| What | Path |
|---|---|
| `feedcase` git repo | `~klimatop/projects/r8/feedcase` |
| `uv` binary | `~/.local/bin/uv` |
| Shared `uv` env script | `~klimatop/etc/uv_env.sh` |
| Python 3.12 (managed by `uv`) | `~/.local/share/uv/python` |
| `uv` cache (prune monthly) | `~/.cache/uv` |
| Virtualenv (not committed) | `~klimatop/projects/r8/feedcase/.venv/` |
| Frost v1 credentials (`chmod 600`) | `~klimatop/.config/case3/frost_curl.cfg` |
| Legacy CASE v2 code | `/home/klimatop/projects/r8/case_real_v2/` |
| Legacy CASE v2 wrapper | `/home/klimatop/scripts/r8/case/case2.sh` |

## 2. CASE v3 Output & Operations (Lustre)
Base root: **`/lustre/storeB/project/metkl/senorge2/case/case_real_v3/`**

| Subfolder / File | Purpose |
|---|---|
| `raw/hour01/%Y/%m/%d/` | Hourly files: `{frost_Norway,fmi_Finland,smhi_Sweden}_{EL}_%Y%m%d%H.txt` |
| `raw/day/%Y/%m/%d/` | Official daily files, window files (`_{HH}to{HH}_`), and `ecad_{group}_{EL}_%Y%m%d.txt` |
| `raw/month/%Y/` | Monthly files: `{prefix}_{EL}[_{HH}to{HH}]_%Y%m.txt` |
| `meta/` | Cached station lists and metadata |
| `run/` | Cycle lock files (`cycle_*.lock`) |
| `run/tmp/` | **`TMPDIR`** for SGE jobs and Python (never `/tmp`) |
| `log/%Y/%m/` | One log per job: `%Y%m%dT%H%M_<cycle>.log` (kept 90 days) |
| `log/sge/` | SGE stdout/stderr logs (e.g., `ecad_<step>_$R.log`) |
| `log/summary_%Y%m.txt` | One-line summary per cycle run |
| `log/ALERT_%Y%m%d.txt` | Alerts (e.g., 3 consecutive hourly runs with 0 stations) |
| `compare/%Y/%m/` | Nightly v2 vs. v3 comparison CSVs and `explain_D.{csv,txt}` |
| `copyv2/<run>/` | Provenance lists from `feedcase copyv2` history layer |
| `ecad/staging/<release>/` | Built ECA&D release before installation |
| `ecad/reports/` | Output of `feedcase ecad compare` |
| `ecad/backup/<release>/` | Replaced or removed ECA&D files from prior releases |

## 3. Upstream Archives, Static Helpers & Legacy Data (Lustre)
| What | Path |
|---|---|
| CASE v2 output (read-only) | `/lustre/storeB/project/metkl/senorge2/case/case_real_v2/raw/` |
| CASE v2 logs | `/lustre/storeB/project/metkl/senorge2/case/log/` |
| Monitor PNGs | `/lustre/storeB/project/metkl/senorge2/lab/case_monitor/*.png` |
| FMI station elevation list (TSV, read in place) | `/lustre/storeB/project/metkl/senorge2/case/etc/fmi_oper_list_of_stations.html` |
| DEM fallback (GMTED2010, MEPS 1 km grid) | `/lustre/storeB/project/metkl/senorge2/geoinfo/meps_gmted2010_1km_topo.nc` |
| ECA&D raw downloads | `/lustre/storeB/project/metkl/senorge2/ECA/ECA_<YYYYMMDD>/` |
| ECA&D active release symlink | `/lustre/storeB/project/metkl/senorge2/ECA/ECA_latest` |
| Manual tests & `pytest --basetemp` | `/lustre/storeB/project/metkl/senorge2/case/case3_test/` |

## 4. Key Repo Files (`~klimatop/projects/r8/feedcase/`)
* `config/case_v3_storeB.toml` (and `case_v3_storeA.toml` once deployed) — all paths, rules, and `[ecad.eleids]` guard.
* `sge/feedcase_cycle.sh` — SGE wrapper for operational cycles.
* `sge/feedcase_ecad.sh` — SGE wrapper for ECA&D `build`, `compare`, and `install`.
* `sge/feedcase_run.sh` — generic SGE runner.
* `sge/crontab_case_v3.txt` — reference copy of the CASE v3 crontab block.
* `docs/` — technical notes maintained alongside patches (`docs/frost.md`, `docs/ecad.md`).
```[cite: 1, 2, 3]
