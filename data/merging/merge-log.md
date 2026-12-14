# Merge log

- **Executed in:** `merge_data.ipynb`
- **Raw/cleaned input files (kept untouched):**
  - `flussi-sondrio-v3-clean.csv` (4,934 monthly rows → aggregated to **72 rows**, one per municipality, representing average annual winter overnight stays from Dec–Apr, 2019–2025)
  - `impianti-sondrio-v3-clean.csv` (118 operational lift rows → aggregated to **13 rows**, one per municipality with at least one active ski lift)
- **Merged output file:** `flussi-impianti-merged.csv` (**72 rows**`)
- **Join key:** `Codice ISTAT` (left) = `CODICE_ISTAT` (right)

## 1. Counts after initial merge (left join)
- **Matches (`both`):** 13 municipalities.
- **Rows without a match (`left_only`):** 59 municipalities (present in the tourism dataset, absent from the ski lift dataset).
- **Rows from right table without a match (`right_only`):** 0 municipalities.
- **Unmatched ISTAT codes (`left_only`):** 59 municipalities.
 
## 2. Corrections applied and reasons
- For the 59 unmatched municipalities, `NaN` values in the lift count column (`size`) were replaced with `0`, because these municipalities have zero operational ski lifts.

## 3. Final counts after corrections
- **Total rows in `flussi-impianti-merged.csv`:** 72 municipalities.
- **Remaining unmatched records:** 0 unexplained mismatches.
