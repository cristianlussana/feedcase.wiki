# File Formats & Naming

All CASE v3 files are **byte-compatible with CASE v2**:
* Plain text, `;`-separated, header `sourceId;lon;lat;z;value`, no quotes, `.` decimal.
* `sourceId` prefixes: `METSN<id>:0` (Frost), `FMI<id>:fmi` (FMI), `SMHI<id>` (SMHI), `ECA<souid>` (ECA&D).

## 1. Folders & File Names
| Tier | Folder | File name pattern |
|---|---|---|
| Hourly | `raw/hour01/%Y/%m/%d/` | `{frost_Norway,fmi_Finland,smhi_Sweden}_{EL}_%Y%m%d%H.txt` |
| Daily (official) | `raw/day/%Y/%m/%d/` | `{frost_Norway,fmi_Finland,smhi_Sweden}_{EL}_%Y%m%d.txt` |
| Daily (window) | `raw/day/%Y/%m/%d/` | `{prefix}_{EL}_{HH}to{HH}_%Y%m%d.txt` |
| Daily (ECA&D) | `raw/day/%Y/%m/%d/` | `ecad_{Norway,Sweden,Finland,others}_{TG,TX,TN,RR}[ELEID]_%Y%m%d.txt` |
| Monthly | `raw/month/%Y/` | `{prefix}_{EL}[_{HH}to{HH}]_%Y%m.txt` |

## 2. Rounding Rules
* **Frost v1 hourly:** `TA`, `PR`, `FF`, `FG`, `RR` → **1 decimal**; `UU`, `DD`, `DG` → **0 decimals** (half up after stripping float32 noise).
* **Aggregations:** daily window files → **3 decimals**; monthly files → **1 decimal** (half up).
* **ECA&D:** `z` integer, `lon`/`lat` 6 decimals, `value` **2 decimals**, never scientific notation.

## 3. Atomic Merge Write Policy
Every write **merges** with the existing file (never blindly overwrites):
1. Read existing file (if any) and merge by `sourceId` (newest value and coordinates win; old-only stations are kept).
2. Write to `<name>.txt.part` in the same folder.
3. Commit with atomic `os.replace` (stays on the same Lustre filesystem; immune to read-only OST overwrite failures).
