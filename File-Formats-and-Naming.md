# File Formats & Naming

All CASE v3 files are **byte-compatible with CASE v2**[cite: 1]:
* Plain text, `;`-separated, header `sourceId;lon;lat;z;value`, no quotes, `.` decimal[cite: 1].
* `sourceId` prefixes: `METSN<id>:0` (Frost), `FMI<id>:fmi` (FMI), `SMHI<id>` (SMHI), `ECA<souid>` (ECA&D)[cite: 1, 3].

## 1. Folders & File Names
| Tier | Folder | File name pattern |
|---|---|---|
| Hourly | `raw/hour01/%Y/%m/%d/` | `{frost_Norway,fmi_Finland,smhi_Sweden}_{EL}_%Y%m%d%H.txt` |
| Daily (official) | `raw/day/%Y/%m/%d/` | `{frost_Norway,fmi_Finland,smhi_Sweden}_{EL}_%Y%m%d.txt` |
| Daily (window) | `raw/day/%Y/%m/%d/` | `{prefix}_{EL}_{HH}to{HH}_%Y%m%d.txt` |
| Daily (ECA&D) | `raw/day/%Y/%m/%d/` | `ecad_{Norway,Sweden,Finland,others}_{TG,TX,TN,RR}[ELEID]_%Y%m%d.txt` |
| Monthly | `raw/month/%Y/` | `{prefix}_{EL}[_{HH}to{HH}]_%Y%m.txt`[cite: 1, 2] |

## 2. Rounding Rules
* **Frost v1 hourly:** `TA`, `PR`, `FF`, `FG`, `RR` → **1 decimal**; `UU`, `DD`, `DG` → **0 decimals** (half up after stripping float32 noise)[cite: 1].
* **Aggregations:** daily window files → **3 decimals**; monthly files → **1 decimal** (half up)[cite: 1].
* **ECA&D:** `z` integer, `lon`/`lat` 6 decimals, `value` **2 decimals**, never scientific notation[cite: 3].

## 3. Atomic Merge Write Policy
Every write **merges** with the existing file (never blindly overwrites)[cite: 1]:
1. Read existing file (if any) and merge by `sourceId` (newest value and coordinates win; old-only stations are kept)[cite: 1].
2. Write to `<name>.txt.part` in the same folder[cite: 1].
3. Commit with atomic `os.replace` (stays on the same Lustre filesystem; immune to read-only OST overwrite failures)[cite: 1].
