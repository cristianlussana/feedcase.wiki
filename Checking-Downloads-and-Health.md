# Recipe: Checking Downloads & Health

Quick copy-paste commands to check whether CASE v3 is running cleanly, catch missing data, and inspect failures.

```bash
V3=/lustre/storeB/project/metkl/senorge2/case/case_real_v3
TODAY=$(date -u +%Y%m%d)
YM=$(date -u +%Y%m)
YMD=$(date -u +%Y/%m/%d)
```

## 1. Check Running / Queued Jobs

```bash
qstat -u klimatop
```

## 2. Check the Monthly Summary Log

Every cycle appends one summary line (start/end, requests, retries, failures, files written, station counts):

```bash
tail -n 30 $V3/log/summary_${YM}.txt
```

## 3. Check Alerts

If a provider/element (`TA`, `UU`, `PR`, `FF`, `DD`, `RR_1`) returns **0 stations in 3 consecutive hourly runs**, an alert is written:

```bash
ls -lt $V3/log/ALERT_*.txt | head
cat $V3/log/ALERT_${TODAY}.txt 2>/dev/null || echo "No alerts today."
```

## 4. Inspect Individual Job & SGE Logs

```bash
# Most recent cycle logs
ls -lt $V3/log/$(date -u +%Y/%m)/ | head -n 15

# Tail the latest SGE output
tail -n 40 $(ls -t $V3/log/sge/* | head -n 1)

# Search today's logs for errors or retries
grep -iE "error|retry|failed|401|503|stale|skipped" $V3/log/$(date -u +%Y/%m)/${TODAY}T*.log
```

## 5. Check Downloaded Files & Station Counts

```bash
# Count files written today
echo "hour01: $(ls $V3/raw/hour01/$YMD/*.txt 2>/dev/null | wc -l)"
echo "day:    $(ls $V3/raw/day/$YMD/*.txt 2>/dev/null | wc -l)"

# Quick line counts (stations + 1 header line) for latest hour
H=$(date -u -d "1 hour ago" +%Y%m%d%H)
HD=$(date -u -d "1 hour ago" +%Y/%m/%d)
wc -l $V3/raw/hour01/$HD/*_${H}.txt
```

## 6. Check Nightly v2 vs. v3 Comparison

`dailylate` writes comparison reports for **D−2** and **D−7**:

```bash
ls -lt $V3/compare/$(date -u +%Y/%m)/ | head -n 10
cat $(ls -t $V3/compare/$(date -u +%Y/%m)/compare_*.txt | head -n 1)
```

## 7. Other Monitoring

* **Plots (currently CASE v2):** `/home/klimatop/scripts/r8/case/case2_plot_numdata.sh` runs every 5 hours (`0 */5 * * *` under `klimatop`), calling `/home/klimatop/projects/r8/case_real_v2/source/case_plot_numdata.r` on `case_real_v2/raw/{day,hour01}` → `/lustre/storeB/project/metkl/senorge2/lab/case_monitor/*.png`. *(Not yet switched to `case_real_v3`.)*
* **Missing-file checks:** `finis` (`finis_endofday` / `finis_halfday`) still checks CASE v2 only. *(CASE v3 not added yet.)*
````
