<h1 align="center">Group Operational Asset Lifecycle Analytics</h1>

<p align="center">
Power BI semantic model and report on the health, replacement priorities and register quality of the energy assets of a multi-OpCo telecom infrastructure group.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Power%20BI-PBIP-0F766E" alt="Power BI PBIP">
<img src="https://img.shields.io/badge/DAX-171%20measures-0F766E" alt="DAX">
<img src="https://img.shields.io/badge/Power%20Query-M-0F766E" alt="Power Query">
<img src="https://img.shields.io/badge/Data-100%25%20synthetic-E8590C" alt="Synthetic data">
</p>

> **All data in this repository is synthetic.** It was generated to look like the real operations of a multi-country operator, with realistic problems built in (untested batteries, missing dates, duplicate serial numbers, undocumented changes). No real company data is used.

![Overview page](images/page1_overview.png)

---

## Project Background

The Group is a fictional operator of telecom sites in five countries (OpCo A to E), modelled on a sample of 600 sites. Each site is powered by a -48 V DC system: rectifiers, batteries, sometimes a generator or solar, housed in a shelter. Over 2,200 of these assets are in service, and the Group Head of Operations needs to answer three questions:

- Which assets are getting old or weak, and where?
- Which batteries should be replaced first, and what does it cost to wait?
- Can the asset register be trusted to answer the first two?

The project covers the period January 2022 to November 2026, with a snapshot date of 30 November 2026. Report pages show the **last 12 months** against the 12 months before.

Key insights and recommendations focus on the following areas:

- **Asset health:** battery state of health (SoH), failures, assets near the end of their design life, and the battery models that fail most.
- **CAPEX prioritisation:** a transparent risk score that ranks batteries, the budget it needs, and the cost of waiting for a failure.
- **Governance:** asset changes without an approval record, approval delays, register completeness and duplicate serial numbers.

---

## Executive Summary

| | |
|---|---|
| **Scope** | 5 OpCos, 600 sites, 2,895 assets (2,276 in service) |
| **Batteries tested** | 335 of 778 in service (43%), 443 not tested |
| **Batteries below 80% SoH** | 87 (26% of those tested), down from 94 last year |
| **Priority batteries (risk score 60 or more)** | 48, about **$158k** to replace, 24% of the 2026 CAPEX budget |
| **Cost of waiting** | $7.7k per reactive replacement against $4.2k planned, **+85%** |
| **Undocumented asset changes** | 25 of 168 in the last 12 months (15%) |

**Three findings stand out.**

1. **Exposure is concentrated.** OpCo D has 43% of its tested batteries below 80%, against 20% in OpCo A, and the model VC-48-200 fails 38.9 times per 100 installed, far above the other models.
2. **Waiting is more expensive than replacing.** Replacing the 48 priority batteries on plan costs about $158k. If they all failed first, the same 48 would cost about $369k at the reactive cost per replacement (illustrative).
3. **The register limits the analysis.** 57% of batteries are untested, 306 in-service assets have no commissioning date, and 41 serial numbers are shared by 82 assets. Any lifecycle plan built on this register is partly blind.

![CAPEX page](images/page2_capex.png)

![Governance page](images/page3_governance.png)

---

## Dataset Structure and ERD

The database consists of nine source tables, with a total of about 11,000 records, plus a calendar table and a derived risk table built in Power Query.

| Table | Rows | Content |
|---|---:|---|
| `opco` | 5 | Operating companies |
| `sites` | 600 | Region, site type, criticality (A, B, C), load in kW, grid quality |
| `assets` | 2,895 | Every asset with model, serial, commissioning date, design life, status |
| `battery_tests` | 2,324 | Capacity tests: measured capacity, SoH, backup time |
| `failures` | 380 | Failures with duration, downtime, cause, SLA penalty, emergency cost |
| `interventions` | 4,097 | Preventive and corrective maintenance with cost |
| `asset_changes` | 694 | Removals, transfers, modifications with approval level, date and delay |
| `capex_budget` | 25 | Yearly budget and spend per OpCo |
| `cost_reference` | 8 | Unit replacement costs and design life per category |

![ERD](images/erd.png)

The same model as seen in Power BI Desktop (Model view):

![Power BI model view](images/model_view.PNG)

**Modelling notes**

- **Constellation of star schemas.** Four shared (conformed) dimensions (OpCo, site, asset, date) and seven fact tables. Every fact carries its own keys and relates directly to the dimensions it needs. Dimensions are never related to each other.
- `Fact_AssetRegister` holds one row per asset, so assets can be counted by OpCo, site or category. Descriptive columns (category, model, in-service status) stay in `Dim_Asset`.
- `Fact_BatteryRisk` is built in Power Query: latest test per battery within 12 months, joined to site criticality, with the risk score and replacement cost.
- `Dim_Date` drives the "last 12 months" window and the comparison with the previous year. All time logic is relative to a `SnapshotDate` parameter.
- All 171 measures live in one `Metrics` table, organised in display folders per page. Colour, text and SVG data-bar measures are used so the visuals stay light.
- Raw data is deliberately messy (model names such as `VC48200`, `vc-48-200` and `VC 48 200`). Cleaning is done in Power Query, not in the source files.

