# EMS Dispatch Data: Cleaning & EDA

**Difficulty:** Easy
**Week:** 1 (this exercise)
**Dataset/Source:** Two internal EMS (ambulance dispatch) exports from a German Landkreis (Borken), 2023-2025.

## Dataset

Two Excel files in this folder, joined by `EINSAETZE_ID` (incident ID):

1. **`Operation data 2023-2025 incl. hospital time stamps.xlsx`** — one row per incident (~154k rows)
   - `EINSATZSTICHWORT` / `EROEFFNUNGSSTICHWORT`: dispatch keyword/type (e.g. `RT_Unfall` = rescue transport/accident, `KT` = patient transport, `RT/NA_Int._Notfall` = emergency physician call)
   - `EINSATZBEGINN` / `EINSATZENDE`: incident start/end timestamps
   - `EINSATZORT*`: location fields (town, district, street, postcode, `Landkreis`)
   - `WACHE_RTW` / `WACHE_KTW` / `WACHE_NEF`: responding station per vehicle type
   - `SONDERRECHTE`: whether special rights (lights/siren) were used
   - `ZIELORT_OBJEKTNAME`: destination (usually a hospital)

2. **`Timestamps_operation data_Kreis Borken.xlsx`** — one row per **vehicle** dispatched to an incident (~192k rows, so incidents can repeat if multiple vehicles responded)
   - `FUNKRUFNAME`: vehicle radio call sign
   - `FAHRZEUGART`: vehicle type (RTW, KTW, NEF, RTH, ...)
   - `ALARMIERUNGSZEIT` → `AUSGERUECKT` → `ANKUNFT_EINSATZORT` → `ABFAHRT_EINSATZORT` → `ANKUNFT_ZIELORT` → `EINFAHRT_WACHE`: the full timestamp chain of one dispatch, from alarm to returning to station
   - `FREI_FUNK`: time crew reported free again

Both files have real-world messiness: missing values, duplicate incident IDs, inconsistent district labels, and a column that's almost entirely empty. You'll need to find these yourself rather than being told where they are.

## Problem

Work through the tasks below in a notebook (`exploration.ipynb` or similar, in this folder). Don't write a `solution.py` — the point this week is you doing the analysis, not me. Keep notes directly in markdown cells as you go (what you found, what you decided, why).

### Part 1 — Load & first look
- Load both files, check shape, dtypes, and `.info()` for each.
- Identify which columns are actually timestamps vs. being read as plain strings/objects — convert as needed.

### Part 2 — Missing data
- Quantify missingness per column in both tables (count + %).
- For each column with non-trivial missingness, decide: drop the column, drop the rows, impute, or leave as a legitimate "not recorded" (e.g. a vehicle that never arrived). Justify each decision in a markdown note — there's no single correct answer here.

### Part 3 — Duplicates & structure
- Both files have duplicate `EINSAETZE_ID` values. Investigate *why* — are they true duplicate rows, or multiple vehicles/legitimate repeats per incident? Decide how to handle each case.
- Merge the two tables into one incident-vehicle-level table on `EINSAETZE_ID`. Note how row count changes and why.

### Part 4 — Category cleanup
- Look at `EINSATZORT_LANDKREIS` and `FAHRZEUGART`: do the category labels look consistent (spelling, abbreviations vs. full names, casing)? Clean up any inconsistencies.
- Check `EINSATZSTICHWORT` vs `EROEFFNUNGSSTICHWORT` — are they always consistent with each other?

### Part 5 — Derived features & sanity checks
- Compute response time (`ANKUNFT_EINSATZORT - ALARMIERUNGSZEIT`) and total incident duration (`EINSATZENDE - EINSATZBEGINN`).
- Check for impossible/negative durations or extreme outliers (e.g. a dispatch chain where `ABFAHRT_EINSATZORT` is before `ANKUNFT_EINSATZORT`). Decide how to flag or handle these.

### Part 6 — EDA
Produce at least:
- Distribution of response times (histogram), overall and split by `FAHRZEUGART`.
- Incident volume over time (daily or monthly trend across 2023-2025) — look for seasonality or anomalies.
- Top dispatch keywords (`EINSATZSTICHWORT`) by frequency.
- Incident volume by district (`EINSATZORT_LANDKREIS`) and by `WACHE_RTW` (station) — anything imbalanced or surprising?
- One more chart of your own choosing based on something you found interesting while exploring.

## Approach

- Key idea / algorithm used, and why
- Any assumptions or simplifications made
- What you tried first, and what you changed and why

## Code

See `exploration.ipynb` (create this as you work).

## Results

- What you found (missingness summary, duplicate handling decisions, key EDA findings)
- Charts/tables
- Any open questions you'd ask the data owner if you could

## Learnings

- Takeaway 1
- Takeaway 2
- Takeaway 3 (what you'd do differently next time)
