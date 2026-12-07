# CivicLine 311: Reconciling Velocity, Substance & Structural Backlogs in NYC 311

**Dataverse: The Business Analytics Challenge — Round 2 (Shaastra, IIT Madras)**

---

## 1. Executive Summary

**CivicLine 311** is a reproducible, end-to-end diagnostic, counterfactual, and prescriptive analytics pipeline evaluating **229,172 raw (`347,156` sample-weighted)** New York City 311 service requests created during October 2026 (status snapshot frozen `2026-12-03`).

Headline citywide metrics suggest high operational efficiency (`91.68%` weighted closure rate; `6.24h` weighted median resolution). Decomposing the dataset across sample weights, resolution narratives, agency routing mixes, and micro-coordinates reveals four structural realities:

1. **The Two-Speed System & NYPD Non-Action Mirage:** `NYPD` (`45.31%` of weighted demand) closes `99.99%` of requests in `1.34h` median—compressing the citywide median by `7.1x` (`6.24h` weighted vs. `44.43h` unweighted). However, **`76.09%`** (`119,691` wtd) of NYPD closures are _Rapid / Non-Action_ closures, and only **`13.03%`** (`20,504` wtd) confirm a violation of law. Conversely, the remaining 13 service agencies (`189,844` requests) experience a **`40.88%`** severe-tail rate (`>7 days` or `Unclosed`).
2. **Agency-Mix Illusion Across Boroughs & Channels:** Kitagawa / Oaxaca-Blinder standardization proves Staten Island's `-3.36 pp` closure deficit (`88.32%` vs. `91.68%` citywide) is **`100%+` explained by lower NYPD demand share** (`-3.70 pp` mix effect; **`92.02%` mix-adjusted**). **Queens** (`90.88%` observed $\rightarrow$ **`90.27%` mix-adjusted**, `-1.41 pp`) is the sole borough with a genuine within-agency execution gap. Similarly, `91.76%` of `Unknown`-channel volume (`23,917` wtd; `8.71%` intake metadata) stems from automated `DOT` (`51.53%`) and `DOB` (`40.23%`) API feeds rather than citizen omission.
3. **Hyper-Local Spatial Pareto & Single-Point Bottlenecks:** Across `85,868` unique ~11m micro-coordinates, the top **`1.0%`** (`858` sites) generates **`15.14%`** (`51,732` wtd) of geo-tagged demand (`Top 10% = 45.11%`). Three single-coordinate anomalies drive disproportionate system distortion—most notably an Astoria multi-agency gas-outage lock (`40.7642, -73.9202`) holding `587` open _HPD General – Cooking Gas_ tickets (`43.3%` of all unclosed _HPD General_ tickets citywide).
4. **Intake Risk Triage & Prescriptive Backlog Recovery:** An L2-regularized logistic regression model trained strictly on intake-time fields predicts severe-tail SLA failure (`>7d` or `Unclosed`) with **`ROC-AUC = 0.8365`** (`PR-AUC = 0.7466`), separating top-decile `D10` (`83.21%` actual risk) from `D1` (`1.93%` risk—a **`43.1x` spread**). Combining intake triage with four targeted agency workflows reclaims **`9,582` unclosed tickets (`33.19%` of NYC's entire backlog)**, lifting citywide closure from `91.68%` to **`94.44%`**.

---

## 2. Repository Structure

To keep version control clean and code-focused, raw datasets (`data/*.csv`) and rendered binary chart assets (`charts/*.png`) are excluded via `.gitignore` and generated locally from the reproducible notebooks.

```text
dataverse-civicline/
├── notebooks/
│   ├── 01_data_audit_and_cleaning.ipynb      # Slice 1: Schema audit, right-censoring & sample-weight verification
│   ├── 02_core_diagnostics.ipynb             # Slice 2: 4-pillar diagnostic matrix (Borough/CB, Agency, Complaint, Channel)
│   ├── 03_unique_insights.ipynb              # Slice 3: NYPD ghost-closure audit, API ingestion split, CB paradox & heat surge
│   ├── 04_modeling_and_prescriptive.ipynb    # Slice 4: Spatial Pareto, Kitagawa decomposition, L2 tail-risk model & simulation
│   └── 05_generate_charts.ipynb              # Publication-grade (300 DPI) chart generation script
├── docs/
│   ├── CLEANING_RULES.md                     # Locked methodological guardrails & closure-quality regex taxonomy
│   ├── FINDINGS_LEDGER.md                    # Complete, verified quantitative ledger across Slices 1–4
│   └── SLIDE_BLUEPRINT.md                    # 3-slide executive presentation narrative & visual layout spec
├── .gitignore                                # Excludes raw CSVs, binary PNGs, and local Python virtual environments
└── README.md                                 # Project documentation, verified results & mandatory AI disclosure
```

---

## 3. Methodological Guardrails (`docs/CLEANING_RULES.md`)

All notebooks enforce four locked analytical rules to eliminate weighting distortion, survivorship bias, and parametric skew:

1. **Sample Weight Enforcement:** `Sample Weight` (`4` for `NYPD`, `1` for all other 13 agencies) is applied across all citywide volume counts, shares, and cross-agency quantiles (`Total Weighted Volume = 347,156`), while within-agency performance is evaluated on unweighted agency records.
2. **Right-Censoring Preservation:** `28,863` raw (`28,869` weighted) non-Closed requests (`Open`, `In Progress`, `Assigned`, `Pending`, `Started`) are retained in closure-rate denominators (`8.32%` citywide backlog) and excluded strictly from closed-ticket duration quantiles.
3. **Non-Parametric Dispersion & SLA Buckets:** Because closed resolution times exhibit extreme right-skew (`Max = 1,470.59h`), performance is measured using **Median**, **IQR (`P25–P75`)**, and five operational SLA tiers (`<1h`, `1–24h`, `1–7d`, `>7d`, `Unclosed`).
4. **Four-Tier Closure Quality Taxonomy (`Closure_Type`):** Closed tickets are segmented by operational substance rather than status alone:
   - `Zero / Batch Closure`: `Closed_Resolution_Hours == 0` (`1,707` raw / `1,707` wtd).
   - `Rapid / Non-Action Closure`: `0 < Closed_Resolution_Hours < 1h` OR `Resolution Summary` matching non-enforcement/administrative closure patterns (`no criminal violation`, `action was not necessary`, `duplicate`, `unable to gain entry`, `does not fall under the jurisdiction`, `conditions are still open`) (`44,690` raw / `134,456` wtd).
   - `Standard Substantive Closure`: Closed tickets `>= 1h` without non-action resolution text (`153,912` raw / `182,124` wtd).
   - `Unclosed`: Right-censored active backlog (`28,863` raw / `28,869` wtd).

---

## 4. Verified Quantitative Findings (`docs/FINDINGS_LEDGER.md`)

### 4.1 Citywide Closure Quality Decomposition

| Outcome Tier (`Closure_Type`)    | Raw Tickets | Weighted Volume | Share of All Weighted | Share of Closed Weighted | Operational Interpretation                                                |
| :------------------------------- | ----------: | --------------: | --------------------: | -----------------------: | :------------------------------------------------------------------------ |
| **Standard Substantive Closure** |     153,912 |         182,124 |                52.46% |                   57.22% | Verified field inspection, repair, or enforcement action (`>= 1h`)        |
| **Rapid / Non-Action Closure**   |      44,690 |         134,456 |                38.73% |                   42.24% | Sub-hour closure or no violation/jurisdiction/entry (`89.0%` NYPD)        |
| **Zero / Batch Closure**         |       1,707 |           1,707 |                 0.49% |                    0.54% | Automated system/batch closure (`81.9%` concentrated in DOB & DOT)        |
| **Unclosed (Right-Censored)**    |      28,863 |          28,869 |                 8.32% |                        — | Active open backlog as of `2026-12-03` freeze                             |
| **Total Citywide**               | **229,172** |     **347,156** |           **100.00%** |              **100.00%** | **Unweighted Closed Median: `44.43h` \| Weighted Closed Median: `6.24h`** |

### 4.2 Agency Performance & Structural Backlog Outliers

| Agency    | Weighted Vol | City Share | Closure Rate | Open Backlog | Closed Median | Substantive (% Closed) | Primary Operational Bottleneck                                     |
| :-------- | -----------: | ---------: | -----------: | -----------: | ------------: | ---------------------: | :----------------------------------------------------------------- |
| **NYPD**  |      157,312 |     45.31% |       99.99% |        0.01% |         1.34h |                 23.91% | `76.09%` non-action closures; only `13.03%` confirm law violation  |
| **HPD**   |       80,279 |     23.12% |       86.55% |       13.45% |       106.00h |                 91.36% | Oct heat surge (`+190.4%` vol, `+53.7%` latency); `10,795` open    |
| **DSNY**  |       27,354 |      7.88% |       98.52% |        1.48% |        43.46h |                 90.29% | High reliability; `Derelict Vehicles` `99.19%` substantive         |
| **DOT**   |       22,071 |      6.36% |       89.95% |       10.05% |        84.40h |                 93.01% | `Street Light Condition` `25.83%` open (`239.62h` median)          |
| **DEP**   |       17,626 |      5.08% |       94.96% |        5.04% |        39.06h |                 73.31% | `Sewer Maintenance` `12.84%` open; `Noise` `72.90h` median         |
| **DPR**   |       10,323 |      2.97% |       51.54% |       48.46% |       208.84h |                 96.90% | `Overgrown Tree/Branches` `72.45%` open (`168.10h` median)         |
| **DOB**   |        9,621 |      2.77% |       69.94% |       30.06% |        79.63h |                 88.45% | `100%` Unknown API channel; `11.13%` zero-hour batch closures      |
| **DOHMH** |        7,864 |      2.27% |       63.80% |       36.20% |       165.94h |                 99.48% | `Rodent` complaints (`2,723` wtd, `17.85%` open, `220.95h` median) |
| **TLC**   |        3,497 |      1.01% |       20.39% |       79.61% |        73.73h |                 90.46% | `2,784` open complaints stuck in `In Progress` hearing queues      |
| **EDC**   |          526 |      0.15% |        0.00% |      100.00% |             — |                      — | `100%` of `Noise - Helicopter` tickets (`526`) remain unclosed     |

### 4.3 Kitagawa / Oaxaca-Blinder Borough & Channel Counterfactual Decomposition

Standardizing each segment to the citywide agency demand mix separates structural routing composition from true within-agency execution (citywide baseline = `91.68%`):

| Segment            | Weighted Vol | Observed Closure | Mix-Adjusted Closure | Gap vs. City | Agency-Mix Effect |                    True Execution Effect |
| :----------------- | -----------: | ---------------: | -------------------: | -----------: | ----------------: | ---------------------------------------: |
| **Bronx**          |       64,855 |           94.23% |               93.57% |     +2.54 pp |          +0.66 pp |       **+1.89 pp** (Strongest execution) |
| **Brooklyn**       |      114,230 |           92.00% |               91.32% |     +0.32 pp |          +0.69 pp |                                 -0.37 pp |
| **Queens**         |       80,382 |           90.88% |               90.27% |     -0.80 pp |          +0.61 pp |    **-1.41 pp** (Sole execution deficit) |
| **Manhattan**      |       74,886 |           90.59% |               91.98% |     -1.10 pp |          -1.40 pp |                                 +0.30 pp |
| **Staten Island**  |       12,405 |           88.32% |               92.02% |     -3.36 pp |          -3.70 pp | **+0.34 pp** (Outperforms once adjusted) |
| _Channel: Mobile_  |       66,282 |           96.97% |               91.59% |     +5.28 pp |          +5.37 pp |           -0.09 pp (`78.61%` NYPD share) |
| _Channel: Unknown_ |       23,917 |           79.97% |               95.85% |    -11.72 pp |         -15.88 pp |          +4.16 pp (`91.76%` DOT/DOB API) |

### 4.4 Single-Point Micro-Coordinate Anomalies (`85,868` Sites)

- **Astoria Multi-Agency Gas Hold (`40.7642, -73.9202 | QUEENS`, CB 01Q):** `625` raw tickets; **`587` open _HPD General – Cooking Gas_ tickets (`0.00%` closed)** vs. `35/36` _Heat/Hot Water_ tickets closed at the identical coordinate (`12.46h–29.51h` median). Caused by statutory Con Edison / DOB pressure-test sign-off locks, accounting for `43.3%` of all unclosed _HPD General_ tickets citywide.
- **Williamsburg Bridge Loop (`40.7207, -73.9842 | MANHATTAN`, CB 03M):** `501` raw / `1,992` weighted tickets; **`497` raw (`1,988` wtd) _NYPD Traffic – Truck Route Violation_ submissions (`100%` Online, `100%` closed in `0.33h` median)**—a single intersection generates **`70.00%`** of all `2,840` weighted _NYPD Traffic_ volume citywide.
- **JFK Airport Queue (`40.6483, -73.7883 | QUEENS`):** `446` raw tickets; **`293` TLC driver/passenger complaints frozen `In Progress` (`0.00%` closed)** while `16` _TLC Lost Property_ tickets at the same site close at `100%` (`67.31h` median).

---

## 5. Predictive Tail-Risk Model & Prescriptive Roadmap

### 5.1 Intake-Time SLA Tail-Risk Classifier (Non-NYPD Cohort)

- **Model:** Pure-NumPy L2-regularized logistic regression trained strictly on intake-time features (`Agency`, `Complaint Type`, `Borough`, `Channel`, `Late_Oct`, `Night_Intake`, `Is_Weekend`, `Missing_LocType`) across Non-NYPD requests (`Train N = 142,383` | `Holdout N = 47,461` | `Baseline Severe-Tail Rate = 40.88%`).
- **Holdout Performance:** **`ROC-AUC = 0.8365`** | **`PR-AUC = 0.7466`** with zero post-intake leakage.
- **Triage Lift:** Top-decile `D10` (`4,742` tickets) exhibits an **`83.21%` actual severe-tail rate** (`2.04x` lift) vs. **`1.93%`** in bottom-decile `D1`—a **`43.1x` risk separation** at ticket creation.

### 5.2 Quantified 4-Lever Backlog Reduction Portfolio

| Action Lever                                  | Target Cohort                | Open Tickets Impacted | Backlog Reclaimed | New City Closure Rate | Operational Mechanism                                                                                  |
| :-------------------------------------------- | :--------------------------- | --------------------: | ----------------: | --------------------: | :----------------------------------------------------------------------------------------------------- |
| **1. HPD Gas-Hold Decoupling & Boiler Blitz** | HPD Open Queue (`10,795`)    |                10,794 |        **-5,397** |                93.24% | Separate ConEd/DOB-gated gas holds from general queue; pre-Oct 1 boiler audits in top-decile buildings |
| **2. TLC Digital Plate/Medallion Workflow**   | TLC Open Queue (`2,784`)     |                 2,784 |        **-1,893** |                92.23% | Automate plate/medallion lookup & hearing notices (`20.4% -> 75.0%` TLC closure)                       |
| **3. DPR Forestry Queue Bifurcation**         | DPR Overgrown/Damaged Trees  |                 2,274 |        **-1,819** |                92.21% | Decouple hazardous limb emergency dispatch from routine pruning (`80%` backlog clearance)              |
| **4. EDC ADS-B Helicopter Telemetry**         | EDC Helicopter Noise (`526`) |                   526 |          **-473** |                91.82% | Replace `0%`-closed manual queue with automated flight-track attribution                               |
| **Combined 4-Lever Portfolio**                | **DPR + EDC + TLC + HPD**    |            **16,378** |        **-9,582** |            **94.44%** | **Cuts NYC backlog by `33.19%` (`28,869` $\rightarrow$ `19,287` open; `8.32%` $\rightarrow$ `5.56%`)** |

---

## 6. Reproducibility & Execution Guide

1. **Environment Setup:**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate
   pip install pandas numpy matplotlib jupyter
   ```
2. **Dataset Placement:** Place `dataverse_r2_311_oct2026.csv` inside `data/`.
3. **Sequential Execution:** Run notebooks `01` through `05` in order inside `notebooks/`:
   - `01_data_audit_and_cleaning.ipynb` $\rightarrow$ validates schema, weights, and right-censoring.
   - `02_core_diagnostics.ipynb` $\rightarrow$ reproduces all 4 diagnostic pillars.
   - `03_unique_insights.ipynb` $\rightarrow$ executes NYPD non-action, API ingestion, CB paradox, and temporal surge audits.
   - `04_modeling_and_prescriptive.ipynb` $\rightarrow$ runs spatial Pareto, Kitagawa decomposition, L2 tail-risk classifier, and policy simulations.
   - `05_generate_charts.ipynb` $\rightarrow$ exports high-DPI (`300 DPI`) PNG charts into `charts/`.

---

## 7. Mandatory AI Disclosure

In accordance with **Dataverse: The Business Analytics Challenge (Shaastra, IIT Madras)** competition rules, generative AI (**Google Gemini**) was utilized strictly as a collaborative engineering and structuring assistant to:

- Draft modular Python (`pandas`, `numpy`, `matplotlib`) diagnostic and modeling scripts across Slices 1–4.
- Formulate the Kitagawa / Oaxaca-Blinder agency-mix standardization equations and pure-NumPy L2-regularized logistic regression implementation.
- Structure `docs/CLEANING_RULES.md`, `docs/FINDINGS_LEDGER.md`, `docs/SLIDE_BLUEPRINT.md`, and this `README.md`.

All data ingestion, statistical computations, model training/holdout evaluations, and chart generations were executed locally by the author against `data/dataverse_r2_311_oct2026.csv`, independently verified for mathematical consistency, and logged in `docs/FINDINGS_LEDGER.md`.
