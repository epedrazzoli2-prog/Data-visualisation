## CLEANING REPORT

First, I opened the files and checked data types without changing anything. Their content is suitable for answering all my research questions.
# 1 - Cleaning plan


| Problem | Task | Priority |
|---|---|---|
|Both CSVs include all of Lombardy and Impianti includes demolished/non-operational lifts | Filter Province of Sondrio and keep only operational lifts | 1 |
|In Flussi, 'Presenze' and 'Permanenza media' are strings, while 'Arrivi' is misread as float64 due to italian . as thousands separators| Remove thousands separators, replace , with . convert string to decimal| 2|
|In Impianti, 25 lifts in Sondrio have missing 'PORTATA_ORARIA' and 3 have NaN in 'FUNZIONANTE' |	Verify whether missing capacities belong to closed lifts|3|
|'COMUNE' is uppercase in Impianti, while in Flussi is title-case | Check CODICE_ISTAT alignment | 4|
|Check for exact duplicate rows or duplicate lift IDs (IDENTIFICATIVO) | Remove if any | 5|

# 2 - Cleaning log
The original files (v1) are untouched. Intermediate files (v2) are kept before irreversible row removals.

- First dataset: 'Flussi_turistici_mensili_nei_comuni_lombardi_20261210'

|Step | What changed | Rows or cells affected |File version (before -> after)|
|---|---|---|---|
| 1 | Select only 'Sondrio' and 7 columns | 4934 rows | v1 -> v2 |
| 2 | Replace dot and commas in the columns 'Arrivi', 'Presenze' and 'Permanenza media'. Set the column 'Comune' to uppercase | 4934 rows | v2 -> v3 |
| 3 | Add a boolean column 'Stagione_invernale' | 4934 rows | v3 |
| 4 | Check the duplicates | 0 rows | v3|

- Second dataset: 'Impianti_di_risalita_20261210'

|Step | What changed | Rows or cells affected |File version (before -> after)|
|---|---|---|---|
| 1 | Select only 'Sondrio' and 10 columns | 127 rows | v1 -> v2 |
| 2 | Select only 'Funzionante' and set the column 'Comune' to uppercase| 118 rows | v2 -> v3 |
| 3 | Check the duplicates | 0 rows | v3|

# 3 - Before and after
Files in my repository:
- raw data (v1):
    - data/raw/Flussi_turistici_mensili_nei_comuni_lombardi_20261210.csv
    - data/raw/Impianti_di_risalita_20261210.csv
- intermediate files (v2):
    - data/cleaning/flussi-sondrio-v2.csv
    - data/cleaning/impianti-sondrio-v2.csv
- final files (v3):
    - data/cleaning/flussi-sondrio-v3-clean.csv
    - data/cleaning/impianti-sondrio-v3-clean.csv
  
Cleaning notebook: data/cleaning/clean_data.ipynb

- First dataset: 'Flussi_turistici_mensili_nei_comuni_lombardi_20261210'

| Object | Before (v1) | After (v3) |
|---|---|---|
| Total rows | 60260 (all Lombardy) | 4934 |
| Municipalities covered | 71 (only in Sondrio) | 71 |
| 'Presenze' cells read as number | 0 | 4934 |
| 'Arrivi' cells misread as decimals | 4934 | 0 |


- Second dataset: 'Impianti_di_risalita_20261210'

|Object |Before (v1)|After (v3)|
|---|---|---|
| Total rows | 256 | 118 |
| Municipalities with operational lift | 14 (only in Sondrio)| 13 |

Before cleaning, 'Presenze' could not be summed because italian thousands separators (.) caused pandas to read the column as text, while 'Arrivi' was misparsed as a decimal numbers.
In the lift dataset, keeping all 127 rows would have included 9 demolished, non-operational, or unknown-status lifts.
After cleaning, all monthly arrivals and overnight stays are integers, and the lift dataset reflects only the 118 active lifts across 13 ski municipalities.

# 4 - Limits of data

- Out of 118 operational ski lifts, 23 have Nan in the corrispondig 'PORTATA_ORARIA'. These rows were kept so lift counts per municipality remain accurate, meaning total transport capacity is underestimated for those municipalities.
- Official tourism statistics only count overnight stays in registered accommodations, leaving out daily commuters.
- PoliS-Lombardia/ISTAT omits figures for municipalities with fewer than 4 accommodation facilities (6 municipalities are excluded)
