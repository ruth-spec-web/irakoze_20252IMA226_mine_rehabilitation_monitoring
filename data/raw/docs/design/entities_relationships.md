
# Database Entities and Relationships

## 1. Introduction

The database contains two independent subject areas:

1. Vegetation rehabilitation monitoring.
2. Mine water-quality monitoring.

The two datasets do not have a confirmed common site identifier. Therefore, they will be organised separately.

## 2. Vegetation Rehabilitation Entities

| Entity | Purpose | Main attributes |
|---|---|---|
| UTM_SITE | Stores the three study sites | Site ID, site name |
| UTM_PLOT | Stores sampling plots | Plot ID, site ID, plot number |
| UTM_SURVEY | Stores survey dates | Survey ID, survey date |
| UTM_PLOT_SURVEY | Stores measurements for each plot and survey | Plot ID, survey ID, green cover, dead cover, NDGBI, GRVI, red, green and blue values |

## 3. Water Quality Monitoring Entities

| Entity | Purpose | Main attributes |
|---|---|---|
| ECCC_FACILITY | Stores mine facilities | Facility ID, facility name, region |
| ECCC_DISCHARGE_POINT | Stores final discharge points | Discharge point ID, facility ID, point name |
| ECCC_SAMPLING_AREA | Stores sampling areas | Area ID, facility ID, area type, area name, latitude, longitude |
| ECCC_WATER_SAMPLE | Stores individual water samples | Sample ID, facility ID, area ID, discharge point ID, collection date, method, aquatic environment |
| ECCC_PARAMETER | Stores water-quality parameter definitions | Parameter ID, parameter name, unit |
| ECCC_WATER_MEASUREMENT | Stores measurement results | Measurement ID, sample ID, parameter ID, measured value, detection flag, detection limit |

## 4. Relationships

### Vegetation data
- One site can have many plots.
- One plot can have many survey observations.
- One survey date can be associated with many plot observations.
- Each plot observation belongs to one plot and one survey date.

### Water-quality data
- One facility can have many sampling areas.
- One facility can have many discharge points.
- One facility can have many water samples.
- One water sample can have many measurements.
- One parameter can appear in many measurements.
- A water sample may have no discharge-point name.

## 5. Design Explanation

The vegetation and water-quality datasets are stored as separate subject areas because they do not share a confirmed common site identifier.

The proposed structure separates repeated information into related tables. This will help reduce unnecessary duplication and support the normalisation process.

The final attributes and relationships will be checked against the original datasets during detailed database design.
