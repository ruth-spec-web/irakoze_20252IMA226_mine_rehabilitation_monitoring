# Database Normalization

## 1. Introduction

Normalization is the process of organising data into related tables to reduce unnecessary duplication and improve data consistency.

This project uses two independent datasets:
1. UTM vegetation rehabilitation data.
2. ECCC mine water-quality monitoring data.

Each dataset will be normalized separately because they do not have a confirmed common site identifier.

## 2. Unnormalised Form (UNF)

The original UTM workbook stores each sampling plot in one row. However, measurements from several survey dates are stored in repeated groups of columns.

For example, Site One, sampling plot 1 has green and dead vegetation measurements for four different survey dates:

| Sampling plot | Survey date | Green cover | Dead cover |
|---|---|---:|---:|
| 1 | 2023-05-19 | 0.796875 | 0.203125 |
| 1 | 2023-07-05 | 0.953125 | 0.046875 |
| 1 | 2023-08-02 | 0.281250 | 0.718750 |
| 1 | 2023-08-28 | 0.875000 | 0.125000 |

In the original worksheet, these measurements are stored across repeated date-specific columns in a single plot row.

**Problem identified:** The original structure contains repeating groups of measurements for different survey dates. This makes the data difficult to query and maintain.

**Conclusion:** The UTM source data is treated as UNF before normalization.
