# Data Acquisition and Analysis Plan

## Health-Related Economic Inactivity in England

## 1. Purpose

This document establishes the data requirements, proposed sources, acquisition procedures and validation standards for the investigation into health-related economic inactivity across England.

Dataset selection is driven by the research question and policy objectives rather than the availability of data alone.

## 2. Research Question

How is health-related economic inactivity distributed across England, how has it evolved over time, and how can this evidence inform the allocation of employment support?

## 3. Analytical Framework

The investigation will consider five complementary dimensions.

| Dimension | Analytical question |
|---|---|
| Scale | How many people are economically inactive due to long-term sickness? |
| Prevalence | What proportion of the working-age population is affected? |
| Historical trends | How has health-related inactivity changed over time? |
| Complexity | What contextual factors may contribute to employment barriers? |
| Resource allocation | How does existing employment support correspond to potential local needs? |

The complexity and resource allocation dimensions remain conditional on the availability of suitable supporting evidence.

## 4. Data Requirements

### 4.1 Essential Variables

| Variable | Intended application |
|---|---|
| Local authority name | Geographical identification |
| Local authority code | Dataset integration |
| Region | Regional comparison |
| Reporting period | Historical analysis |
| Working-age population | Population denominator |
| Economically inactive population | Overall inactivity measurement |
| Economically inactive due to long-term sickness | Primary analytical indicator |

### 4.2 Supporting Variables

| Variable | Intended application |
|---|---|
| Employment rate | Wider labour market context |
| Unemployment rate | Comparison with other labour market challenges |
| Age group | Demographic analysis |
| Sex | Demographic inequalities |
| Economic inactivity by reason | Composition of inactivity |
| Health and disability indicators | Potential contributing factors |
| Deprivation indicators | Socioeconomic context |
| Employment opportunities | Local labour market context |

### 4.3 Conditional Variables

| Variable | Intended application |
|---|---|
| Employment support funding | Resource allocation context |
| Programme referrals | Employment support engagement |
| Programme starts | Existing support provision |
| Programme outcomes | Supporting employment outcome indicators |
| Delivery area | Geographical alignment |
| Programme commencement date | Comparability of programme activity |

Additional variables will only be included where they provide meaningful analytical value.

## 5. Proposed Dataset Inventory

### DS001 — Annual Population Survey

- **Publisher:** Office for National Statistics
- **Platform:** NOMIS
- **Source:** https://www.nomisweb.co.uk/datasets/apsnew
- **Priority:** Essential
- **Status:** Identified — pending acquisition

#### Intended Use

- Quantify economic inactivity due to long-term sickness.
- Calculate relevant population rates.
- Compare geographical areas.
- Examine historical labour market trends.

#### Proposed Extraction Parameters

| Parameter | Selection |
|---|---|
| Geography | English local authorities and regions |
| Population | Working-age individuals aged 16–64, where available |
| Reporting period | 2019 to latest reliable comparable period |
| Frequency | Non-overlapping annual reporting periods |
| Format | CSV preferred |
| Measures | Relevant population counts and published percentages |

#### Potential Limitations

- Sampling uncertainty.
- Missing or suppressed observations.
- Differences in statistical denominators.
- Changes to geographical boundaries.
- Survey response and data quality limitations.

The precise extraction parameters will be recorded after inspecting the available NOMIS variables.

### DS002 — Economic Inactivity Because of Long-Term Sickness

- **Publisher:** Office for National Statistics
- **Source:** https://www.ons.gov.uk/employmentandlabourmarket/peoplenotinwork/economicinactivity/datasets/dataoneconomicactivitybecauseoflongtermsickness/2019to2022
- **Priority:** Supporting
- **Status:** Identified — pending assessment

#### Intended Use

- Provide historical context for health-related inactivity.
- Investigate characteristics of affected populations.
- Explore potential demographic and health-related factors.

The reporting periods, geographical coverage and population definitions will be assessed before integration.

### DS003 — Census 2021 Economic Activity Statistics

- **Publisher:** Office for National Statistics
- **Source:** https://www.ons.gov.uk/datasets/TS066
- **Priority:** Supporting
- **Status:** Identified — pending assessment

#### Intended Use

- Provide a detailed geographical benchmark.
- Examine the distribution of economic inactivity.
- Support contextual comparisons with survey-based estimates.

#### Potential Limitations

Census 2021 represents a specific point in time during the COVID-19 pandemic.

The TS066 dataset covers usual residents aged 16 and over. An appropriate age-specific dataset may therefore be required to align with the project's working-age population definition.

Census and Annual Population Survey statistics will not be treated as directly interchangeable without assessing their methodological differences.

### DS004 — Connect to Work Statistics

- **Publisher:** Department for Work and Pensions
- **Source:** https://www.gov.uk/government/collections/connect-to-work-statistics
- **Priority:** Conditional
- **Status:** Identified — pending assessment

#### Intended Use

- Examine existing employment support provision.
- Explore programme referrals and participation.
- Investigate geographical differences in programme activity.

#### Potential Limitations

- Programme statistics are reported by delivery area.
- Programme eligibility differs from the primary statistical population.
- Delivery areas began operating at different times.
- Participation counts do not independently establish unmet need or programme effectiveness.

### DS005 — Connect to Work Grant Guidance

- **Publisher:** Department for Work and Pensions
- **Source:** https://www.gov.uk/government/publications/connect-to-work/connect-to-work-grant-guidance-for-england
- **Priority:** Conditional
- **Status:** Identified — pending assessment

#### Intended Use

