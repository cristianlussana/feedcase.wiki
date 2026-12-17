# Recipe: Gap Repair & Backfill

## 1. Automatic Catch-up
* Every `catchup` cycle (00:40, 06:40, 12:40, 18:40 UTC) re-downloads the **last 72 h** for Frost v1 and FMI, and checks for missing hourly files over the last 7 days[cite: 1].
* SMHI runs `latest-day` per active station in the **00:40** catch-up only[cite: 1].
* Every `dailylate` cycle (00:25 UTC) re-downloads official daily values for the **last 14 days**[cite: 1].

## 2. Manual Gap Repair
Run via `sge/feedcase_run.sh` (or `uv run --frozen feedcase ...` for small jobs):
* **Frost v1:** max **1 day per request** (3 days returns 503)[cite: 1].
* **FMI:** ≤ 24 h per hourly request (144 h took 383 s); up to 1 year per daily request[cite: 1].
* **SMHI:** `latest-months` for gaps of 1 day to ~4 months; `corrected-archive` for older gaps (supports `--elements` and `--stations`)[cite: 1].
* Re-run aggregation for touched days and monthly for touched months after filling gaps[cite: 1].

```bash
# Example: backfill via CLI
uv run --frozen feedcase backfill --config config/case_v3_storeB.toml \
  --provider frost --from 2026-12-01 --to 2026-12-02
```[cite: 1]

## 3. History Layering (Back to 1957 / 1850)
Layer order agreed 15 Dec 2026[cite: 1]:
1. **`feedcase copyv2`** — copies CASE v2 Frost/FMI/SMHI files into `case_real_v3` where CASE v3 has no file of that name (provenance lists saved in `case_real_v3/copyv2/<run>/`)[cite: 1].
2. **SMHI pre-2026** — `corrected-archive` (official daily and hourly)[cite: 1].
3. **Frost / FMI historical re-downloads** — later, per period, after checking stamp-hour and level changes (e.g., Frost v1 1960–2000 daily precip was stamped `18:00Z` vs `06:00Z` in 2026)[cite: 1].
4. **ECA&D 1850–1956** — same release workflow as 1957+[cite: 1, 3].
