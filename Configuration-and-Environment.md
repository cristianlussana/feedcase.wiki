# Configuration & Environment

`feedcase` runs in Python 3.12 managed by **`uv`** (no system Python 3.6, no `rgdal`/`sp`, no pandas).

> **No `/tmp` rule (11 Dec 2026):** Never write anything to `/tmp`. Always set `TMPDIR` on Lustre, pass `--basetemp` on Lustre for `pytest`, and let the code write `.part` files next to the final file before atomic `os.replace`.

## 1. Python Environment (`uv`)
| Item | Path / Value |
|---|---|
| `uv` binary | `~/.local/bin/uv` (v0.13.15) |
| Python | 3.12.16 (`~/.local/share/uv/python`, pinned in `.python-version`) |
| Shared env script | `~klimatop/etc/uv_env.sh` (`PATH`, `TMPDIR` on Lustre, `UV_LINK_MODE=copy`) |
| Dependencies | `requests`, `numpy`, `netCDF4` (dev: `pytest`) |
| Cache | `~/.cache/uv` (run `uv cache prune` monthly) |

Common commands:
```bash
# Run tests (basetemp on Lustre via pytest config)
cd ~/projects/r8/feedcase
uv run pytest

# Operational / cron invocation (never resolves or downloads)
uv run --frozen --project ~/projects/r8/feedcase feedcase cycle hourly

# Explicit dependency update (test & commit as patch)
uv lock --upgrade && uv sync
```

## 2. Config File (`config/case_v3_storeB.toml`)
All store paths, provider settings, aggregation rules, and guards live in TOML (parsed with stdlib `tomllib`). Store A is planned (not set up yet, Dec 2026): it will mirror Store B with its own `case_v3_storeA.toml`, cron, locks, and logs.

Key sections:
* **`[paths]`** — root under `/lustre/store{A,B}/project/metkl/senorge2/case/case_real_v3/`. Override temporarily with `--path root=...`.
* **`[http]`** — timeouts, retries, `auth_retries = 1` (for one-off Frost 401s).
* **`[frost]`** — base URL (`https://frost-rc.met.no/api/v1/`), polygon, `prefer_hourly_elements = {RR_1 = "ranked", RR_010 = "ranked"}`.
* **`[fmi]` / `[smhi]` / `[dem]`** — endpoints, FMI station list path, GMTED2010 DEM path.
* **`[aggregate]`** — `frac_rule = "per_station"` (default) or `"casev2"` (reproduces legacy R quirk for byte-identity tests).
* **`[cycle]`** — e.g. `smhi_catchup_hours = [0]`.
* **`[compare.known_missing]`** — per-element lists of stations missing in Frost v1 (`all` applies to every element).
* **`[ecad]` & `[ecad.eleids]`** — geographic box, country groups, and the ELEID guard (36 ELEIDs for the Nordic box, release 11 Nov 2026).

## 3. Credentials
Stored outside the repo in `~klimatop/.config/case3/frost_curl.cfg` (`chmod 600`). Never log credentials or pass them on the command line. FMI and SMHI require no API keys.