- Understand funding arrangements.
- Identify employment support delivery areas.
- Investigate potential geographical alignment with labour market statistics.
- Establish the policy context for resource allocation scenarios.

Funding figures will be interpreted according to their stated coverage, programme requirements and reporting arrangements.

## 6. Proposed Analytical Measures

| Metric | Calculation |
|---|---|
| Health-related inactivity count | Number economically inactive due to long-term sickness |
| Health-related inactivity rate | Long-term sickness inactivity count / Working-age population × 100 |
| Overall inactivity rate | Economically inactive population / Working-age population × 100 |
| Long-term sickness share of inactivity | Long-term sickness inactivity count / Economically inactive population × 100 |
| Absolute change | Current count − Previous count |
| Relative percentage change | (Current count − Previous count) / Previous count × 100 |
| Percentage-point change | Current rate − Previous rate |
| National benchmark difference | Local rate − England rate |

All measures are subject to compatible population definitions, geographical boundaries and reporting periods.

Rates will not be aggregated using simple averages where population-weighted calculations are required.

Counts from different reporting periods or overlapping geographical levels will not be summed indiscriminately.

## 7. Data Acquisition Procedure

The following procedure will be applied to each dataset:

1. Access the original official source.
2. Review dataset definitions and methodological guidance.
3. Confirm geographical and population coverage.
4. Select relevant variables and reporting periods.
5. Download the original dataset.
6. Preserve the original file without modification.
7. Record extraction parameters and source information.
8. Inspect the dataset using Microsoft Excel.
9. Assess completeness, reliability and compatibility.
10. Approve, restrict or reject the dataset for analytical use.

## 8. File Storage and Naming Convention

Original datasets will be stored in:

`03_data/raw/`

Validated and transformed datasets will be stored in:

`03_data/processed/`

### Naming Convention

`source_dataset_geography_period.ext`

Example proposed filename:

`nomis_aps_economic_inactivity_england_2019_2025.csv`

This is an illustrative filename rather than confirmation of an acquired dataset.

Original download filenames will also be recorded in the source register.

## 9. Data Acquisition Register

The acquisition register will record the following information for each downloaded dataset:

- Dataset identifier.
- Official dataset title.
- Publisher.
- Source URL.
- Download date.
- Release or revision date.
- Original filename.
- Local filename.
- Reporting periods.
- Geographical coverage.
- Population definition.
- Selected variables.
- Extraction parameters.
- Number of observations.
- Known limitations.
- Licensing conditions.
- Validation status.

## 10. Data Quality Assessment

| Quality dimension | Validation question |
|---|---|
| Accuracy | Are values consistent with published definitions and benchmarks? |
| Completeness | Are relevant observations missing or suppressed? |
| Consistency | Are definitions and units consistent throughout the dataset? |
| Validity | Do values conform to expected ranges and formats? |
| Uniqueness | Are there duplicate records at the intended analytical grain? |
| Timeliness | Is the reporting period appropriate for the investigation? |
| Comparability | Can observations be compared across areas and periods? |
| Reliability | Are survey estimates sufficiently robust for their intended use? |
| Reproducibility | Can another analyst reproduce the acquisition process? |

Missing or suppressed observations will not automatically be replaced with zero.

Statistical uncertainty will be considered before ranking geographical areas or interpreting changes.

## 11. Dataset Integration Strategy

Datasets will be integrated only where relevant definitions and analytical dimensions are compatible.

Primary integration fields may include:

- Official geographical codes.
- Reporting periods.
- Population classifications.
- Demographic categories.

Geographical names alone will not be assumed to provide reliable matching keys.

Datasets reported at different geographical levels may require mapping or aggregation to a common analytical geography.

## 12. Technical Implementation

### Microsoft Excel

- Initial inspection.
- Data quality checks.
- Validation calculations.
- Data dictionary development.
- Independent verification of analytical measures.

### Power Query

- Data import.
- Data type standardisation.
- Missing value handling.
- Table transformation.
- Dataset merging and appending.
- Reproducible preparation workflows.

### Power BI

- Semantic modelling.
- Geographical and historical analysis.
- Interactive visualisation.
- Stakeholder reporting.

### DAX

- Dynamic analytical measures.
- Population-weighted rates.
- Historical comparisons.
- Geographical benchmarks.
- Conditional rankings.
- Potential resource allocation scenarios.

### SQL

Optional, subject to a demonstrated analytical requirement.

## 13. Analytical Boundaries

The investigation will not:

- Assume that all economically inactive individuals want or are able to work.
- Treat prevalence as a direct measure of individual medical severity.
- Assume that smaller affected populations are easier to support.
- Interpret historical associations as established causal relationships.
- Treat programme participation as a direct measure of unmet need.
- Recommend specific funding allocations without adequate supporting evidence.

## 14. Acquisition Priorities

| Stage | Activity |
|---|---|
| 1 | Acquire and inspect the NOMIS Annual Population Survey dataset |
| 2 | Confirm the availability of essential variables |
| 3 | Assess geographical and historical comparability |
| 4 | Validate primary analytical measures |
| 5 | Identify gaps requiring supporting datasets |
| 6 | Acquire relevant supporting evidence |
| 7 | Assess the feasibility of employment support comparisons |

## 15. Current Status

The data acquisition strategy has been established.

Candidate sources have been identified, but no datasets have yet been downloaded, inspected or approved for analytical use.

The immediate next step is to acquire and assess the Annual Population Survey dataset through NOMIS.

This document will be updated as actual dataset characteristics and limitations become known.