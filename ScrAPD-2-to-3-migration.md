```bash
#!/bin/bash
set -euo pipefail

rm -fr augmentations datasets/fatalities-{2017..2019}-augmented.json datasets/fatalities-all-augmented.json
mkdir -p augmentations/{2017..2019}
for YEAR in {2017..2019} ;do python tools/scrapd2to3.py -i datasets/fatalities-$YEAR-raw.json;done
bash tools/generate-augmentations-socrata-apd.sh
REGENERATE=1 bash tools/update-datasets.sh
bash tools/update-raw-data-sets.sh
```
