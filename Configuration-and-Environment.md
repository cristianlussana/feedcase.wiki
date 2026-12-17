# Configuration & Environment

`feedcase` runs in Python 3.12 managed by **`uv`** (no system Python 3.6, no `rgdal`/`sp`, no pandas)[cite: 1].

> **No `/tmp` rule (11 Dec 2026):** Never write anything to `/tmp`. Always set `TMPDIR` on Lustre, pass `--basetemp` on Lustre for `pytest`, and let the code write `.part` files next to the final file before atomic `os.replace`[cite: 1].

## 1. Python Environment (`uv`)
| Item | Path / Value |
|---|---|
| `uv` binary | `~/.local/bin/uv` (v0.13.15) |
| Python | 3.12.16 (`~/.local/share/uv/python`, pinned in `.python-version`) |
| Shared env script | `~klimatop/etc/uv_env.sh` (`PATH`, `TMPDIR` on Lustre, `UV_LINK_MODE=copy`) |
| Dependencies | `requests`, `numpy`, `netCDF4` (dev: `pytest`) |
| Cache | `~/.cache/uv` (run `uv cache prune` monthly)[cite: 1] |

Common commands:
```bash
# Run tests (basetemp on Lustre via pytest config)
cd ~/projects/r8/feedcase
uv run pytest

# Operational / cron invocation (never resolves or downloads)
uv run --frozen --project ~/projects/r8/feedcase feedcase cycle hourly

# Explicit dependency update (test & commit as patch)
uv lock --upgrade && uv sync
```[cite: 1]

## 2. Config File (`config/case_v3_storeB.toml`)
All store paths, provider settings, aggregation rules, and guards live in TOML (parsed with stdlib `tomllib`)[cite: 1, 2]. Store A mirrors Store B with its own `case_v3_storeA.toml`, cron, locks, and logs[cite: 1].

Key sections:
* **`[paths]`** — root under `/lustre/store{A,B}/project/metkl/senorge2/case/case_real_v3/`. Override temporarily with `--path root=...`[cite: 1].
* **`[http]`** — timeouts, retries, `auth_retries = 1` (for one-off Frost 401s)[cite: 1].
* **`[frost]`** — base URL (`https://frost-rc.met.no/api/v1/`), polygon, `prefer_hourly_elements = {RR_1 = "ranked", RR_010 = "ranked"}`[cite: 1].
* **`[fmi]` / `[smhi]` / `[dem]`** — endpoints, FMI station list path, GMTED2010 DEM path[cite: 1].
* **`[aggregate]`** — `frac_rule = "per_station"` (default) or `"casev2"` (reproduces legacy R quirk for byte-identity tests)[cite: 1].
* **`[cycle]`** — e.g. `smhi_catchup_hours = [0]`[cite: 1].
* **`[compare.known_missing]`** — per-element lists of stations missing in Frost v1 (`all` applies to every element)[cite: 1].
* **`[ecad]` & `[ecad.eleids]`** — geographic box, country groups, and the ELEID guard (36 ELEIDs for the Nordic box, release 11 Nov 2026)[cite: 2, 3].

## 3. Credentials
Stored outside the repo in `~klimatop/.config/case3/frost_curl.cfg` (`chmod 600`)[cite: 1]. Never log credentials or pass them on the command line[cite: 1]. FMI and SMHI require no API keys[cite: 1].
