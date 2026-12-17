# History & Decisions

## Key Design Decisions (11–15 Dec 2026)
* **Python + `uv`**, repo `cristianlussana/feedcase`, running as `klimatop` on `operational-r8.q`[cite: 1].
* **No `/tmp` anywhere** — all temp files, logs, staging, and `pytest --basetemp` stay on Lustre[cite: 1].
* **Store B first, then Store A**; CASE v2 and v3 run in parallel for months[cite: 1].
* **Everything runs on PPI** (SMHI workstation `driver.sh` retired)[cite: 1].
* **Values as close to CASE v2 as possible**; always merge writes; `frac_rule = "per_station"` default[cite: 1].
* **One time convention** across Frost, FMI, SMHI (`RR` +1 day shift for FMI/SMHI)[cite: 1].
* **History:** `copyv2` (CASE v2 gaps) + SMHI `corrected-archive` + Frost/FMI later + ECA&D 1957+ (later 1850+)[cite: 1, 3].

## Patch Log (`0001`–`0019`)
| Patch | Date | Summary |
|---|---|---|
| `0001` | 12 Dec 2026 | Skeleton: `uv` project, TOML config, byte-compatible writer, atomic merge (35 tests) |
| `0002` | 12 Dec 2026 | Aggregation port of `case_realtime_postproc.R`; 77 ref files byte-identical (47 tests) |
| `0003` | 12 Dec 2026 | `frac_rule = "per_station"` default (48 tests) |
| `0004` | 12 Dec 2026 | FMI & SMHI downloads, HTTP retries, DEM fallback (67 tests) |
| `0005` | 12 Dec 2026 | Frost v1 download, `ranked` + `base` fill, half-up rounding for `PT10M` precip (73 tests) |
| `0006` | 12 Dec 2026 | `TAX`/`TAN` `PT10M` fallback; 24-h catch-up requests (75 tests) |
| `0007` | 12 Dec 2026 | Operational cycles, locks, logs, alerts, `sge/feedcase_cycle.sh`, crontab (85 tests) |
| `0008` | 12 Dec 2026 | SMHI `latest-day` catch-up once daily at 00:40 UTC |
| `0009` | 13 Dec 2026 | Hourly base-first (daily ranked-first); `feedcase compare` (91 tests) |
| `0010` | 13 Dec 2026 | `compare` fixes (skip `ecad_*`, `\n` endings) + `--explain` (94 tests) |
| `0011` | 13 Dec 2026 | `[compare.known_missing]` per-element lists (95 tests) |
| `0012` | 14 Dec 2026 | Monthly aggregations + `01:30 UTC` cycle (100 tests) |
| `0013` | 14 Dec 2026 | Retry one-off Frost HTTP 401 (`auth_retries = 1`) (101 tests) |
| `0014` | 14 Dec 2026 | SMHI `corrected-archive` (`--elements`, `--stations`) (104 tests) |
| `0015` | 14 Dec 2026 | `feedcase ecad build \| compare \| install`, ELEID guard (109 tests) |
| `0016`–`0017` | 15 Dec 2026 | Retry cut-off responses; `prefer_hourly_elements` ranked for `RR_1`/`RR_010` (111 tests) |
| `0018` | 15 Dec 2026 | `sge/feedcase_ecad.sh` (ECA&D release `20260812` installed: 1 487 735 files) |
| `0019` | 15 Dec 2026 | `feedcase copyv2`, `ecad install` guard fix, `sge/feedcase_run.sh` (116 tests)[cite: 1, 3] |
