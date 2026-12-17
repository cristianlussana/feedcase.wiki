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
```

---

### `Crontab-and-Automated-Cycles.md`

```markdown
# Crontab & Automated Cycles

CASE v3 runs under user **`klimatop`** via SGE (`operational-r8.q`, project `NVE-Flom`, 5G memory, 1 h walltime). Each cron line submits **one** qsub job via `sge/feedcase_cycle.sh`, which loads `uv` + Python 3.12 (`uv run --frozen`), sets `TMPDIR` on Lustre, and runs `feedcase cycle <name>`.

Unlike CASE v2 (~41 qsub jobs/hour), CASE v3 runs ~5 jobs/hour.

## 1. Reference Crontab (`sge/crontab_case_v3.txt`)

| Cycle | Cron (UTC) | What it downloads / runs |
|---|---|---|
| `hourly` | `4,19,34,49 * * * *` | **Frost v1:** H, H−1, H−2 (instant + PT10M precip H−3..H + `TAX_1`/`TAN_1`). **FMI:** H−2..H in one 10-min request. **SMHI:** `latest-hour` (7 parameters). Then aggregates touched days. |
| `catchup` | `40 0,6,12,18 * * *` | **Frost v1:** last 72 h (3 × 1-day requests). **FMI:** last 72 h (3 × 24-h requests). **SMHI:** per-station `latest-day` (~1200 req) at **00:40 only** (`smhi_catchup_hours = [0]`). Aggregates touched days. |
| `daily` | `25 6-12,18-20 * * *` | **Frost v1:** official daily D, D−1, D−2 (RR, TAM ranked+base, TAN_12/TAX_12). **FMI:** daily D−3..D. **SMHI:** official daily (2, 5, 19, 20) `latest-day` at 07:25, 12:25, 20:25 only. |
| `dailylate` | `25 0 * * *` | Official daily values for the last 14 days (Frost v1, FMI). Also runs nightly `feedcase compare` (D−2 and D−7) and prunes logs older than 90 days. |
| `monthly` | `30 1 * * *` | Local only (no downloads): builds monthly files for the previous and current month from `raw/day/`. |

*(PPI's system clock is UTC. Daily hours match CASE v2 because `seNorge_2018` reads CASE files at 08:35/08:45 and 19:35.)*

## 2. Locks & Concurrency
Lock files live in `/lustre/storeB/project/metkl/senorge2/case/case_real_v3/run/`:
* **`hourly` + `catchup`** share one lock group (`cycle_*.lock`).
* **`daily` + `dailylate`** share one lock group.
* **`monthly`** has its own lock.

If a previous run in the same group is still active, the new job logs `skipped` and exits cleanly. A lock older than **75 min** is treated as stale (since SGE `h_rt` is 1 h), logged, and removed.

## 3. Useful Crontab Commands
```bash
# View klimatop's active crontab
crontab -l

# Compare with the repo reference copy
diff -u <(crontab -l | grep feedcase) ~/projects/r8/feedcase/sge/crontab_case_v3.txt

# Run a cycle manually (outside cron)
cd ~/projects/r8/feedcase
qsub sge/feedcase_cycle.sh hourly
