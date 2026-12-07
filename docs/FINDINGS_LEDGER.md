## Slice 2 — Core Diagnostic Matrix (Verified Metrics)

_Source: `notebooks/02_core_diagnostics.ipynb` | Frozen Snapshot: `2026-12-03` | Raw N = `229,172` | Weighted N = `347,156`_

### 2.0 Global Baseline & Closure Quality Decomposition

- **Right-Censored Unclosed Backlog:** `28,863` raw (`12.59%`) | `28,869` weighted (`8.32%` citywide backlog; `91.68%` weighted closure rate).
- **Sample-Weight Impact on Resolution Duration:**
  - **Unweighted (Raw Closed N = 200,309):** Median = `44.43h` | IQR = `158.79h` (`P25 = 4.82h`, `P75 = 163.61h`).
  - **Weighted (Closed Weighted N = 318,287):** Median = `6.24h` | IQR = `71.82h` (`P25 = 1.15h`, `P75 = 72.97h`) — NYPD's `4x` weight compresses citywide median duration by `7.1x`.
- **Location Type Consolidation:** `133` raw labels consolidated to `124` clean labels.
- **Closure Quality Tiers (`Closure_Type`):**
  - `Standard Substantive Closure`: `153,912` raw (`182,124` wtd; `52.46%` of all weighted / `57.22%` of closed weighted).
  - `Rapid / Non-Action Closure`: `44,690` raw (`134,456` wtd; `38.73%` of all weighted / `42.24%` of closed weighted).
  - `Zero / Batch Closure`: `1,707` raw (`1,707` wtd; `0.49%` of all weighted / `0.54%` of closed weighted).
  - `Unclosed`: `28,863` raw (`28,869` wtd; `8.32%` of all weighted).

### 2.1 Pillar 1 — Borough & Community Board Performance

- **Borough Ranking (by Weighted Volume):**
  1. **Brooklyn:** `114,230` wtd (`32.90%` share) | `92.00%` closed (`8.00%` backlog) | Median `5.76h` (IQR `72.24h`).
  2. **Queens:** `80,382` wtd (`23.15%` share) | `90.88%` closed (`9.12%` backlog) | Median `4.02h` (IQR `42.98h`).
  3. **Manhattan:** `74,886` wtd (`21.57%` share) | `90.59%` closed (`9.41%` backlog) | Median `6.93h` (IQR `74.58h`).
  4. **Bronx:** `64,855` wtd (`18.68%` share) | `94.23%` closed (`5.77%` backlog — best borough closure rate) | Median `14.41h` (IQR `122.13h` — longest borough median).
  5. **Staten Island:** `12,405` wtd (`3.57%` share) | `88.32%` closed (`11.68%` backlog — lowest named borough closure rate) | Median `10.08h` (IQR `65.09h`).
  6. **Unspecified:** `398` wtd (`0.11%` share) | `58.79%` closed (`41.21%` backlog) | Median `45.88h` (IQR `126.13h`).
- **Community Boards (`59` of `72` named CBs >= `1,000` weighted requests; `5,051` Unspecified CB weighted requests excluded):**
  - **Highest Volume:** `01 Brooklyn` (`10,585` wtd, `3.05%` share, `93.59%` closed, `2.43h` median), `12 Manhattan` (`9,970` wtd, `90.28%` closed, `11.88h` median), `01 Queens` (`9,795` wtd, `86.82%` closed, `3.66h` median).
  - **Lowest Closure Rate:** `02 Staten Island` (`86.68%` closed, `13.32%` backlog, `3,446` wtd), `01 Queens` (`86.82%` closed, `13.18%` backlog, `9,795` wtd — dual high-volume & low-closure outlier), `06 Manhattan` (`86.82%` closed, `4,249` wtd), `03 Staten Island` (`86.92%` closed, `3,784` wtd).
  - **Slowest Duration among Bottom-10 Closure CBs:** `16 Brooklyn` (`88.10%` closed, `33.34h` median, `146.05h` IQR) and `08 Brooklyn` (`89.27%` closed, `20.91h` median, `107.96h` IQR).

### 2.2 Pillar 2 — Agency SLA & Closure Quality (All 14 Agencies)

