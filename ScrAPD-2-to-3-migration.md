```bash
#!/bin/bash
set -euo pipefail

for YEAR in {2017..2019}
do
    python tools/scrapd2to3.py -i datasets/fatalities-$YEAR-raw.json
done

```

or 
```bash
for YEAR in {2017..2019} ;do python tools/scrapd2to3.py -i datasets/fatalities-$YEAR-raw.json;done
bash tools/update-raw-data-sets.sh
```
