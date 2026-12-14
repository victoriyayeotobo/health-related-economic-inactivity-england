# Data Source and Acquisition Register

## Health-Related Economic Inactivity in England

## 1. Purpose

This document records the datasets acquired throughout the investigation, including their origins, extraction parameters, statistical definitions, quality limitations and validation outcomes.

The register supports transparency, reproducibility and data quality assurance.

## 2. DS001 — Annual Population Survey

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset | Annual Population Survey |
| Publisher | Office for National Statistics (ONS) |
| Distribution platform | NOMIS |
| Dataset reference | APSNEW |
| Acquisition date | 8 December 2026 |
| Latest selected release | 20 October 2026 |
| File format | CSV |
| Survey basis | Residence-based |
| Geography | England |
| Geographical classification | District and unitary authorities, April 2023 |
| Population | Individuals aged 16–64 |
| Local authorities | 296 |
| Reporting periods | 8 |
| Area-period observations | 2,368 |
| Selected statistical variables | 23 |
| Confidence interval level | 95% |

**Source:** [NOMIS — Annual Population Survey](https://www.nomisweb.co.uk/datasets/apsnew)

## 3. File Inventory

| File | Purpose |
|---|---|
| nomis_aps_economic_inactivity_england_2019_2026_initial.csv | Original extraction retained for audit purposes |
| nomis_aps_economic_inactivity_england_2019_2026.csv | Corrected primary dataset |

**Storage location:** `03_data/raw/`

Original source files will remain unchanged. Data transformations will be performed separately using Power Query.

## 4. Extraction Parameters

### 4.1 Geographical Selection

Local authorities were selected across all nine English regions:

- East of England
- East Midlands
- London
- North East
- North West
- South East
- South West
- West Midlands
- Yorkshire and The Humber

Scotland and Wales were excluded in accordance with the project scope.

The April 2023 district and unitary authority classification was selected to support detailed geographical analysis.

### 4.2 Reporting Periods

| Reporting year | Survey period |
|---|---|
| 2019 | July 2018 – June 2019 |
| 2020 | July 2019 – June 2020 |
| 2021 | July 2020 – June 2021 |
| 2022 | July 2021 – June 2022 |
| 2023 | July 2022 – June 2023 |
| 2024 | July 2023 – June 2024 |
| 2025 | July 2024 – June 2025 |
| 2026 | July 2025 – June 2026 |

Non-overlapping annual reporting periods were selected to establish a pre-pandemic baseline and support consistent historical comparisons.

### 4.3 Table T01 — Economic Activity by Age

Nine statistical cells were selected for individuals aged 16–64.

| Variable ID | Variable | Population group |
|---|---|---|
| T01:22 | Total working-age population | All people |
| T01:23 | Total working-age population | Males |
| T01:24 | Total working-age population | Females |
| T01:25 | Economically active | All people |
| T01:28 | In employment | All people |
| T01:37 | Unemployed | All people |
| T01:40 | Economically inactive | All people |
| T01:41 | Economically inactive | Males |
| T01:42 | Economically inactive | Females |

### 4.4 Table T07a — Economic Inactivity

Fourteen statistical cells were selected for individuals aged 16–64. The exported CSV identifies these variables using T33 codes.

| Variable ID | Variable | Population group |
|---|---|---|
| T33:1 | Total economically inactive | All people |
| T33:2 | Total economically inactive | Males |
| T33:3 | Total economically inactive | Females |
| T33:4 | Student | All people |
| T33:7 | Looking after family or home | All people |
| T33:10 | Temporary sickness | All people |
| T33:13 | Long-term sickness | All people |
| T33:14 | Long-term sickness | Males |
| T33:15 | Long-term sickness | Females |
| T33:16 | Discouraged | All people |
| T33:19 | Retired | All people |
| T33:22 | Other reasons | All people |
| T33:25 | Wants a job | All people |
| T33:28 | Does not want a job | All people |

## 5. Acquisition Error and Corrective Action

During validation, the initial extraction was found to contain inconsistent population definitions.

T01 variables covered individuals aged 16 and over, while T07a variables covered individuals aged 16–64.

Combining these variables would have introduced an incorrect population denominator and potentially underestimated health-related economic inactivity rates.

The dataset was subsequently re-extracted using consistent age definitions.

Inspection of the corrected file confirmed that all 23 selected statistical variables cover individuals aged 16–64.

The original extraction has been retained separately for audit purposes.

**Status:** Resolved.

Related analytical decision: D015 — Population Definition and Pre-Acquisition Validation.

## 6. Initial Data Quality Assessment

| Validation check | Result |
|---|---|
| Geographical coverage | 296 local authorities present |
| Reporting periods | Eight periods present |
| Area-period observations | 2,368 |
| Selected statistical variables | 23 |
| Population definition consistency | Passed |
| T01 and T07a inactivity count consistency | Passed |
| Confidence interval information | Available |
| Official geographical codes | Not included |
| Statistical reliability | Further assessment required |
| Analytical structure | Transformation required |

Corresponding inactivity estimates and associated estimate symbols from T01 and T07a were compared across all 2,368 area-period observations.

No discrepancies were identified for the all-person, male or female inactivity counts.

## 7. Statistical Symbols

The source dataset contains statistical symbols that must be preserved during data preparation.

| Symbol | Source definition |
|---|---|
| ! | Estimate and confidence interval unavailable because the sample is zero or disclosive (0–2) |
| * | Estimate and confidence interval unreliable because the sample is small (3–9) |
| ~ | Estimate is less than 500 |
| - | Figures are missing |

These symbols must not be automatically converted to zero.

## 8. Primary Indicator Availability

An initial assessment was conducted for T33:13 — Economic inactivity due to long-term sickness, all people aged 16–64.

| Observation classification | Count | Percentage |
|---|---:|---:|
| Numeric estimate and numeric confidence interval | 1,073 | 45.31% |
| Numeric estimate with unreliable confidence interval flag | 1,039 | 43.88% |
| Estimate unavailable because of zero or disclosive sample | 246 | 10.39% |
| Missing estimate | 8 | 0.34% |
| Estimate below 500 | 2 | 0.08% |
| Total | 2,368 | 100% |

These results demonstrate substantial statistical limitations associated with detailed local authority analysis.

The availability of a numeric confidence interval does not independently establish that an estimate is sufficiently precise for ranking or resource allocation decisions.

Further reliability assessment will be conducted during data preparation and analysis.

## 9. Source File Structure

The corrected CSV contains 2,621 records, including:

- Dataset metadata.
- Eight separate annual data blocks.
- Repeated column headings.
- Local authority observations.
- Aggregate total rows.
- Confidence interval fields.
- Blank records.
- Statistical definitions and explanatory notes.

The file requires structural transformation before analytical use.

Power Query will be used to develop a reproducible preparation workflow.

## 10. Identified Limitations

- Substantial sampling uncertainty at local authority level.
- Missing and suppressed estimates.
- Unreliable estimates associated with small survey samples.
- Official geographical identification codes are absent from the downloaded file.
- Historical geographical comparability requires further assessment.
- Qualifications data is unavailable for the selected June-ending periods.
- The dataset measures labour market outcomes but does not independently establish their underlying causes.

## 11. Release and Revision Information

The latest selected survey period, July 2025 to June 2026, was released on 20 October 2026 according to the NOMIS selection summary.

Historical estimates for July 2019 to June 2020 were reweighted to 2020 population estimates.

Relevant statistical revisions will be considered when interpreting historical trends.

## 12. Licensing and Attribution

The source file identifies the data as ONS Crown Copyright.

Appropriate licensing and redistribution conditions will be verified before publishing raw datasets through GitHub.

All published analytical outputs will acknowledge ONS and NOMIS as the original data sources.

## 13. Dataset Status

**Acquisition:** Completed.

**Population definition validation:** Passed.

**Structural preparation:** Pending.

**Statistical reliability assessment:** Pending.

**Approval for unrestricted analytical use:** Pending.

## 14. Outstanding Data Requirements

The following supporting datasets remain subject to further assessment:

| Dataset | Intended application | Status |
|---|---|---|
| Regional and England APS estimates | Broader geographical benchmarks | Pending |
| ONS long-term sickness characteristics | Demographic and health-related context | Pending |
| Census 2021 | Supporting geographical evidence | Pending |
| Connect to Work statistics | Employment support provision | Pending |
| Connect to Work funding guidance | Resource allocation context | Pending |

Additional datasets will only be acquired where they address a demonstrated analytical requirement.