- **Demand Concentration:** Top 2 agencies (`NYPD` `45.31%` + `HPD` `23.12%`) generate **`68.43%`** of citywide weighted volume; Top 5 (`NYPD`, `HPD`, `DSNY`, `DOT`, `DEP`) generate **`87.75%`** (`304,642` wtd).
- **NYPD Speed vs. Non-Action Mirage:** `NYPD` (`157,312` wtd / `39,328` raw) closes `99.99%` of requests with a `1.34h` median (`40.71%` `<1h`, `99.41%` within `24h`), yet **`76.09%`** of its closed volume (`119,691` wtd) is `Rapid / Non-Action Closure` (`23.91%` substantive).
- **Zero / Batch Closure Concentration:** `DOB` (`11.13%` of closed = `749` tickets) and `DOT` (`3.27%` of closed = `649` tickets) account for `81.90%` of all `1,707` zero-hour closures.
- **Structural Backlog Agencies (`>25%` Unclosed):**
  - `EDC` (`526` wtd): `0.00%` closed (`100.00%` unclosed).
  - `TLC` (`3,497` wtd): `20.39%` closed (`79.61%` unclosed, `73.73h` closed median).
  - `OOS` (`474` wtd): `44.09%` closed (`55.91%` unclosed, `259.14h` closed median).
  - `DPR` (`10,323` wtd): `51.54%` closed (`48.46%` unclosed, `208.84h` closed median).
  - `DOHMH` (`7,864` wtd): `63.80%` closed (`36.20%` unclosed, `165.94h` closed median).
  - `DOB` (`9,621` wtd): `69.94%` closed (`30.06%` unclosed, `79.63h` closed median).
  - `DCWP` (`2,081` wtd): `88.80%` closed, longest median resolution among major agencies at **`468.18h`** (`19.51` days, IQR `691.76h`).

### 2.3 Pillar 3 — Complaint Type Bottlenecks

- **Scope:** `170` distinct Complaint Types; `4` exact strings span multiple agencies (`Elevator`, `Graffiti`, `Highway Condition`, `Plumbing`); `39` Complaint Types meet `Weighted_Vol >= 2,000`.
- **Top 3 Volume Drivers (`34.82%` of citywide weighted demand):**
  1. `Illegal Parking` (`NYPD`): `59,448` wtd (`17.12%`), `99.99%` closed, `1.50h` median, `22.35%` substantive.
  2. `Noise - Residential` (`NYPD`): `35,004` wtd (`10.08%`), `99.99%` closed, `1.22h` median, `24.86%` substantive.
  3. `Heat/Hot Water` (`HPD`): `26,445` wtd (`7.62%`), `89.73%` closed, `41.15h` median, `78.43%` substantive.
- **Worst High-Volume Closure Bottlenecks (`Weighted_Vol >= 2,000`):**
  1. `Overgrown Tree/Branches` (`DPR`, `2,007` wtd): **`27.55%`** closed (`72.45%` backlog), `168.10h` median, `672.06h` IQR.
  2. `Maintenance or Facility` (`DPR`, `2,427` wtd): `62.34%` closed (`37.66%` backlog), `147.53h` median.
  3. `Damaged Tree` (`DPR`, `2,421` wtd): `66.13%` closed (`33.87%` backlog), `121.47h` median.
  4. `General` (`HPD`, `4,894` wtd): `72.31%` closed (`27.69%` backlog), `215.27h` median.
  5. `Street Light Condition` (`DOT`, `4,932` wtd): `74.17%` closed (`25.83%` backlog), `239.62h` median.
- **High-Volume Chronic Drag (`Volume x Duration`):** `Unsanitary Condition` (`HPD`, `14,343` wtd, `85.27%` closed, `214.55h` median) and `Plumbing` (`HPD`, `7,143` wtd, `86.55%` closed, `172.53h` median).

### 2.4 Pillar 4 — Channel Performance & Routing Friction

