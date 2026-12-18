# Troubleshooting & FAQ

* **System `python3` fails with `AttributeError: ... fromisoformat`:** PPI's default `python3` is 3.6. Always invoke via `uv run --frozen` (or `sge/feedcase_cycle.sh`).
* **Lustre OST read-only (`Read-only file system` / `Input/output error`):** Happened on storeB OST 617 on 13 Dec 2026. CASE v3 is immune because it writes `.part` and atomically renames.
* **Frost v1 HTTP 401 on a single request:** Transient auth hiccup; retried once via `[http] auth_retries = 1`. If every request returns 401, check `~klimatop/.config/case3/frost_curl.cfg` (`chmod 600`).
* **Frost v1 HTTP 503 or cut-off response:** Retried with backoff (30/60/120 s, max 5 tries). Keep manual backfill requests to **≤ 1 day**.
* **`itemlimit` in Frost v1:** Never use it—it truncates silently with no warning.
* **SMHI elevation looks like `2.0` m:** You read `station.height` from per-station `data.json` (sensor height above ground) instead of `station.json`.
* **`ValueError: … header is not 'sourceId;lon;lat;z;value'`:** an existing station file has a wrong first line. Look at it with `head -2 <file> | cat -A` and compare with the CASE v2 file of the same name. Empty (0-byte) files are read as "no stations" since patch 0021.
* **`tail -1` with several files fails** (`option used in invalid context`): use `tail -n1 <files>` or `grep -H "end: exit" <logs>`.
* **ECA&D build stops with `"ELEID guard"`:** Upstream added an ELEID or changed its description. Inspect `elements.txt` and add it to `[ecad.eleids]` in `config/case_v3_storeB.toml`.
