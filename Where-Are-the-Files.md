# Where Are the Files?

All operational runs execute as user **`klimatop`** on `ppi-r8login-b2` (SGE queue `operational-r8.q`, project `NVE-Flom`). Store B is the primary system and the only one running so far; Store A (planned) will mirror the same layout under `/lustre/storeA/`.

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
```