- **Channel Hierarchy:**
  - `Online`: `194,564` wtd (`56.05%`) | `92.08%` closed | `6.46h` median | `96.50%` full intake metadata.
  - `Mobile`: `66,282` wtd (`19.09%`) | `96.97%` closed | `2.06h` median (IQR `5.85h`) | `96.39%` full intake metadata (`99.86%` geo-tagged; `78.61%` NYPD traffic).
  - `Phone`: `62,393` wtd (`17.97%`) | `89.34%` closed | `28.55h` median (IQR `113.66h`) | `93.84%` full intake metadata (`32.93%` HPD, `25.78%` NYPD, `13.99%` DSNY).
  - `Unknown`: `23,917` wtd (`6.89%`) | `79.97%` closed (`20.03%` backlog) | `57.58h` median (IQR `231.30h`) | **`8.71%`** full intake metadata (`Location Type` present in only `8.78%`).
- **System Ingestion Artifact Discovery:** `DOB` (`9,621` wtd) is **`100.00%`** `Unknown` channel and `DOT` (`22,071` wtd) is **`55.84%`** `Unknown` channel (`12,324` wtd). Together, `DOT` (`51.53%`) and `DOB` (`40.23%`) comprise **`91.76%`** of all `Unknown` channel volume—proving `Unknown` channel friction is an agency API/external-system ingestion signature rather than citizen input omission.

## Slice 3 — Unique Insight Mining (Verified Metrics)

_Source: `notebooks/03_unique_insights.ipynb` | Frozen Snapshot: `2026-12-03`_

### 3.1 Insight 1 — The NYPD "Ghost Closure" & Violation-Confirmation Gap

- **NYPD Closed Decomposition (`39,326` raw / `157,304` weighted closed; `2` raw / `8` weighted unclosed):**
  - `>=1h` + Non-Action Resolution Text: `13,912` raw (`55,648` wtd, `35.38%` of NYPD closed, `2.70h` median).
  - `<1h` + Non-Action Resolution Text: `10,454` raw (`41,816` wtd, `26.58%` of NYPD closed, `0.45h` median).
  - `<1h` + Standard/Other Text (pure sub-hour rapid closure): `5,556` raw (`22,224` wtd, `14.13%` of NYPD closed, `0.51h` median).
  - `>=1h` + Substantive Resolution: `9,404` raw (`37,616` wtd, **`23.91%`** of NYPD closed, `2.63h` median).
- **Resolution Summary Audit (Share of NYPD Closed Weighted Volume):**
  - `"no criminal violation existed"`: `25.09%` (`39,464` wtd, `0.96h` median).
  - `"observed no evidence of a criminal violation at that time"`: `23.97%` (`37,704` wtd, `1.69h` median).
  - `"observed no criminal violation upon their arrival"`: `18.39%` (`28,932` wtd, `2.22h` median).
  - `"police action was not necessary"`: `13.84%` (`21,768` wtd, `0.92h` median).
  - **`"determined that a violation of law occurred"`:** **`13.03%`** (`20,504` wtd, `1.17h` median) — nearly 7 in 8 NYPD closures end without confirmed violation or enforcement action.
  - `"unable to gain entry"`: `3.49%` (`5,488` wtd) | `"does not fall under the jurisdiction"`: `1.15%` (`1,812` wtd).
- **Highest Non-Action NYPD Categories:** `Traffic` (`2,840` wtd, `8.31%` substantive, `87.46%` non-action text, `0.49h` median), `Panhandling` (`1,248` wtd, `15.71%` substantive), `Noise - Vehicle` (`5,048` wtd, `21.08%` substantive).

### 3.2 Insight 2 — The "Unknown Channel" API Ingestion Bifurcation

- **DOT Dual-Pipeline Split:**
  - `DOT_Direct_Citizen` (`Online`/`Mobile`/`Phone`, `9,746` wtd): `95.06%` closed, `124.90h` median, `0.00%` Zero/Batch, `100.00%` `Location Type` populated.
  - `DOT_Unknown_API` (`Unknown`, `12,325` wtd): `85.90%` closed, `29.83h` median, `5.27%` Zero/Batch, `3.28%` `Location Type` populated.
- **Extreme Unknown-Channel Operational Outliers:**
  - `DOB Real Time Enforcement` (`559` wtd): `99.82%` closed, `5.51h` median, **`44.90%` Zero/Batch closures**.
  - `DOB Building/Use` (`1,813` wtd): **`30.83%`** closed (`443.83h` median) | `DOB Special Projects Inspection Team (SPIT)` (`372` wtd): `52.15%` closed (`570.05h` median).
  - `DOT Street Light Condition` (`4,932` wtd): 100% routed via `Unknown` (`0.00%` `Location Type`, `74.17%` closed, `239.62h` median).

