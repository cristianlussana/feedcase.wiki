# Recipe: Downloading by Source (Frost v1, FMI, SMHI)

Use `feedcase download` for manual fetches or debugging. All writes merge with existing files.

## 1. Frost v1 (`frost_Norway`)
* **Endpoint:** `https://frost-rc.met.no/api/v1/` (`obs/ranked/get` and `obs/base/get`).
* **Area:** polygon lon 4–34, lat 54–72, `levels=all`, `qualitycodes=all`, explicit `elementids` (never `elementcodes`, never `itemlimit`—it truncates silently).
* **Selection:** sensor `0` and standard level only (`200 cm` for TA, UU, extremes, precip; `1000 cm` for wind; none for PR). Quality kept: `{0, 1, 2, 5, 6, missing}`.
* **Series preference:** hourly uses **base-by-typeid first, then ranked**, except `RR_1` and `RR_010` which prefer **ranked**. Daily uses **ranked first**.
* **Limits:** Frost v1 serves **no SE/FI observations**. Upper request limit ≈ **1 day × all hourly elements** (3 days returns HTTP 503). Requests run sequentially (1 at a time).

| CASE code | Tier | Frost v1 `elementid` / rule |
|---|---|---|
| `TA`, `TA_010` | `hour01` | `air_temperature` (1-min series; value at `HH:00`) |
| `UU`, `PR` | `hour01` | `relative_humidity`, `air_pressure_at_sea_level` (`HH:00`) |
| `FF`, `DD`, `FG`, `DG` | `hour01` | `wind_speed`, `wind_from_direction`, `wind_speed_of_gust`, `wind_from_direction_of_gust` |
| `RR_1` | `hour01` | `sum(precipitation_amount PT1H)`; else sum of six `PT10M` rounded half-up to 0.1 first (≥5 of 6, qcode 2) |
| `RR_010` | `hour01` | sum of six `PT10M` rounded half-up to 0.1 first (≥5 of 6, qcode 2) |
| `TAX_1`, `TAN_1` | `hour01` | `max/min(air_temperature PT1H)` (new in CASE v3) |
| `RR` | `day` | `sum(precipitation_amount P1D)` stamped `D 06:00Z` (`−1` → `0`) |
| `TAM` | `day` | `mean(air_temperature P1D)` stamped `D 23:00Z` (ranked → base → hourly mean TA) |
| `TAN`, `TAX` | `day` | `min/max(air_temperature PT12H)` at `06Z` & `18Z` (both required); fallback `PT10M` extremes 18:00 < t ≤ 18:00 (≥130/144) |
| `TAMRR` | `day` | mean of hourly `TA` `07→06` UTC, labelled `D` |

## 2. FMI (`fmi_Finland`)
* **Endpoint:** `https://opendata.fmi.fi/wfs?request=GetFeature&storedquery_id=...` (HTTPS, no key), `bbox=19.09,59.3,31.59,70.13`.
* **Hourly:** `fmi::observations::weather::multipointcoverage` (keep minute `00` only) — `t2m`→`TA`, `r_1h`→`RR_1`, `ws_10min`→`FF`, `wd_10min`→`DD`, `wg_10min`→`FG`, `rh`→`UU`, `p_sea`→`PR`. Max 168 h per request; keep catch-up ≤ 24 h.
* **Daily:** `fmi::observations::weather::daily::multipointcoverage` — `rrday` (**+1 day shift** → `RR`), `tday`→`TAM`, `tmin`→`TAN`, `tmax`→`TAX`. `1 year` in one request works.
* **Rules:** `NaN` → missing, qcode `0` (all kept), **`RR`/`RR_1 = -1` → `0`**.
* **Elevations (`z`):** read from `.../case/etc/fmi_oper_list_of_stations.html` (tab-separated file); fallback to `meps_gmted2010_1km_topo.nc` (nearest cell ≤ 2 km, flagged).

## 3. SMHI (`smhi_Sweden`)
* **Endpoint:** `https://opendata-download-metobs.smhi.se/api/version/1.0/parameter/{id}/...` (up to 4 parallel requests).
* **Hourly parameters:** `1`→`TA`, `3`→`DD`, `4`→`FF`, `6`→`UU`, `7`→`RR_1`, `9`→`PR`, `21`→`FG`.
* **Official daily parameters (new in CASE v3):** `2`→`TAM` (no shift), `5`→`RR` (**+1 day shift**), `19`→`TAN` (no shift), `20`→`TAX` (no shift).
* **Periods:**
  * `station-set/all/period/latest-hour` — hourly only (7 requests).
  * `latest-day` — per active station (~1200 hourly / ~1260 daily requests).
  * `latest-months` — gaps of 1 day to ~4 months.
  * `corrected-archive` — CSV per station, older than ~3 months.
* **Quality kept:** `G`, `Y`, missing (`R` dropped).
* **Elevation trap:** always take `z` from `station.json` / `station-set/all`—in per-station `data.json`, `station.height` is sensor height above ground (2.0 m), not elevation.

```bash
# Example: manual SMHI catch-up for selected days
cd ~/projects/r8/feedcase
uv run --frozen feedcase download --config config/case_v3_storeB.toml \
  --provider smhi --what hourly --period latest-months --from 2026-12-09 --to 2026-12-11
```
