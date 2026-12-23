# Retail Store Scope 1 and 2 GHG Emissions Inventory, NYC 2022–2025

A reproducible Scope 1 and Scope 2 (location-based) greenhouse gas inventory for New York City retail stores, built in **R** under the **GHG Protocol Corporate Standard** with **U.S. EPA emission factors**, and mapped to **GRI, CDP, SASB, IFRS S2, and TCFD** disclosure requirements.

> **Real data, hypothetical portfolio.** Activity data are real, public NYC Local Law 84 (LL84) building-energy benchmarking records. The stores belong to many different owners and are grouped here as one hypothetical retail portfolio. This is not any company's disclosure.

The workflow follows the steps a corporate sustainability reporting team uses: collect activity data and emission factors, check data quality, calculate and verify emissions, reconcile against an independent source, and prepare disclosure-ready tables with a framework content index.

---

## Headline results (reporting year 2025)

| Metric | Value |
|---|---|
| Stores in boundary | 264 |
| Scope 1 (on-site fuel combustion) | 34,749 t CO₂e |
| Scope 2, location-based (purchased electricity and district steam) | 153,085 t CO₂e |
| Scope 1 + 2 | 187,834 t CO₂e |
| Intensity | 6.15 kg CO₂e per ft² |
| Energy consumed | 2,161,685 GJ (59.9% grid electricity) |
| Same-store trend, 124 stores, 2022 → 2025 | +11.5% |

Scope 2 is 81.5% of the 2025 total, and grid electricity alone is 75.2%. Ten stores account for 31.7% of 2025 emissions.

## Key findings

1. **Emission factor version matters.** The EPA GHG Emission Factors Hub 2025 reprints the original eGRID2023 rate for the NYC grid subregion (NYCW): 974.7 lb CO₂/MWh. EPA's June 2025 eGRID2023 revision 2 lowers it to 864.5 lb CO₂/MWh (−11.3%), the largest revision of all 27 subregions. Using the outdated rate would overstate electricity emissions by about 12.8% (roughly 17,000–20,000 t CO₂e per year). This inventory uses revision 2 and keeps the original rate for comparison.
2. **Year-over-year totals reflect reporting coverage, not just performance.** Missing electricity data rose from 6.2% of store records in 2022 to 36.2% in 2025, and included floor area grew 22%. Trends are therefore reported on a **same-store panel** of 124 stores that met every inclusion rule in all four years (the same idea as comparable-store sales).
3. **The 2024 → 2025 decrease was not a reduction.** Total emissions fell 3.6%. Split by cause (CDP 7.10.1): the 198 continuing stores rose 0.3% (+632 t), 66 stores added +46,577 t, and 88 stores that stopped reporting removed −54,192 t. The decrease comes from a change in which stores reported.
4. **Some buildings were reported twice.** Eleven store-years were the same building listed under two property IDs with identical electricity use. Removing them corrects a 4.0% overstatement in 2025 (7,543 t CO₂e). Every removed record is logged.
5. **Independent reconciliation.** Scope 1 matches ENERGY STAR Portfolio Manager in every year (97.4–99.6% of stores within ±2%). Scope 2 matches in 2024–2025 (about 98% of stores within ±2%). It differs in 2022–2023 because Portfolio Manager applied older grid rates for those years. With one factor version applied to every year, the inventory avoids that artificial trend.

## Workflow

| Notebook | Purpose | Main outputs |
|---|---|---|
| [`01_download.ipynb`](notebooks/01_download.ipynb) | Download LL84 retail-store records through the NYC Open Data API and the EPA factor workbooks. Extract tidy factor tables, compare eGRID versions, run verification checks, and write a download manifest with SHA-256 file fingerprints. | `data/raw/`, `data/reference/`, `download_manifest.json` |
| [`02_clean.ipynb`](notebooks/02_clean.ipynb) | Select fields, convert types, remove duplicate records, standardize units, flag data-quality issues, apply written inclusion rules, and build the same-store panel. | `data/interim/`, `dq_report_by_year.csv`, `exclusion_log.csv`, `row_reconciliation.csv` |
| [`03_calculate.ipynb`](notebooks/03_calculate.ipynb) | Remove double-counted buildings, apply factors by store, source, and gas, roll up to Scope 1 and 2, verify the math by hand, reconcile with Portfolio Manager, test grid-factor sensitivity, and benchmark against a published retailer disclosure. | `emissions_long.csv`, `emissions_by_store_year.csv`, `inventory_summary_by_year.csv`, `pm_reconciliation_*.csv`, `sensitivity_grid_factor.csv`, `double_count_log.csv`, `factors_applied.csv` |
| [`04_reporting_cdp_gri_tcfd.ipynb`](notebooks/04_reporting_cdp_gri_tcfd.ipynb) | Build disclosure tables (headline, by gas, by facility, energy, exclusions, AR5 vs AR6 GWP check, change from prior year, verification status), a 42-item content index across five frameworks with a TCFD view, and a written reporting note. | `disclosure_*.csv`, `reporting_content_index.csv`, `reporting_note.md` |