### 3.3 Insight 3 — Community Board Performance Paradox (Agency-Mix Illusion)

- Across every major Community Board, `NYPD` closes **`100.00%`** of tickets in `0.63h–2.41h` median, meaning headline CB closure differences are heavily governed by NYPD demand share vs. local Non-NYPD execution:
  - `11 Brooklyn` (`95.12%` headline closure) is buoyed by a **`67.88%` NYPD share** (`84.79%` Non-NYPD closure).
  - `01 Queens` (`86.82%` headline closure, 2nd lowest citywide) fails on **Non-NYPD execution (`70.81%` closed)** despite a `54.84%` NYPD share.
  - `16 Brooklyn` (`88.10%` closure, `34.02%` NYPD share) exhibits severe Non-NYPD duration drag at **`110.80h` median** (`0.63h` NYPD median).

### 3.4 Insight 4 — Temporal Regimes (October Heat Surge & Shift Inversion)

- **October Heating Season Capacity Shock (`HPD Heat/Hot Water`):**
  - `Oct 01–10`: `4,246` requests | `93.64%` closed | `31.56h` median.
  - `Oct 11–20`: `9,869` requests (`+132.4%`) | `87.70%` closed | `37.45h` median.
  - `Oct 21–31`: `12,330` requests (`+190.4%` vs. early Oct) | `90.00%` closed | **`48.52h` median** (`+53.7%` latency expansion under surge).
- **Day vs. Night & Weekend Inversion:**
  - `Weekday Day (08:00–19:59)` carries `49.08%` of weighted volume (`170,397` wtd) but posts the **lowest closure rate (`89.80%`)** and **longest median (`18.77h`)** because NYPD share drops to `33.91%`.
  - `Weekend Night (20:00–07:59)` posts `95.33%` closure and `2.40h` median because **`70.35%`** of intake is NYPD rapid/non-action triage.

### 3.5 Insight 5 — Cross-Agency Routing Splits (Identical Civic Issues, Divergent SLAs)

- **Noise Tri-Agency Split:** `NYPD` (`64,492` wtd across 6 categories, `99.99–100%` closed, `0.96–1.22h` median, `20–29%` substantive) vs. `DEP Noise` (`7,214` wtd, `98.41%` closed, `72.90h` median, `69.63%` substantive) vs. `EDC Noise - Helicopter` (`526` wtd, **`0.00%` closed / `100%` unclosed**).
- **Vehicle Removal Split:** `NYPD Abandoned Vehicle` (`6,612` wtd, `2.15h` median, `22.20%` substantive) vs. `DSNY Derelict Vehicles` (`3,085` wtd, `21.83h` median, **`99.19%` substantive**).
- **Building Systems Split:** `HPD Plumbing` (`7,143` wtd, `86.55%` closed, `172.53h`) vs. `DOB Plumbing` (`319` wtd, `75.55%` closed, `122.06h`); `DOB Elevator` (`1,624` wtd, `78.51%` closed, `134.14h`) vs. `HPD Elevator` (`202` wtd, `79.21%` closed, `203.58h`).

## Slice 4 — Spatial Pareto, Agency-Mix Decomposition & Prescriptive Simulation (Verified Metrics)

_Source: `notebooks/04_modeling_and_prescriptive.ipynb` | Frozen Snapshot: `2026-12-03`_

### 4.1 Hyper-Local Micro-Coordinate Pareto Concentration (`85,868` Unique ~11m Sites)

- **Extreme Spatial Power-Law Concentration:**
  - **Top `0.1%` (`85` sites):** Generates **`5.43%`** (`18,552` wtd) of all geo-tagged weighted demand (`54.3x` concentration factor).
  - **Top `1.0%` (`858` sites):** Generates **`15.14%`** (`51,732` wtd).
  - **Top `5.0%` (`4,293` sites):** Generates **`32.84%`** (`112,225` wtd).
  - **Top `10.0%` (`8,586` sites):** Generates **`45.11%`** (`154,173` wtd).
