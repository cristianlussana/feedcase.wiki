# Recipe: Gap Repair & Backfill

## 1. Automatic Catch-up
* Every `catchup` cycle (00:40, 06:40, 12:40, 18:40 UTC) re-downloads the **last 72 h** for Frost v1 and FMI. Older gaps are not detected automatically: repair them by hand (below).
* SMHI runs `latest-day` per active station in the **00:40** catch-up only.
* Every `dailylate` cycle (00:25 UTC) re-downloads official daily values for the **last 14 days**.

## 2. Manual Gap Repair
Run via `sge/feedcase_run.sh` (or `uv run --frozen feedcase ...` for small jobs):
* **Frost v1:** max **1 day per request** (3 days returns 503).
* **FMI:** ≤ 24 h per hourly request (144 h took 383 s); up to 1 year per daily request.
* **SMHI:** `latest-months` for gaps of 1 day to ~4 months; `corrected-archive` for older gaps (supports `--elements` and `--stations`).
* Re-run aggregation for touched days and monthly for touched months after filling gaps.

```bash
cd ~/projects/r8/feedcase; C=config/case_v3_storeB.toml
# Frost v1 hourly, 1-2 Dec 2026 (split into <= 1-day requests by feedcase)
uv run --frozen feedcase download --config $C --provider frost --what hourly --from 2026-12-01T00 --to 2026-12-02T23
# Frost v1 / FMI official daily values
uv run --frozen feedcase download --config $C --provider fmi --what daily --from 2026-12-01 --to 2026-12-02
# SMHI, older than ~3 months, some elements only
uv run --frozen feedcase download --config $C --provider smhi --what hourly --period corrected-archive \
  --from 2022-01-01T00 --to 2022-12-31T23 --elements UU RR_1
# then window files and monthly files of the touched days/months
uv run --frozen feedcase aggregate --config $C --from 2026-12-01 --to 2026-12-03
uv run --frozen feedcase monthly --config $C --from 2026-12
```
Long periods (more than a few days): as SGE jobs, `qsub -o $V3/log/sge/<name>.log sge/feedcase_run.sh <command> <options without --config>`;
chain jobs with `-N <name>` and `-hold_jid <name>`. The log ends with `end: exit 0`.

## 3. History Layering (Back to 1957 / 1850)
Layer order agreed 15 Dec 2026:
1. **`feedcase copyv2`** — copies CASE v2 Frost/FMI/SMHI files into `case_real_v3` where CASE v3 has no file of that name (provenance lists saved in `case_real_v3/copyv2/<run>/`).
2. **SMHI pre-2026** — `corrected-archive` (official daily and hourly).
3. **Frost / FMI historical re-downloads** — later, per period, after checking stamp-hour and level changes (e.g., Frost v1 1960–2000 daily precip was stamped `18:00Z` vs `06:00Z` in 2026).
4. **ECA&D 1850–1956** — same release workflow as 1957+.
