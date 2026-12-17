
# Dataset Card: Mine Rehabilitation Monitoring

## 1. Project Information

**Project title:** Mine Rehabilitation Monitoring and Environmental Recovery Database  
**Case study:** Ontario, Canada  
**Course:** INSY 8311 – Database Development with PL/SQL  
**Student ID:** 20252IMA226  
**Group:** B

## 2. Dataset A: Ecosystem Rehabilitation Sampling Data

### Source
- **Publisher/research group:** University of Toronto Mississauga, Yuhong He Lab
- **Dataset page:** https://yuhonghelab.com/ecosystem-rehabilitation.html
- **Download location:** https://drive.google.com/drive/folders/1sg418QEC-rWsQuXjdFtafDUZZZ_WpHUi
- **File name:** `SamplingData.xlsx`
- **File format:** Microsoft Excel (.xlsx)
- **File size:** 38,292 bytes
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Attribution:** Credit the original dataset creators and provide the source link.
- **Download date:** [Enter the date you downloaded the original file.]

### What the data represents
The dataset contains vegetation sampling information from three rehabilitated aggregate quarry sites in Southern Ontario. It contains 94 sampling plots collected during 2023.

### Main variables
- Site and plot identification
- Green vegetation cover
- Dead vegetation cover
- Normalized Difference Green-Blue Index (NDGBI)
- Green-Red Vegetation Index (GRVI)
- Red, green and blue image band values

### Initial record information
- Site One: 32 plots
- Site Two: 30 plots
- Site Three: 32 plots
- Total: 94 plots
- Survey dates: 11 site-survey dates across the 2023 growing season.

## 3. Dataset B: Mine Water Quality Monitoring Data

### Source
- **Publisher:** Environment and Climate Change Canada (ECCC), Government of Canada
- **Official dataset record:** https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea
- **Data download page:** https://data-donnees.az.ec.gc.ca/data/substances/monitor/environmental-effects-monitoring/metal-and-diamond-mines-water-quality-monitoring?lang=en
- **Data file:** `MDMER_WaterQualityMonitoring-REMMD_SuiviQualiteEau_2019-2024.xlsx`
- **Dictionary file:** `MDMER_WaterQualityMonitoring-DataDictionary-REMMD_SuiviQualiteEau-DictionnaireDesDonnees.xlsx`
- **Data file format:** Microsoft Excel (.xlsx)
- **Data file size:** 3,912,202 bytes
- **Dictionary file size:** 27,442 bytes
- **Licence:** Open Government Licence – Canada
- **Attribution:** Credit Environment and Climate Change Canada and provide the source link.
- **Download date:** [Enter the date you downloaded the original files.]

### What the data represents
The dataset contains environmental water-quality monitoring records reported for metal and diamond mines in Canada. This project focuses on records associated with Ontario.

### Main variables
The workbook contains 124 columns, including:
- Facility identification
- Sampling dates
- Sampling areas and discharge points
- Reference and exposure information
- Water temperature and pH
- Dissolved oxygen and conductivity
- Metals and other water-quality measurements, including arsenic, copper, lead, nickel and zinc.

### Initial record information
- Total Canadian records: 9,392
- Ontario records: 2,737
- Ontario facility IDs: 52
- Monitoring period: 2019–2024
- Ontario reference records: 1,391
- Ontario exposure records: 1,346

## 4. Initial Data Quality Observations

These observations describe the original data before cleaning.

### Dataset A
- The three worksheets use inconsistent column naming and ordering.
- No missing cells were found in the inspected source worksheet cells.
- No duplicate complete rows were found.
- Plot IDs were unique within each site.
- Some green and dead vegetation cover values do not add up to 1. These records require investigation rather than automatic correction.
- A rehabilitation-year discrepancy for Site Three requires further investigation.

### Dataset B
- Two exact duplicate rows were identified in the full Canadian dataset.
- No exact duplicate rows were identified in the Ontario subset.
- Some Ontario records have no final discharge point name.
- Several measurement columns contain missing values.
- Values marked with `<` indicate measurements below the method detection limit and must not automatically be changed to zero.
- The dataset is reported by mine operators; its accuracy and completeness are not independently guaranteed by the publisher.

## 5. Project Use and Limitations

The two datasets are independent sources. They do not contain a confirmed common mine or site identifier, so they must not be joined as if they describe the same mines.

The project will organise vegetation recovery observations and mine water-quality monitoring records in a relational Oracle database.

The water-quality dataset measures environmental effects of mine effluent. It does not directly measure rehabilitation completion or prove that a mine site has been successfully rehabilitated.

## 6. Research References

1. Noonan, M., He, Y., Nelson, D. M., Ge, H., Siu, R., & Duval, T. P. (2025). *Estimating seasonal fractional green and dead vegetation cover in rehabilitated ecosystems using drone remote sensing*. Ecological Informatics, 92, 103456. https://doi.org/10.1016/j.ecoinf.2025.103456

2. Environment and Climate Change Canada. *Metal and Diamond Mines Water Quality Monitoring*. https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea
