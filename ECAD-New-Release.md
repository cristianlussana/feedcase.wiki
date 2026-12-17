# Recipe: ECA&D New Release

Result: `ecad_{Norway,Sweden,Finland,others}_{TG,TX,TN,RR}[ELEID]_YYYYMMDD.txt` in `case_real_v3/raw/day/%Y/%m/%d`, same names and format as CASE v2[cite: 2]. Details: `docs/ecad.md` in the `feedcase` repo[cite: 2].

## 1. Download and Unpack (Lustre, never `/tmp`)
```bash
cd /lustre/storeB/project/metkl/senorge2/ECA
mkdir ECA_new && cd ECA_new
U=[https://knmi-ecad-assets-prd.s3.amazonaws.com/download](https://knmi-ecad-assets-prd.s3.amazonaws.com/download)
for v in tg tx tn rr; do wget -q $U/ECA_nonblend_$v.zip; done
wget -q \$U/ECA_all_stations.txt && mv ECA_all_stations.txt stations.txt
for v in tg tx tn rr; do unzip -q ECA_nonblend_$v.zip -d${v^^}; done
R=\$(grep -o '[0-9][0-9]-[0-9][0-9]-[0-9]\{4\}' TG/date_timestamp.txt | head -1 | awk -F- '{print \$3\$2\$1}')
echo "release \$R"
cd .. && mv ECA_new ECA_\$R && ln -sfn ECA_\$R ECA_latest
```[cite: 2]

## 2. Build, Compare, Install (as `klimatop`, SGE jobs)
```bash
cd ~/projects/r8/feedcase
L=/lustre/storeB/project/metkl/senorge2/case/case_real_v3/log/sge
V3=/lustre/storeB/project/metkl/senorge2/case/case_real_v3
LAST=2026-10-31      # last day of the release

qsub -o \$L/ecad_build_$R.log sge/feedcase_ecad.sh build --from 1957-01-01 --to$LAST
# when the log ends with "exit 0":
qsub -o \$L/ecad_compare_$R.log sge/feedcase_ecad.sh compare --release$R --ref $V3/raw/day --from 1957-01-01 --to$LAST
# read the report in \$V3/ecad/reports/, then:
uv run --frozen feedcase ecad install --config config/case_v3_storeB.toml --release \$R --dry-run
qsub -o \$L/ecad_install_$R.log sge/feedcase_ecad.sh install --release$R
```[cite: 2]

Check a job: `qstat -u klimatop`; `tail -3 $L/ecad_<step>_$R.log` (`exit 0` = done)[cite: 2].

## Good to Know
* **Runtimes on PPI (1957 onwards):** build ~2 h, compare ~11 h, install ~30 min[cite: 2]. One ECA&D run at a time[cite: 2].
* **ELEID guard:** if build stops with `"ELEID guard"`, ECA&D added a new ELEID or changed a description[cite: 2]. Check `elements.txt`, add it to `[ecad.eleids]` in `config/case_v3_storeB.toml` (patch), and build again[cite: 2].
* **Compare exit 2:** means some files differ from the installed release (normal for a new release: new stations, corrected values)[cite: 2].
* **Backups:** `install` keeps every replaced or removed file in `case_real_v3/ecad/backup/<release>`[cite: 2].
* **CASE v2 is untouched:** nothing is ever written in `case_real_v2`[cite: 2].
* **ELEIDs & format:** box lon 3–35, lat 54–72; quality flag `0` only; values × `0.1`, rounded to 2 decimals; `z` integer; `ECA<souid>`[cite: 3]. Split per-ELEID files are for checks and diagnostics only[cite: 3].