- **Top 3 Structural Anomaly Coordinates (Single-Point Failure Modes):**
  1. **`40.7642, -73.9202 | QUEENS` (Astoria / CB 01 Queens):** `588` raw `HPD General` tickets at a single ~11m coordinate with **`0.17%` closure rate (`587` unclosed)** — single-handedly accounts for `43.3%` of all unclosed `HPD General` tickets citywide (`1,355`) and drives `CB 01 Queens`'s bottom-2 closure ranking (`86.82%`).
  2. **`40.7207, -73.9842 | MANHATTAN` (Williamsburg Bridge / LES, CB 03 Manhattan):** `497` raw (`1,988` wtd) `NYPD Traffic` tickets (`100.00%` closed in `0.33h` median) — accounts for **`70.00%`** of all `2,840` weighted `NYPD Traffic` requests citywide.
  3. **`40.6483, -73.7883 | QUEENS` (JFK Airport):** `290` raw `TLC Taxi Complaint` tickets with **`1.38%` closure rate (`286` unclosed; `537.78h` closed median)**.

### 4.2 Kitagawa / Oaxaca-Blinder Agency-Mix Counterfactual Decomposition

_(Standardizing each segment to the citywide agency demand mix; citywide baseline = `91.68%`)_

- **Borough Decomposition (Structural Mix vs. True Within-Agency Execution):**
  - **Staten Island (`88.32%` actual, `-3.36 pp` vs. city):** Agency Mix Effect = **`-3.70 pp`** | True Execution Effect = **`+0.34 pp`** (`92.02%` mix-adjusted). Staten Island's headline deficit is **100%+ explained by lower NYPD share**; within-agency execution outperforms the citywide average.
  - **Manhattan (`90.59%` actual, `-1.10 pp` vs. city):** Agency Mix Effect = **`-1.40 pp`** | True Execution Effect = **`+0.30 pp`** (`91.98%` mix-adjusted).
  - **Queens (`90.88%` actual, `-0.80 pp` vs. city):** Agency Mix Effect = **`+0.61 pp`** | True Execution Effect = **`-1.41 pp`** (`90.27%` mix-adjusted) — **only borough with a genuine negative execution gap**, concentrated in `CB 01 Queens` HPD and JFK TLC queues.
  - **Bronx (`94.23%` actual, `+2.54 pp` vs. city):** Agency Mix Effect = **`+0.66 pp`** | True Execution Effect = **`+1.89 pp`** (`93.57%` mix-adjusted — strongest within-agency closure execution).
  - **Brooklyn (`92.00%` actual, `+0.32 pp` vs. city):** Agency Mix Effect = **`+0.69 pp`** | True Execution Effect = **`-0.37 pp`** (`91.32%` mix-adjusted).
- **Channel Decomposition (Proving Channel Gaps Are Routing-Mix Artifacts):**
  - **Mobile (`96.97%` actual, `+5.28 pp` vs. city):** **`+5.37 pp` agency-mix effect** (`78.61%` NYPD traffic), **`-0.09 pp` execution effect** (`91.59%` mix-adjusted).
  - **Unknown (`79.97%` actual, `-11.72 pp` vs. city):** **`-15.88 pp` agency-mix effect** (`91.76%` routed to `DOT`/`DOB`), **`+4.16 pp` execution effect** (`95.85%` mix-adjusted).

### 4.3 Prescriptive Intervention Portfolio Simulation

_(Baseline Citywide Weighted Unclosed Backlog = `28,869` [`8.32%`] | Baseline Closure Rate = `91.68%`)_

1. **Lever 1 — DPR Forestry Backlog Surge (`80%` of unclosed `Overgrown/Damaged Tree` resolved):** `-1,819` unclosed tickets -> City closure rises to **`92.21%`**.
2. **Lever 2 — EDC Helicopter Noise Automated ADS-B Telemetry Closure (`90%` closed):** `-473` unclosed tickets -> City closure rises to **`91.82%`**.
3. **Lever 3 — TLC Plate/Medallion Digital Summons Workflow (`20.4% -> 75.0%` closure):** `-1,893` unclosed tickets -> City closure rises to **`92.23%`**.
4. **Lever 4 — HPD Chronic-Building Proactive Inspection Blitz (`-50%` HPD backlog):** `-5,397` unclosed tickets -> City closure rises to **`93.24%`**.

