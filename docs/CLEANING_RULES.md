# Cleaning Rules & Assumptions

# Cleaning Rules & Analytical Assumptions (Frozen — Slice 1)

## 1. Dataset Scope & Integrity

- **Raw Records:** 229,172 unique requests (`Unique Key` 100% unique; 0 exact row duplicates; 0 malformed 5-digit ZIP codes).
- **Observation Window:** Created `2026-10-01 00:01:49` to `2026-10-31 23:44:52`; status snapshot frozen `2026-12-03` (latest `Closed Date`: `2026-12-02 02:22:23`).
- **Right-Censoring Rule:** 28,863 rows (`12.59%` raw / `8.32%` weighted) have non-Closed status (`Open`, `In Progress`, `Assigned`, `Pending`, `Unspecified`) and null `Closed Date` / `Resolution Hours`. These are **retained** for volume and closure-rate denominators and excluded only from closed-ticket duration metrics.

## 2. NYPD Sample Weighting Rule

- **Rule:** Apply `Sample Weight` (`4` for NYPD, `1` for all other 13 agencies) for all volume counts, borough shares, channel shares, and complaint volume rankings (`Total Weighted Volume = 347,156`).
- **Within-Segment Rates:** Do not multiply by `Sample Weight` when computing within-NYPD medians, quantiles, or closure rates.

## 3. Skewness & Duration Metrics

- **Rule:** Because `Resolution Hours` is heavily right-skewed (`Median = 44.43h`, `P95 = 561.81h`, `Max = 1,470.59h`), report **Median**, **IQR (P25–P75)**, and **SLA Bucket Shares** (`<1h`, `1–24h`, `1–7d`, `>7d`, `Unclosed`) rather than arithmetic means.

## 4. Missing Values & `Unspecified` Handling

- **Rule:** Do **not** drop rows with missing `Location Type` (11.31%), `Resolution Summary` (4.22%), `Latitude`/`Longitude` (2.07%), `Descriptor` (1.98%), `Zip Code` (1.18%), or `Borough == 'Unspecified'` (398 weighted rows). Tag nulls explicitly as `"Missing"` / `"Unspecified"` so channel-level metadata gaps remain measurable.

## 5. Label Consolidation & Agency-Split Preservation

- **Location Type Consolidation:** Standardize typos and syntactic duplicates into clean macro-groups for analysis while preserving raw labels in the base dataframe:
  - `Comercial` -> `Store/Commercial`
  - `3+ Family Apt. Building` + `3+ Family Apartment Building` -> `3+ Family Apartment Building`
  - `Catch Basin/Sewer` + `Catch Basin or Sewer` -> `Catch Basin/Sewer`
  - `Parking Lot or Garage` + `Parking Lot/Garage` + `Parking Lot` + `Garage` -> `Parking Lot/Garage`
  - `Building/Construction Site` + `Construction Site` -> `Building/Construction Site`
  - `Public Garden/Park` + `Public Park/Garden` + `Public Garden` -> `Public Park/Garden`
- **Complaint Type Preservation:** Keep agency-specific variants distinct (`Noise` [DEP] vs `Noise - Residential/Street/Commercial/Vehicle` [NYPD]; `Abandoned Vehicle` [NYPD] vs `Derelict Vehicles` [DSNY]) because they reflect cross-agency routing splits.

## 6. Closure Quality Flag (`Closure_Type`)

- Classify `Closed` tickets into three operational tiers using `Resolution Hours` and `Resolution Summary`:
  1. **Zero / Batch Closure:** `Resolution Hours == 0` (e.g., DOB 11.13%, DOT 3.27%).
  2. **Rapid / Non-Action Closure:** `0 < Resolution Hours < 1` or `Resolution Summary` containing `"no criminal violation"`, `"action was not necessary"`, `"duplicate"`, `"unable to gain entry"`, `"does not fall under the jurisdiction"`, or `"conditions are still open"`.
  3. **Standard Substantive Closure:** All remaining `Closed` tickets.
