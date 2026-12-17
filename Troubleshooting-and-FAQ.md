# Troubleshooting & FAQ

* **System `python3` fails with `AttributeError: ... fromisoformat`:** PPI's default `python3` is 3.6[cite: 1]. Always invoke via `uv run --frozen` (or `sge/feedcase_cycle.sh`)[cite: 1].
* **Lustre OST read-only (`Read-only file system` / `Input/output error`):** Happened on storeB OST 617 on 13 Dec 2026[cite: 1]. CASE v3 is immune because it writes `.part` and atomically renames[cite: 1].
* **Frost v1 HTTP 401 on a single request:** Transient auth hiccup; retried once via `[http] auth_retries = 1`[cite: 1]. If every request returns 401, check `~klimatop/.config/case3/frost_curl.cfg` (`chmod 600`)[cite: 1].
* **Frost v1 HTTP 503 or cut-off response:** Retried with backoff (30/60/120 s, max 5 tries)[cite: 1]. Keep manual backfill requests to **≤ 1 day**[cite: 1].
* **`itemlimit` in Frost v1:** Never use it—it truncates silently with no warning[cite: 1].
* **SMHI elevation looks like `2.0` m:** You read `station.height` from per-station `data.json` (sensor height above ground) instead of `station.json`[cite: 1].
* **ECA&D build stops with `"ELEID guard"`:** Upstream added an ELEID or changed its description[cite: 2]. Inspect `elements.txt` and add it to `[ecad.eleids]` in `config/case_v3_storeB.toml`[cite: 2].
* **Push to `feedcase.wiki.git` fails with `no mutual signature supported`:** Old RSA SSH key[cite: 1]. Use an `ed25519` key or HTTPS with a personal access token (deploy keys cannot push to wikis)[cite: 1].