- **Combined 4-Lever Portfolio (`16,378` targeted tickets):** Reclaims **`9,582` unclosed tickets (`33.19%` of NYC's entire unclosed backlog)**, cutting citywide backlog from `8.32%` to **`5.56%`** (`94.44%` citywide closure rate).

### 4.4 Intake-Time Predictive SLA Tail-Risk Model (Non-NYPD `>7d` or `Unclosed`)

- **Cohort & Architecture:** L2-regularized logistic regression trained purely on intake-time features (`Agency`, `Complaint Type`, `Borough`, `Channel`, `Late_Oct`, `Night_Intake`, `Is_Weekend`, `Missing_LocType`) across Non-NYPD requests (`Train N = 142,383` | `Holdout N = 47,461` | `Baseline Severe-Tail Rate = 40.88%`).
- **Holdout Discrimination:** **`ROC-AUC = 0.8365`** | **`PR-AUC = 0.7466`** at ticket creation (zero post-intake leakage).
- **Decile Calibration & Triage Lift:**
  - **Bottom Decile (`D1`, `4,815` tickets):** `5.42%` predicted risk -> **`1.93%` actual severe-tail rate** (`0.05x` lift).
  - **Top Decile (`D10`, `4,742` tickets):** `78.30%` predicted risk -> **`83.21%` actual severe-tail rate** (`2.04x` lift — a **`43.1x` risk separation** between `D1` and `D10` at intake).
- **Primary Intake Odds Ratios (`OR`):**
  - _Tail-Risk Amplifiers (`>7d` or `Unclosed`):_ `Street Light Condition` (`OR = 6.50`, `Log-Odds = +1.87`), `DPR` (`OR = 2.55`, `+0.93`), `TLC` (`OR = 2.53`, `+0.93`), `EDC` (`OR = 2.06`, `+0.72`), `HPD` (`OR = 2.03`, `+0.71`), `Other Complaint Types` (`OR = 1.90`, `+0.64`).
  - _Fast-Resolution Protectors:_ `Heat/Hot Water` (`OR = 0.10`, `-2.35`), `DSNY` (`OR = 0.14`, `-1.96`), `DHS` (`OR = 0.17`, `-1.80`), `Traffic Signal Condition` (`OR = 0.22`, `-1.51`), `DEP` (`OR = 0.30`, `-1.21`), `Street Condition` (`OR = 0.33`, `-1.11`).

### 4.5 Single-Point Micro-Coordinate Root-Cause Audits (Top 3 Anomalies)

1. **Astoria Gas-Outage Hold (`40.7642, -73.9202 | QUEENS`, CB 01 Queens — `625` raw/wtd):**
   - **`587` (`577` Online + `10` Phone) `Open` `HPD General - Cooking Gas` tickets (`0.00%` closed)** vs. `35` of `36` `HPD Heat/Hot Water` tickets closed at the exact same coordinate (`12.46h` Online median, `29.51h` Phone median).
   - _Root Cause:_ Statutory multi-agency lock—HPD cannot close `Cooking Gas` tickets until Con Edison and DOB Plumbing clear pressure tests, artificially depressing `HPD General` (`72.31%` closed) and making `CB 01 Queens` (`86.82%` closed) appear as a borough failure.
2. **Williamsburg Bridge Automated/Hyper-Reporter Loop (`40.7207, -73.9842 | MANHATTAN`, CB 03 Manhattan — `501` raw / `1,992` wtd):**
   - **`497` raw (`1,988` wtd) `NYPD Traffic - Truck Route Violation` tickets (`100%` Online, `100%` closed in `0.33h` median)**—a single intersection generates **`70.00%` of all `2,840` weighted `NYPD Traffic` volume citywide**, with `87.46%` ending in non-action text.
3. **JFK Airport Administrative Hearing Bottleneck (`40.6483, -73.7883 | QUEENS` — `446` raw/wtd):**
   - **`293` driver/service complaints (`168` Online + `84` Phone `Taxi Driver Complaint - Passenger`, `25` Online `FHV Passenger`, `16` Phone `Taxi Non-Passenger`) frozen in `In Progress` (`0.00%` closed)**, while `16` `TLC Lost Property` tickets at the same site close at `100%` (`67.31h` median).
