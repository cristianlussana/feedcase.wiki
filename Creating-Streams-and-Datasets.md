# Creating Streams & Datasets (Aggregation & NGCD Prep)

## 1. Hourly → Daily Window Files
Recomputed from the merged `raw/hour01/` files on disk whenever an hour in the window changes[cite: 1].

Per-station algorithm (`frac = 0.9`, i.e., **≥ 22 of 24** valid values):
1. Read the 24 hourly values (missing file/station → `NaN`).
2. `RR` / `RR010` only: `-1` → `0`.
3. **Single-gap filling:** a missing value whose two neighbours are both valid becomes their mean (first/last hour never filled; applied to precipitation too).
4. If valid count `n < 22` → missing; else apply `mean`, `max`, `min`, or `sum`.
5. Round to **3 decimals**; skip stations with missing result; skip file if empty[cite: 1].

*(Note: CASE v2's R script had a recycling bug that dropped any station with 22–23 values if even one station in the file failed. `feedcase` defaults to the intended `frac_rule = "per_station"`; `"casev2"` is kept for byte-identity checks[cite: 1].)*

Products per provider:
* **`frost_Norway`:** `06to06` (`TAMRR`, `TAXRR`, `TANRR`, `RR` + `010` versions); `18to18` (`TAX`, `TAN` + `010`); `00to00` (`TAM`, `TAM010`)[cite: 1].
* **`fmi_Finland` / `smhi_Sweden`:** `06to06` (`TAMRR`, `TAXRR`, `TANRR`, `RR`); `18to18` (`TAX`, `TAN`); `00to00` (`TAM`)[cite: 1].

## 2. Daily → Monthly Files
Built locally by the `monthly` cycle (`01:30 UTC`) for previous and current month, or manually[cite: 1]:
```bash
uv run --frozen feedcase monthly --config config/case_v3_storeB.toml --from 2026-11 --to 2026-12
```[cite: 1]
* **Functions:** `RR*` = sum (needs **every day** of the month); `TAM*` = mean, `TAX*` = max, `TAN*` = min (**≥ 90 %** of days)[cite: 1].
* `-1` → `0`, no gap filling, rounded to **1 decimal** (half up), coordinates from first day[cite: 1].

## 3. Downstream: NGCD Prep (Planned in `feedcase`)
NGCD prep combines CASE day files (with `prid` priority order) and runs spatial/climatological QC (`titan.r` → `titanlib`) to produce `ngcd_case_{var}_D.txt` (`sourceId;lat;lon;elev;value;prid;dqc`) in `case_real_v3/ngcd/...`[cite: 3]:
* **TG (`06→06`):** day `D` `TAMRR` + day `D−1` `TAM` / `TAM_00to00` / `ecad_*_TG`[cite: 3].
* **TN / TX (`18→18`):** day `D` `TAN`/`TAX`, `18to18`, `ecad_*_TN/TX`[cite: 3].
* **RR (`06→06`):** day `D` `RR`, `RR_06to06` (and `seNorge_2018` QC file for Frost window) + day `D−1` `ecad_{SE,FI,others}_RR` (`ecad_Norway_RR` excluded)[cite: 3].
