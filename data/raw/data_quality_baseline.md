
# Data Quality Baseline

## 1. Purpose

This document records the initial quality of the original datasets before cleaning or transformation. The purpose is to identify missing values, duplicate records, inconsistent fields and other issues.

The original files in `data/raw/` remain unchanged.

## 2. Dataset A: UTM Ecosystem Rehabilitation Data

**File:** SamplingData.xlsx

### Record and structure checks

| Check | Result |
|---|---:|
| Site One records | 32 |
| Site Two records | 30 |
| Site Three records | 32 |
| Total sampling plots | 94 |
| Total columns in Site One | 29 |
| Total columns in Site Two | 29 |
| Total columns in Site Three | 22 |
| Missing cells in inspected worksheets | 0 |
| Duplicate complete rows | 0 |
| Unique plot IDs within each site | Yes |

### Issues identified

1. Column names and column ordering are not consistent across the three worksheets.
2. Site Three has fewer columns because it contains fewer survey dates.
3. Green and dead vegetation cover values do not always add up to 1 when the observations are reshaped into plot-date records. These cases require investigation.
4. The rehabilitation year for Site Three differs between the dataset description and the research paper. This discrepancy remains unresolved.

### Initial conclusion

The dataset contains 94 sampling plots and has no missing cells in the inspected worksheets. However, its different worksheet structures must be standardised before database loading.

## 3. Dataset B: ECCC Mine Water Quality Monitoring Data

**File:** MDMER_WaterQualityMonitoring-REMMD_SuiviQualiteEau_2019-2024.xlsx

### Record and structure checks

| Check | Result |
|---|---:|
| Total Canadian records | 9,392 |
| Total columns | 124 |
| Ontario records | 2,737 |
| Ontario facility IDs | 52 |
| Ontario facility-name values | 56 |
| Exact duplicate rows in Canadian dataset | 2 |
| Exact duplicate rows in Ontario subset | 0 |
| Ontario records without discharge point name | 611 |
| Earliest Ontario collection date | 2019-01-07 |
| Latest Ontario collection date | 2024-12-30 |

### Reference and exposure records

| Record type | Number |
|---|---:|
| Reference | 1,391 |
| Exposure | 1,346 |
| Total | 2,737 |

### Missing measurement examples in Ontario

| Measurement | Available values | Missing values |
|---|---:|---:|
| Iron | 2,724 | 13 |
| Manganese | 2,720 | 17 |
| Aluminium | 2,712 | 25 |
| Zinc | 2,711 | 26 |
| pH | 2,702 | 35 |
| Arsenic | 2,666 | 71 |
| Total thiosalts | 8 | 2,729 |
| Salinity | 79 | 2,658 |

### Issues identified

1. Some water-quality measurements contain missing values.
2. There are 611 Ontario records without a final discharge point name.
3. There are 56 facility-name values for 52 facility IDs. Three facility IDs have more than one recorded name and require investigation.
4. Some measurements contain a `<` flag, meaning the result is below the method detection limit.
5. Missing values must not automatically be replaced with zero.
6. Repeated combinations of facility, date and sampling details require investigation before deciding whether they represent duplicate observations.

### Initial conclusion

The ECCC dataset contains substantial monitoring information for Ontario. However, missing measurements, facility-name variations and detection-limit flags must be considered during database design and data loading.

## 4. Overall Baseline Conclusion

The two datasets provide different types of environmental information.

- The UTM dataset describes vegetation recovery at three rehabilitated quarry sites.
- The ECCC dataset describes water-quality monitoring at Ontario mine facilities.

The datasets have different structures and do not have a confirmed common site identifier. They will therefore be stored as separate but related subject areas in the Oracle database.

No original records have been cleaned or deleted during this baseline assessment.
