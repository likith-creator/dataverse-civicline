# Dataverse Round 2 — 3-Slide Executive Blueprint (`dataverse-civicline`)

## Slide 1: The Two-Speed 311 Illusion — Headline Volume Masks Structural Backlog

- **Core Thesis:** NYC 311's `91.68%` weighted closure rate (`347,156` weighted / `229,172` raw) and `6.24h` weighted median conceal a two-tier system: `NYPD` (`45.31%` of demand) closes `99.99%` in `1.34h` median, yet **`76.09%`** of its closures are Rapid/Non-Action (`13.03%` confirmed law violation), while Non-NYPD service agencies (`54.69%` of demand) suffer a `40.88%` severe tail (`>7d` or `Unclosed`) and a `44.43h` unweighted median.
- **Anchor Visual (`charts/fig1_agency_speed_vs_substance.png`):** Dual-panel horizontal bar/scatter contrasting **Closure Rate & Substantive Closure Share** vs. **Median Resolution Hours** across top agencies (`NYPD`, `HPD`, `DSNY`, `DOT`, `DEP`, `DPR`, `DOB`, `TLC`).
- **Key Callouts:**
  - `NYPD` (`157,312` wtd): `99.99%` closed, `23.91%` substantive (`119,691` wtd non-action closures).
  - Structural Backlog Outliers: `EDC` (`100.0%` open), `TLC` (`79.61%` open), `DPR` (`48.46%` open; `Overgrown Tree/Branches` `72.45%` open), `DOHMH` (`36.20%` open), `DOB` (`30.06%` open).
  - Channel Ingestion Artifact: `91.76%` of `Unknown` channel volume (`23,917` wtd; `8.71%` intake metadata) is `DOT` (`51.53%`) and `DOB` (`40.23%`) automated API ingestion—not citizen omission.

## Slide 2: Structural Root Causes — Agency Mix, Spatial Pareto & Single-Point Bottlenecks

- **Core Thesis:** Geographic and channel disparities are driven by **agency routing mix** and **hyper-local single-point bottlenecks** (`Top 1%` of ~11m sites = `858` sites generate `15.14%` of demand; `Top 10%` = `45.11%`), alongside October heating-season surges (`HPD Heat/Hot Water` `+190.4%` volume and `+53.7%` latency from early to late October).
- **Anchor Visual (`charts/fig2_borough_decomposition_and_pareto.png`):** Left: **Kitagawa Agency-Mix Counterfactual Decomposition** (Actual vs. Mix-Adjusted Borough Closure). Right: **Spatial Lorenz/Pareto Curve + Top 3 Single-Point Anomaly Callouts**.
- **Key Callouts:**
  - **Borough Mix Illusion:** Staten Island (`88.32%` actual, `-3.36 pp` vs. city) outperforms city execution once agency-mix adjusted (`92.02%`, `+0.34 pp`); **Queens** (`90.88%` actual -> `90.27%` mix-adjusted, `-1.41 pp`) is the sole borough with a true execution deficit.
  - **3 Single-Point Root Causes:**
    1. _Astoria Gas Hold (`40.7642, -73.9202`):_ `587` open `HPD Cooking Gas` tickets (`43.3%` of all unclosed `HPD General` citywide) due to ConEd/DOB sign-off lock.
    2. _Williamsburg Bridge Loop (`40.7207, -73.9842`):_ `497` raw (`1,988` wtd) `NYPD Truck Route` tickets (`70.0%` of citywide `NYPD Traffic`) closed in `0.33h` non-action.
    3. _JFK Airport Queue (`40.6483, -73.7883`):_ `293` TLC driver complaints stuck `In Progress` (`0%` closed).

## Slide 3: Prescriptive Roadmap — Intake Tail-Risk Triage Reclaims 33.2% of NYC's Backlog

- **Core Thesis:** Deploying an intake-time SLA Tail-Risk Scorer (`ROC-AUC = 0.8365`, `2.04x` top-decile lift: `83.21%` actual `>7d`/unclosed risk in `D10` vs. `1.93%` in `D1`) paired with 4 targeted operational interventions eliminates **`9,582` unclosed tickets (`33.19%` of NYC's entire `28,869` backlog)**, lifting citywide closure from `91.68%` to **`94.44%`**.
- **Anchor Visual (`charts/fig3_prescriptive_waterfall_and_risk_lift.png`):** Left: **Intake Tail-Risk Model Decile Lift (`D1` to `D10`)**. Right: **Backlog Reduction Waterfall (`28,869` -> `19,287` unclosed)**.
- **4 Quantified Action Levers:**
  1. **HPD Chronic-Building & Multi-Agency Gas Hold Triage (`-5,397` open -> `93.24%` city closure):** Separate DOB/ConEd-gated `Cooking Gas` holds from `HPD General` and deploy pre-Oct 1 boiler blitzes in top-decile buildings.
  2. **TLC Automated Plate/Medallion Summons Workflow (`-1,893` open -> `92.23%` city closure):** Auto-issue hearing notices for JFK/airport passenger complaints (`20.4% -> 75.0%` TLC closure).
  3. **DPR Forestry Emergency vs. Pruning Queue Split (`-1,819` open -> `92.21%` city closure):** Decouple hazardous limb dispatch from routine tree pruning (`80%` backlog clearance).
  4. **EDC ADS-B Helicopter Telemetry Auto-Closure (`-473` open -> `91.82%` city closure):** Replace `0%`-closed manual queue with automated flight-path attribution; add rate-limiting/deduplication on repeat single-coordinate NYPD Online submissions (`1,988` wtd at 1 intersection).
