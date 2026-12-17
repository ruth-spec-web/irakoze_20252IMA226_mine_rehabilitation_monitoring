## 3. First Normal Form (1NF)

To achieve First Normal Form, the repeated survey-date measurement groups are separated into individual rows.

Each row represents one sampling plot observed on one survey date. Every column contains a single value, and the combination of site, plot and survey date identifies an observation.

| Site | Plot | Survey date | Green cover | Dead cover |
|---|---|---|---:|---:|
| Site One | 1 | 2023-05-19 | 0.796875 | 0.203125 |
| Site One | 1 | 2023-07-05 | 0.953125 | 0.046875 |
| Site One | 1 | 2023-08-02 | 0.281250 | 0.718750 |
| Site One | 1 | 2023-08-28 | 0.875000 | 0.125000 |

The other measurements, including NDGBI, GRVI and the red, green and blue band values, are also stored in their corresponding plot-date rows.

**Problem solved:** Repeating groups have been removed, and each cell contains one value.

**Conclusion:** The data now follows First Normal Form (1NF).
