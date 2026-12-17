# CASE v2 vs v3 Comparison

CASE v2 and CASE v3 run side by side for months; CASE v2 is never modified[cite: 1]. The `dailylate` cycle runs `feedcase compare` nightly for **D−2** and **D−7**, writing CSV and summary text files to `case_real_v3/compare/%Y/%m/`[cite: 1].

## Running Manually
```bash
cd ~/projects/r8/feedcase

# Compare one day
uv run --frozen feedcase compare --config config/case_v3_storeB.toml --date 2026-12-12

# Query Frost v1 directly to classify "unknown" missing stations
uv run --frozen feedcase compare --config config/case_v3_storeB.toml --date 2026-12-12 --explain
```[cite: 1]

`--explain` labels each missing Frost station as: `present` (CASE v3 bug / late arrival), `no_location`, `too_few`, `qc_dropped`, `other_level_sensor`, `no_value`, `not_in_frost_v1`, or `not_checked` (`TAMRR`, window files)[cite: 1]. Results go to `explain_D.{csv,txt}`[cite: 1].

## Expected Differences (Not Errors)
* **Frost hourly:** no SE/FI stations (they come from FMI/SMHI), more Norwegian stations for `TA`/`UU`/`FF`/`DD`, `RR_1` filled from `PT10M`[cite: 1].
* **Frost daily:** `TAN`/`TAX` from 12-h values (+ `PT10M` fallback), `TAMRR` from hourly `TA`, `TAM` ranked → base → hourly[cite: 1].
* **SMHI:** Jan–Aug 2026 present in CASE v3 only; `smhi_Sweden` official daily files are new in CASE v3[cite: 1].
* **New files in v3 only:** `TAX_1`/`TAN_1` hourly, `raw/month/`[cite: 1].
* **Skipped by `compare`:** `ecad_*` files (compared separately by `feedcase ecad compare`)[cite: 1, 2].

## Unexpected Differences (Investigate)
* Any value difference for a common station in **FMI** or **SMHI** files[cite: 1].
* A CASE v2-only Norwegian station in a Frost file not listed in `[compare.known_missing]`[cite: 1].
* A daily window file that differs when its hourly input files match[cite: 1].