---

## From Raw Data to Semantic Model

The model is a **constellation of star schemas** (also called a fact constellation or galaxy schema), as built in a data warehouse. Several fact tables share the same dimensions, and each fact forms a star with the dimensions it uses. Dimensions describe things (OpCos, sites, assets, dates). Facts record events and measurements (tests, failures, interventions, changes, budget, the asset register). Each fact table carries the keys of the dimensions it needs, relationships are one-to-many and filter from dimension to fact in a single direction, and dimensions are never related to each other.

| Table | Role | Grain (one row per...) | Key |
|---|---|---|---|
| `Dim_OpCo` | Dimension | OpCo | `opco_id` |
| `Dim_Site` | Dimension | Site | `site_id` |
| `Dim_Asset` | Dimension | Asset (in service or retired) | `asset_id` |
| `Dim_Date` | Dimension | Day | `Date` |
| `Dim_CostReference` | Reference | Asset category | `category` |
| `Fact_AssetRegister` | Fact | Asset | `asset_id` |
| `Fact_BatteryTest` | Fact | Capacity test | `test_id` |
| `Fact_Failure` | Fact | Failure event | `failure_id` |
| `Fact_Intervention` | Fact | Maintenance or replacement action | `intervention_id` |
| `Fact_AssetChange` | Fact | Change record (removal, transfer, modification) | `change_id` |
| `Fact_Capex` | Fact | OpCo and year | `opco_id` + `year` |
| `Fact_BatteryRisk` | Derived fact | Tested battery (latest test in the last 12 months) | `asset_id` |

**Bus matrix.** Which shared dimensions each fact table uses. The same `Dim_Asset` filters every fact in the same way, so one slicer works across tests, failures, changes and budget:

| Fact | Dim_OpCo | Dim_Site | Dim_Asset | Dim_Date |
|---|:---:|:---:|:---:|:---:|
| `Fact_AssetRegister` | x | x | x | |
| `Fact_BatteryTest` | x | x | x | x |
| `Fact_Failure` | x | x | x | x |
| `Fact_Intervention` | x | x | x | x |
| `Fact_AssetChange` | x | | x | x |
| `Fact_BatteryRisk` | x | x | x | |
| `Fact_Capex` | x | | | |

**How the model was built**

1. **Define the questions first.** Which batteries are weak, which to replace, can the register be trusted. Every table and measure exists to answer one of them.
2. **Generate the raw CSV files.** One file per source table, with realistic problems built in.
3. **Load with parameters.** Power Query reads the files from a `DataFolder` parameter. A `SnapshotDate` parameter fixes the reporting date, so the report never depends on today's date.
4. **Clean in Power Query, not in the files.** Standardise manufacturer and model names, type every column, flag duplicate serial numbers and assets without a commissioning date.
5. **Shape the tables.** Keep facts narrow and dimensions descriptive. Hide technical keys and columns that users should not drag into visuals.
6. **Add what the source lacks.** A `Dim_Date` table for time logic, and `Fact_BatteryRisk`, built in Power Query by joining the latest test of each battery to its site criticality and scoring it.
7. **Create the relationships.** Each fact links directly to the dimensions it needs, through its keys. One-to-many, from dimension to fact, single direction. Dimensions are never related to each other, so there is only one filter path from a dimension to a fact.
8. **Write the measures.** Windows are computed once as variables (last 12 months, same window last year) and reused. Measures are grouped in display folders per page.
9. **Build the report on the measures.** Tiles, narrative sentences, colours and data bars all come from measures, so the report follows the filters.
10. **Test against an independent calculation.** The measures were checked against a separate Python calculation of the same figures.

---

## Calibration and Realism

The data is synthetic, but its orders of magnitude are checked against public figures from a listed tower company.

| Indicator | Public benchmark (Helios Towers, FY2025) | This project |
|---|---|---|
| Network size | 14,746 sites in 9 countries | 600 sites in 5 OpCos (a sample) |
| Tenants per site | 2.17 | 2.2 |
| Power uptime | 99.99% | 99.994% |
| Power downtime per site | about 1 min 10 s per week | 0.6 min per week |

Notes on the comparison:

