# Scope 1 and 2 GHG reporting note: NYC retail store portfolio, calendar year 2025

Portfolio project using real NYC Local Law 84 (LL84) building-energy data. The stores belong to many different owners and are grouped here as one hypothetical portfolio, so this is not any real company's disclosure.

## Boundary and method

- **Organization:** 264 retail stores reporting under LL84 in 2025, treated as one hypothetical portfolio.
- **Consolidation approach:** Operational control.
- **Standard:** GHG Protocol Corporate Standard; Scope 2 Guidance (location-based method).
- **Emission factors:** EPA GHG Emission Factors Hub 2025 (Tables 1, 7); eGRID2023 rev2 (NYCW); IPCC AR5 GWP-100.
- **Base year:** 2022, the first calendar year available. Base-year recalculation policy: recalculate if structural or methodology changes shift base-year emissions by 5% or more.
- **Gases:** CO2, CH4, N2O. HFCs, PFCs, SF6 and NF3 not calculated (no refrigerant or process data). Biogenic CO2: 0.

## Gross emissions (metric tons CO2e)

| Year | Role | Stores | Scope 1 | Scope 2 (location) | Scope 2 (market) | Scope 1+2 |
| --- | --- | --- | --- | --- | --- | --- |
| 2022 | Base year | 279 | 24,282 | 138,833 | not available | 163,114 |
| 2023 | Past year | 272 | 23,323 | 153,415 | not available | 176,737 |
| 2024 | Past year | 286 | 29,363 | 165,454 | not available | 194,817 |
| 2025 | Reporting year | 264 | 34,749 | 153,085 | not available | 187,834 |

**Same-store trend (124 stores reporting in all four years):** Scope 1+2 changed +11.5% from 2022 to 2025; intensity changed +4.5%. Use this, not the all-store totals, for performance over time.

## Emissions by gas, 2025

| Scope | Gas | Metric tons of gas | t CO2e |
| --- | --- | --- | --- |
| Scope 1 | CO2 | 34710 | 34,708.5 |
| Scope 1 | CH4 | 0.6994 | 19.6 |
| Scope 1 | N2O | 0.07839 | 20.8 |
| Scope 2 (location-based) | CO2 | 152900 | 152,886.3 |
| Scope 2 (location-based) | CH4 | 3.813 | 106.8 |
| Scope 2 (location-based) | N2O | 0.3486 | 92.4 |

## Intensity and energy

- **GHG intensity (Scope 1+2, location-based):** 6.15 kg CO2e/ft2 (66.2 kg/m2) in 2025, vs. 6.30 kg/ft2 in 2022.
- **Energy consumed:** 2,161,685 GJ (600,468 MWh); 59.9% from grid electricity; renewable share not available.

## Change from 2024

| Reason | Stores | Change (t CO2e) | % of prior year |
| --- | --- | --- | --- |
| Continuing stores: change in energy use | 198 | 632 | +0.3% |
| Stores added to the boundary | 66 | 46,577 | +23.9% |
| Stores removed from the boundary | 88 | -54,192 | -27.8% |
| Change in methodology / emission factors | n/a | 0 | +0.0% |

## Exclusions

| Source excluded | Scope | Reason | Est. % of total, 2025 |
| --- | --- | --- | --- |
| Stores with missing/zero electricity | 1 and 2 | Data gap in LL84 (rule R1/R1b); size estimated from median intensity | 15.6 |
| Refrigerant leaks (HFCs) | 1 | No refrigerant data in LL84 | n/a |
| Company vehicles / fleet | 1 | Not a building-energy source; not in LL84 | n/a |
| Market-based Scope 2 | 2 | No renewable-purchase or supplier-rate data | n/a |
| Distribution centers and offices | 1 and 2 | Boundary is retail stores (LL84 'Retail Store' type) only | n/a |

## Data quality and verification

- No third-party verification. Internal controls: independent hand calculation; sum checks; factor check against eGRID; store-by-store reconciliation with ENERGY STAR Portfolio Manager; duplicate-building check (R5).
- Reconciliation with Portfolio Manager, 2025: Scope 1 median ratio 1.000; Scope 2 median ratio 1.000. In 2022-2023, Portfolio Manager used older grid factors and didn't restate those years. This inventory applies one factor version to all years.
- GWPs: IPCC AR5 (EPA Hub). Using AR6 (IFRS S2 B21-B22) changes the 2025 total by +0.006%.

## Framework note

GRI 102: Climate Change 2025 replaces GRI 305-1 to 305-5 for reports published on or after 1 January 2027. Disclosures are mapped to both (305-1 -> 102-5, 305-2 -> 102-6, 305-4 -> 102-8, 305-5 -> 102-4). The full content index is in `outputs/reporting_content_index.csv`.

TCFD (now part of IFRS S2): this inventory supports Metrics and Targets (a) and (b) in part. Governance, Strategy, Risk Management and targets need company information, so those 9 recommended disclosures are marked not reported with a reason.

## Sources

- GRI 305: Emissions 2016 - https://www.globalreporting.org/publications/documents/english/gri-305-emissions-2016/
- GRI 102: Climate Change 2025 - https://www.globalreporting.org/publications/documents/english/gri-102-climate-change-2025/
- CDP 2025 Full Corporate Questionnaire, Module 7 - https://cdn.cdp.net/cdp-production/cms/guidance_docs/pdfs/000/005/688/original/Full_Corporate_Questionnaire_Module_7.pdf
- SASB / IFRS S2 Industry-based Guidance, Vol. 6 (CG-MR) - https://www.ifrs.org/content/dam/ifrs/publications/pdf-standards-issb/english/2023/issued/part-b/ifrs-s2-ibg-volume-6-multiline-and-specialty-retailers-and-distributors-part-b.pdf
- IFRS Foundation, ISSB and TCFD - https://www.ifrs.org/sustainability/tcfd/
- TCFD recommended disclosures (UK government guidance table) - https://www.gov.uk/government/publications/tcfd-aligned-disclosure-application-guidance/task-force-on-climate-related-financial-disclosure-tcfd-aligned-disclosure-application-guidance--2
- IFRS S2 Climate-related Disclosures - https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2026/issued/issbs2.html
- GHG Protocol GWP values (Aug 2024) - https://ghgprotocol.org/sites/default/files/2024-08/Global-Warming-Potential-Values%20(August%202024).pdf
- EPA GHG Emission Factors Hub - https://www.epa.gov/climateleadership/ghg-emission-factors-hub
- EPA eGRID summary data - https://www.epa.gov/egrid/summary-data
- NYC LL84 data - https://data.cityofnewyork.us/Environment/NYC-Building-Energy-and-Water-Data-Disclosure-for-/5zyy-y8am