Every notebook explains why each step is taken, prints what it found, and ends with `stopifnot()` checks. These checks stop the run if a total, row count, or factor value doesn't match what's expected.

## Data sources

| Source | Used for |
|---|---|
| [NYC Building Energy and Water Data Disclosure (Local Law 84), CY2022–present](https://data.cityofnewyork.us/Environment/NYC-Building-Energy-and-Water-Data-Disclosure-for-/5zyy-y8am) | Store activity data: electricity, natural gas, fuel oil, district steam, floor area; Portfolio Manager emissions for reconciliation. Filter: `primary_property_type_self = 'Retail Store'` (1,471 records). |
| [EPA GHG Emission Factors Hub 2025](https://www.epa.gov/climateleadership/ghg-emission-factors-hub) | Stationary combustion factors (Table 1), steam (Table 7), and global warming potentials (Table 11, IPCC AR5) |
| [EPA eGRID2023 summary tables, revision 2 (June 2025)](https://www.epa.gov/egrid/summary-data) | Location-based Scope 2 electricity factors, subregion NYCW |

## Methodology

- **Standard:** GHG Protocol Corporate Accounting and Reporting Standard, and the GHG Protocol Scope 2 Guidance (location-based method).
- **Organizational boundary:** operational control. Each LL84 property classified as "Retail Store" is treated as one store.
- **Base year:** 2022, the first year available. Recalculation policy: recalculate if structural or methodology changes shift base-year emissions by 5% or more.
- **Scope 1:** natural gas and fuel oil burned on site.
- **Scope 2:** grid electricity (eGRID2023 rev. 2, NYCW) and district steam (EPA Hub Table 7).
- **Gases:** CO₂, CH₄, and N₂O, converted with IPCC AR5 100-year GWPs (CH₄ = 28, N₂O = 265). Using AR6 values changes the total by +0.006%, as tested in notebook 04 for IFRS S2.
- **Fuel oil #5 and #6:** LL84 reports them combined, so the higher No. 6 factor is applied (conservative).
- **Missing values:** a blank fuel or steam value is treated as zero use. A blank or zero electricity value is a data gap, so the record is excluded and logged.
- **Duplicate buildings (rule R5):** within a year, records with identical electricity use are treated as one building. One record is kept by a documented tie-break: more reporting years, then larger floor area, then higher fuel use.
- **Data-quality flags:** estimated values, meter alerts, intensity outliers, unit mismatches, and property-type disagreements are flagged and reported. Flagged records are kept unless an inclusion rule excludes them.

### Row accounting

1,471 raw records → 1,466 after removing 5 duplicate records → 1,112 included and 354 excluded → 1,101 store-years after removing 11 double-counted buildings.

The 354 exclusions break down as:
- 323 had missing or zero electricity.
- 28 were not retail according to Portfolio Manager.
- 3 had negative electricity purchases.

Every excluded record is listed with its reason in `outputs/exclusion_log.csv`.

## Results by year

Location-based, metric tons CO₂e. Totals cover reporting stores only. Use the same-store panel for trends.

| | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| Stores included | 279 | 272 | 286 | 264 |
| Scope 1 | 24,282 | 23,323 | 29,363 | 34,749 |
| Scope 2 (location-based) | 138,833 | 153,415 | 165,454 | 153,085 |
| Scope 1 + 2 | 163,114 | 176,737 | 194,817 | 187,834 |
| Intensity (kg CO₂e/ft²) | 6.30 | 6.49 | 6.80 | 6.15 |
| Electricity missing (% of records) | 6.2 | 8.2 | 27.8 | 36.2 |
| Same-store panel (124 stores), Scope 1 + 2 | 89,335 | 92,369 | 99,349 | 99,612 |
| Same-store change vs 2022 | — | +3.4% | +11.2% | +11.5% |

**Verification.** An independent hand calculation for one store matches to rounding error. Sources and gases add up to scope totals. The electricity CO₂e rate used (865.615 lb/MWh) is within 0.02% of eGRID's published value (865.744).

## Reporting framework mapping

The content index (`outputs/reporting_content_index.csv`) maps 42 disclosure requirements and gives the status, the answer, and where in the outputs each one is supported. If an item isn't reported, it gives the reason.

| Framework | Items | Reported | Partial | Not reported |
|---|---|---|---|---|
| GRI 305 / GRI 102 (Climate Change 2025) | 12 | 10 | 0 | 2 |
| CDP Climate Change, Module 7 | 12 | 9 | 3 | 0 |
| SASB CG-MR (Multiline and Specialty Retailers) | 5 | 4 | 0 | 1 |
| IFRS S2 | 2 | 1 | 1 | 0 |
| TCFD | 11 | 0 | 2 | 9 |
| **Total** | **42** | **24** | **6** | **12** |

- **GRI:** every item is mapped to both GRI 305-1 to 305-5 and the new GRI 102: Climate Change 2025, which replaces GRI 305-1 to 305-5 for reports published on or after 1 January 2027.
- **TCFD:** this inventory supports Metrics and Targets (a) and (b) in part, with GHG Protocol Scope 1 and 2 emissions, energy, and intensity. The other nine recommended disclosures need company information, so they're marked not reported with a reason. Those are Governance, Strategy, Risk Management, and targets. TCFD disbanded in 2023, and its recommendations are now part of [IFRS S2](https://www.ifrs.org/sustainability/tcfd/).
- **Not reported, with reasons:** market-based Scope 2 (needs energy contracts and renewable energy certificates), refrigerants and fleet (not in LL84 data), Scope 3, renewable share, reductions from initiatives, emissions targets, and third-party verification.

The written note is in [`outputs/reporting_note.md`](outputs/reporting_note.md). It covers the boundary and method, gross emissions, breakdowns, exclusions, the change from the prior year, and the limitations.

## Limitations

- **Hypothetical portfolio.** The stores aren't under common ownership, so governance, strategy, targets, and market-based Scope 2 can't be reported.
- **Partial Scope 1.** Refrigerants and mobile combustion aren't in the source data, so Scope 1 is understated relative to a full corporate inventory.
- **Excluded stores.** Stores with missing electricity data are excluded. Their estimated size is about 15.6% of the true 2025 total, which is disclosed under CDP 7.4.1.
- **Stores with no fuel reported.** A blank fuel value is treated as zero use, so these stores are treated as all-electric. This assumption hasn't been tested separately, so Scope 1 may be slightly understated.
- **Factor lag.** eGRID is published about two years after its data year, so eGRID2023 is applied to 2022–2025.
- **Late filings.** The LL84 dataset is updated after filing deadlines. The download manifest records row counts and file fingerprints, so a later download can be compared.
- **Not verified.** Results haven't been verified by a third party.

## Reproduce the analysis

1. Install R 4.3 or newer from [CRAN](https://cran.r-project.org/), and install [JupyterLab](https://jupyter.org/install).
2. In an R console, install the packages and register the R kernel:
   ```r
   install.packages(c("tidyverse", "readxl", "httr2", "digest", "jsonlite", "IRkernel"))
   IRkernel::installspec()
   ```
3. Clone the repository and start JupyterLab from the project folder:
   ```bash
   git clone https://github.com/MutchkaJS/ghg-inventory-retail.git
   cd ghg-inventory-retail
   jupyter lab
   ```
4. Run the notebooks in order: `01_download` → `02_clean` → `03_calculate` → `04_reporting_cdp_gri_tcfd`. For each one, choose Kernel → Restart Kernel and Run All Cells, and check that the kernel shown at the top right is **R**.
5. Notebook 01 downloads fresh data. If NYC Open Data has added late filings, row counts will differ from the manifest and the checks will report it. To reproduce the published numbers exactly, use the files in `data/raw/`.

Tested with R 4.5.2. The last cell of each notebook prints `sessionInfo()` with exact package versions.

## Repository structure

```
ghg-inventory-retail/
├── notebooks/
│   ├── 01_download.ipynb                 # download data and factors, extract, verify, manifest
│   ├── 02_clean.ipynb                    # clean, data-quality flags, inclusion rules, same-store panel
│   ├── 03_calculate.ipynb                # Scope 1 and 2 by store, source, gas; reconciliation; sensitivity
│   └── 04_reporting_cdp_gri_tcfd.ipynb   # disclosure tables, 42-item content index, reporting note
├── data/
│   ├── raw/          # source downloads, unchanged, plus download_manifest.json (SHA-256)
│   ├── reference/    # tidy emission-factor tables
│   └── interim/      # cleaned store-year tables
├── outputs/          # data-quality logs, emissions tables, reconciliation, disclosures, reporting note
└── tableau/          # Tableau Public story (documented in its own README)
```

## Dashboard

The results are also in progress to be presented as an eight-page Tableau Public story built from the files in `outputs/`. The pages are: headline inventory, emission sources, top-emitting stores, the 2024 → 2025 change, data completeness, the emission-factor check, double counting, and reporting readiness. The dashboard has its own README in `tableau/`, so it isn't covered in this document.

## Author

John Mutchka, data analyst, M.S. Data Analytics
[GitHub](https://github.com/MutchkaJS) · [LinkedIn](https://www.linkedin.com/in/johnmutchka) · [Tableau Public](https://public.tableau.com/app/profile/john.mutchka)