- **Downtime is lower here** because the project counts only downtime caused by equipment failures, while the public figure covers every cause.
- **Public sources:** Helios Towers [FY2025 results](https://www.heliostowers.com/media/pk3lowr4/ht-fy-25-rns-front-half-vfinal.pdf) and [annual report 2025](https://www.heliostowers.com/media/xsah0cdh/helios-towers-annual-report-2025-interactive.pdf). Helios Towers is used only as a public reference. This project does not use its data.
- **Built-in problems:** the generator adds the issues that real registers show: batteries never tested, inconsistent model names, missing commissioning dates, duplicate serial numbers, changes without approval.

---

## Insights Deep-Dive

### Asset Health

![Overview KPIs](images/charts/p1_kpi_tiles.png)

- **87 tested batteries are below 80% SoH, 29 below 70%.** Last year the figures were 94 and 36. 14 of the 87 are at critical (class A) sites.
- **Failures fell from 87 to 77 and failure cost fell 11%, to $592k.** Power uptime is 99.994%, about 0.6 minutes of outage per site per week.

![Equipment failures by month](images/charts/p1_failures_by_month.png)

- **Failures peak in February and June (11 each)** and are lowest in May (2).

![OpCo exposure](images/charts/p1_opco_exposure.png)

- **OpCo D is the most exposed OpCo:** 43% of tested batteries below 80%, average SoH 81.0%, and only 30% of its batteries tested. OpCo A is the best: 20%, 88.4%, 58% tested. Low test coverage means the real exposure of OpCo D may be higher.

![Assets near end of life](images/charts/p1_assets_near_end_of_life.png)

- **End of life is a rectifier wave.** 49 rectifiers are already past design life and 122 more reach it within 24 months. For batteries it is 39 past and 57 within 24 months. Solar controllers are the most advanced proportionally: 33 past of 142.

![Battery models to watch](images/charts/p1_battery_models_to_watch.png)

- **VC-48-200 is the battery model to watch:** 38.9 failures per 100 installed, followed by ES-48-150 (25.5), UX-48-400 (23.8) and PM-48-300 (23.0). The two Li-ion models, UL-48-200 and VL-48-100, are at 2.0 and 0.0.

### CAPEX Prioritisation

![CAPEX KPIs](images/charts/p2_kpi_tiles.png)

Each tested battery gets a **risk score out of 100**:

| Component | Weight | Rule |
|---|---:|---|
| Capacity (SoH) | 40 | 0 at 100% SoH, full weight at 60% or below |
| Age against design life | 25 | Age divided by design life, capped at 1 |
| Backup time | 20 | Full weight at 2 h or less, zero at 6 h or more |
| Site criticality | 15 | A = 15, B = 7.5, C = 0 |

A score of **60 or more** puts a battery in the priority list.

![Batteries to replace first](images/charts/p2_batteries_to_replace_first.png)

- **48 batteries (14% of those tested) are priority, for an estimated $158k**, an average of $3.3k per battery. That is 24% of the 2026 CAPEX budget of $658k.
- **The top of the list is clear.** B-BAT0250 scores 97.4: 58% SoH, 7.9 years old, 2.5 hours of backup, at a class A site. Three of the top eight are VC-48-200, the model flagged in the overview.

![Battery health bands](images/charts/p2_battery_health_bands.png)

- **Battery health is skewed to the good side, but the tail matters:** 10 batteries below 60%, 19 at 60 to 70%, 58 at 70 to 80%, 99 at 80 to 90% and 149 at 90% or more.

![CAPEX by OpCo](images/charts/p2_capex_by_opco.png)

- **CAPEX is 9% over budget:** $716k spent against $658k (109%). OpCo A is at 138% and OpCo D at 125%, while OpCo E is under budget at 79%.
- **Planned work is only 54% of replacements** (77 planned, 65 after a failure), up 12 points on last year. OpCo A plans 88% of its work, OpCo E only 7%.

![Cost of waiting for a failure](images/charts/p2_cost_of_waiting.png)

- **Waiting costs 85% more per replacement:** $7.7k after a failure against $4.2k planned. The extra is $1.3k on the equipment purchase, $1.7k of SLA penalties and $0.5k of emergency call-out. The purchase premium is an assumption of the synthetic data: it stands for emergency buying (express freight, no framework price).

### Governance

![Governance KPIs](images/charts/p3_kpi_tiles.png)

- **Register completeness is 87%,** and approvals take 9.2 days on average. 25 of 168 changes in the last 12 months have no approval record.

![Asset changes by month](images/charts/p3_changes_by_month.png)

- **25 of 168 asset changes in the last 12 months have no approval record (15%),** down 4 points on last year.

![Governance by OpCo](images/charts/p3_governance_by_opco.png)

- **OpCo B and OpCo C are at 24% undocumented changes,** OpCo A at 4%.
- **41 serial numbers are shared by 82 assets,** and 34 assets have no serial at all. OpCo A has the most duplicates (32 assets). Duplicate serials make it impossible to track warranty, transfers or theft.

![Register completeness](images/charts/p3_register_completeness.png)

- **306 in-service assets have no commissioning date,** which also removes them from the end-of-life view. Shelters (82%) and UPS (83%) are the least complete. OpCo D has no date for 34% of its assets, against 2% in OpCo A.

![Approval delays](images/charts/p3_approval_delays.png)

- **Approvals take 9.2 days on average,** 14.8 days at Group level against 6.9 at OpCo level. 24 approvals took more than 14 days, 3 more than last year, and 15 of them are Group-level removals.

---

## Recommendations

Based on the insights above, these are the actions the Group could take.

### Asset health

- **Close the test gap first.** 443 batteries have never been tested in the last 12 months. Start with OpCo D (30% coverage) and with class A sites.
- **Investigate the VC-48-200 model.** At 38.9 failures per 100 installed it is the strongest signal in the data. Check batch numbers and operating temperature before ordering more.
- **Plan the rectifier wave.** 122 rectifiers reach their design life within 24 months. Phase the replacements instead of absorbing them in one year.

### CAPEX

- **Fund the 48 priority batteries on plan,** about $158k, starting with those that score above 80.
- **Move from reactive to planned work.** Set a target planned share per OpCo and review the OpCos below 50% (C, E, B) each quarter.
- **Add a replacement-or-transfer check** before ordering new batteries, so that healthy batteries from sites that have been decommissioned or downsized are considered first (see Roadmap).

### Governance

- **Make approval mandatory in the workflow,** not after the fact. Focus on OpCo B and OpCo C.
- **Agree a 14 day target for Group-level approvals** and report it monthly.
- **Clean the register:** assign dates to the 306 assets, resolve the 41 duplicate serials, and block new assets without a serial number.

---

## Methodology and Assumptions

- **SoH threshold:** a battery is considered at end of life below 80% of rated capacity, in line with IEEE 1188 practice for lead-acid batteries.
- **Autonomy (backup time)** is measured capacity x 48 V x 0.8 (usable share) divided by the site load. Load changes autonomy, not the ageing rate, in this dataset.
- **Replacement cost:** $14 per Ah for VRLA, $32 per Ah for Li-ion (`cost_reference.csv`).
- **Windows:** "last 12 months" ends on the snapshot date; the comparison uses the same window one year earlier.
- **Undocumented change:** a change with no approval record. **Duplicate serial:** the same serial number on more than one asset.
- **Only tested batteries are scored,** so untested batteries are excluded from the risk score and from the priority list.

**Limitations**

- Synthetic data: the patterns are realistic but the numbers say nothing about any real operator.
- The risk score weights are a documented judgement, not a fitted model. They are easy to change in `Fact_BatteryRisk` and in the measure definitions.
- The model uses region, not city, so geographic proximity between sites is approximate.
- Battery ageing in the dataset depends on age, site load and grid quality, not on temperature. Real fleets also show a strong heat effect (hotter shelters age batteries faster), so climate is deliberately left out of the analysis.
- Downtime counts equipment failures only, so uptime is slightly better than a real operator's.
- The replacement cost premium after a failure is an assumption, not a measured value.

---

## Technical Implementation

| Layer | Tools |
|---|---|
| Data generation | Python (pandas, numpy), with seeded quality issues |
| Data preparation | Power Query (M), parameters `DataFolder` and `SnapshotDate` |
| Semantic model | TMDL, constellation of star schemas (4 shared dimensions, 7 fact tables), 171 DAX measures in display folders |
| Report | PBIR, three pages, custom theme, SVG data bars in tables |
| Version control | PBIP format, so the model and report are text files that diff cleanly |

---

## How to Run

1. Clone or download this repository.
2. Open `Portfolio/Portfolio.pbip` in **Power BI Desktop** (enable the PBIR preview feature if asked).
3. In **Transform data > Manage parameters**, set `DataFolder` to the full path of the `data` folder.
4. Click **Refresh**. `SnapshotDate` is set to 2026-11-30.

---

## Repository Structure

```
.
├── README.md
├── images/                  Screenshots and ERD
└── Portfolio/
    ├── Portfolio.pbip
    ├── Portfolio.SemanticModel/   Tables, relationships, measures (TMDL)
    ├── Portfolio.Report/          Pages, visuals, theme (PBIR)
    └── data/                      Nine synthetic CSV files
```

---

## Roadmap

- **Transfer candidates:** suggest battery swaps between sites of the same region, matching technology and -48 V system, with a donor battery above 80% SoH and the autonomy gain.
- Clickable navigation between pages.

---

## About

Built by **Dagan**, energy engineer with 10+ years of experience across critical energy and telecom infrastructure (150+ sites), working on data analysis and decision support for maintenance and replacement planning.

[LinkedIn](https://www.linkedin.com/) · Questions and feedback are welcome through issues.
