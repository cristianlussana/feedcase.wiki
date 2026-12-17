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
