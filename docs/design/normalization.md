# Data Normalization: UTM Vegetation Dataset

## 1. Purpose

This document records the transformation of the University of Toronto Mississauga (UTM) vegetation dataset from its original spreadsheet layout toward relational database tables. The UTM data are one independent case study; they are not linked to the ECCC mine water-quality records.

## 2. Unnormalized Form (UNF)

### Original structure

The original `SamplingData.xlsx` workbook has separate worksheets for Site One, Site Two and Site Three. Each row represents a sampling plot. Survey measurements for several dates are stored in repeated groups of columns in the same row. For example, Site One has green/dead cover columns for four survey dates, plus NDGBI, GRVI and RGB band columns for those dates.

The following are three real Site One records from the original worksheet. Only the repeated green/dead cover groups are shown here to make the repeating structure easier to see; the source worksheet contains additional date-specific index and band columns.

| Sampling plot | Green May 19 | Dead May 19 | Green July 5 | Dead July 5 | Green Aug 2 | Dead Aug 2 | Green Aug 28 | Dead Aug 28 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.796875 | 0.203125 | 0.953125 | 0.046875 | 0.281250 | 0.718750 | 0.875000 | 0.125000 |
| 2 | 0.125000 | 0.875000 | 0.234375 | 0.765625 | 0.187500 | 0.812500 | 0.218750 | 0.781250 |
| 3 | 0.031250 | 0.968750 | 0.125000 | 0.875000 | 0.109375 | 0.890625 | 0.156250 | 0.843750 |

### Problem with UNF

The same kind of measurement is repeated in different columns for each survey date. This makes it harder to add a new survey date, search all observations for one measurement, or analyse observations consistently. The date-specific values are grouped across a wide row instead of being represented as separate plot-date records.

## 3. First Normal Form (1NF)

### Rule applied

A table is in 1NF when each cell contains one atomic value and each row represents one record. Repeating date-specific measurement groups have therefore been moved into separate rows.

For this dataset, one row now represents **one sampling plot measured on one survey date**. The date is stored in the `survey_date` column, and the measurements for that date are stored in their own columns.

### 1NF sample records

The following five rows are actual records from the reshaped UTM data:

| Site ID | Sampling plot | Survey date | Green cover | Dead cover | NDGBI | GRVI | Red band | Green band | Blue band |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| S01 | 1 | 2023-05-19 | 0.796875 | 0.203125 | 0.363899 | -0.357557 | 0.124897 | 0.059151 | 0.028167 |
| S01 | 1 | 2023-07-05 | 0.953125 | 0.046875 | 0.374838 | -0.352405 | 0.124866 | 0.059829 | 0.027786 |
| S01 | 1 | 2023-08-02 | 0.281250 | 0.718750 | 0.373686 | -0.352958 | 0.124913 | 0.059780 | 0.027833 |
| S01 | 1 | 2023-08-28 | 0.875000 | 0.125000 | 0.377787 | -0.347293 | 0.124947 | 0.060577 | 0.027863 |
| S01 | 2 | 2023-05-19 | 0.125000 | 0.875000 | 0.361744 | -0.353800 | 0.125003 | 0.059708 | 0.028571 |

### Result and checks

- The reshaped UTM table contains **344 plot-date observation rows** across the three sites.
- It represents **94 unique sampling plots**: 32 in Site One, 30 in Site Two and 32 in Site Three.
- Each cell in the observation table contains one value; survey dates are stored as rows rather than repeated date-specific column groups.
- The candidate key for an observation is the combination of `site_id`, `sampling_plot_code` and `survey_date`.
- The combination above has no duplicate records in the reshaped table.
- No blank cells were found in the 344 exported observation rows.
- Source measurement values were retained; this transformation did not impute, round, scale or correct them.

### 1NF evidence file

The accompanying workbook `UTM_SamplingData_1NF.xlsx` contains:
- `UTM_1NF`: all 344 plot-date records;
- `READ_ME`: the transformation description and validation checks;
- `DATA_DICTIONARY`: meanings of the 10 columns.

### Why this is 1NF

The table now stores one value in each cell and one plot-date observation in each row. The repeated survey-date groups have been converted into separate records, so the table satisfies the 1NF structure.

---

*The 2NF and 3NF sections will be added after the dependencies and final table structure have been checked against the source data. The ECCC dataset will be documented separately because it is an independent dataset.*
