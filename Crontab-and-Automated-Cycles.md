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

Lock files live in `/lustre/storeB/project/metkl/senorge2/case/case_real_v3/run/` (`cycle_*.lock`). Before starting, a cycle checks for an active lock in its group; if one exists, the new job logs `skipped` and exits cleanly.

### Lock Groups
Cycles are grouped by **which output files they write to**, so two jobs never modify the same files at the same time:
* **`hourly` + `catchup`:** Share one lock. Both download sub-daily observations and aggregate touched days into the same `raw/hour01/` and `raw/day/` files. Because `hourly` runs every 15 minutes, a slow 72-hour `catchup` run could otherwise overlap with it.
* **`daily` + `dailylate`:** Share one lock. Both write official daily values to `raw/day/`, preventing a 14-day `dailylate` run from colliding with a morning `daily` run.
* **`monthly`:** Has its own lock. It only reads `raw/day/` and writes to `raw/month/`, so it does not block or get blocked by download cycles.

### Why It Matters
* **Prevents corrupted files:** Stops two processes from writing to the same `.txt` file on Lustre simultaneously (avoiding truncated files, mixed lines, or overwritten updates).
* **Protects upstream APIs:** If Frost, FMI, or SMHI is slow, skipping overlapping runs prevents queued jobs from piling up and hammering the APIs.
* **Harmless to skip:** Any missed observations are automatically picked up by the next `hourly` or `catchup` cycle.

### Stale-Lock Recovery (75 min)
If a job is killed abruptly (e.g., node crash or hitting the SGE limit), it may leave its `cycle_*.lock` file behind. Because SGE's walltime limit (`h_rt`) is **1 hour**, any lock older than **75 minutes** cannot belong to a live job—`feedcase` logs it as stale, removes it, and runs normally.

## 3. Useful Crontab Commands

```bash
# View klimatop's active crontab
crontab -l

# Compare with the repo reference copy
diff -u <(crontab -l | grep feedcase) ~/projects/r8/feedcase/sge/crontab_case_v3.txt

# Run a cycle manually (outside cron)
cd ~/projects/r8/feedcase
qsub sge/feedcase_cycle.sh hourly
```

