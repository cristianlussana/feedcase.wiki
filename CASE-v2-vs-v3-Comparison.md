# CASE v2 vs v3 Comparison

CASE v2 and CASE v3 run side by side for months; CASE v2 is never modified. The `dailylate` cycle runs `feedcase compare` nightly for **D−2** and **D−7**, writing CSV and summary text files to `case_real_v3/compare/%Y/%m/`.

## Running Manually
```bash
cd ~/projects/r8/feedcase

# Compare one day (several days: --from D1 --to D2)
uv run --frozen feedcase compare --config config/case_v3_storeB.toml --from 2026-12-12

# Query Frost v1 directly to classify "unknown" missing stations
uv run --frozen feedcase compare --config config/case_v3_storeB.toml --from 2026-12-12 --explain
```

`--explain` labels each missing Frost station as: `present` (CASE v3 bug / late arrival), `no_location`, `too_few`, `qc_dropped`, `other_level_sensor`, `no_value`, `not_in_frost_v1`, or `not_checked` (`TAMRR`, window files). Results go to `explain_D.{csv,txt}`.

## Expected Differences (Not Errors)
* **Frost hourly:** no SE/FI stations (they come from FMI/SMHI), more Norwegian stations for `TA`/`UU`/`FF`/`DD`, `RR_1` filled from `PT10M`.
* **Frost daily:** `TAN`/`TAX` from 12-h values (+ `PT10M` fallback), `TAMRR` from hourly `TA`, `TAM` ranked → base → hourly.
* **SMHI:** Jan–Aug 2026 present in CASE v3 only; `smhi_Sweden` official daily files are new in CASE v3.
* **New files in v3 only:** `TAX_1`/`TAN_1` hourly, `raw/month/`.
* **Skipped by `compare`:** `ecad_*` files (compared separately by `feedcase ecad compare`).

## Unexpected Differences (Investigate)
* Any value difference for a common station in **FMI** or **SMHI** files.
* A CASE v2-only Norwegian station in a Frost file not listed in `[compare.known_missing]`.
* A daily window file that differs when its hourly input files match.
