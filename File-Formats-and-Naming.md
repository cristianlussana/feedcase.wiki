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

Because multiple cycles (`hourly`, `catchup`, `daily`, `dailylate`) update overlapping time windows while downstream jobs read the same `.txt` files on Lustre, `feedcase` never overwrites an existing output file in place.

1. **Merge by `sourceId`:** If the target file already exists, existing rows are loaded and merged with the newly fetched rows. New values update matching stations, while previously saved stations absent from the new response are preserved (preventing partial API outages from wiping out good data).
2. **Write to a temp file in the same directory:** The complete merged output is written to a temporary file on Lustre next to the target file (never in `/tmp`, so the final rename stays on the same filesystem).
3. **Atomic replace:** Once closed and flushed, the temp file is renamed over the target file (`os.replace`). Downstream readers always see either the complete previous file or the complete new file—never a truncated or half-written one.
