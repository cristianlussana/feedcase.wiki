# Time Conventions

All timestamps are **UTC**. CASE v3 enforces **one time convention** for every provider and element (= the MET/Frost convention):

| Element | Period of day `D` (UTC) | Labelled as |
|---|---|---|
| `RR` | `D−1 06:00` → `D 06:00` | `D` (end day) |
| `TAMRR` | `D−1 06:00` → `D 06:00` | `D` (end day) |
| `TAN`, `TAX` | `D−1 18:00` → `D 18:00` | `D` (end day) |
| `TAM` | `D 00:00` → `D+1 00:00` | `D` (calendar day) |

## Provider Shifts
| Provider | Element | Native period / stamp | Shift applied in CASE v3 |
|---|---|---|---|
| **Frost v1** | `RR` (`P1D`) | stamped `D 06:00Z` | none |
| **Frost v1** | `TAM` (`P1D`) | stamped `D 23:00Z` | none |
| **FMI** | `rrday` | `D 07..D+1 06` (start day) | **`+1 day`** (`rrday` of `D` → `RR` of `D+1`) |
| **FMI** | `tday`, `tmin`, `tmax` | calendar / `18→18` end day | none |
| **SMHI** | `5` (daily precip) | `D 06:00 → D+1 06:00` (`ref = D`) | **`+1 day`** (`ref` `D` → `RR` of `D+1`) |
| **SMHI** | `2`, `19`, `20` | calendar / `18→18` end day | none |

## Daily Windows from Hourly Files
Hours are **start and end inclusive** (24 hourly files):
* **`06to06`**: `D−1 07` … `D 06` → labelled **`D`** (end day).
* **`18to18`**: `D−1 19` … `D 18` → labelled **`D`** (end day).
* **`00to00`**: `D 01` … `D+1 00` → labelled **`D`** (the day itself).
