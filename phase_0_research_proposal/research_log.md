# Phase 0: Research Log

**Project:** Mine Rehabilitation Monitoring and Environmental Recovery Database: A Case Study of Ontario, Canada  
**Student:** IRAKOZE RUTH LORIANE  
**Student ID:** 20252IMA226  
**Group:** B  
**Course:** INSY 8311 — Database Development with PL/SQL  
**Academic year:** 2026–2027  
**Instructor:** Eric Maniraguha

---

## 1. Purpose of this research log

This log records the sources investigated for the project, what each source tells us, the problems or gaps it reveals, and the questions that still need to be checked.

The project uses two separate environmental monitoring case studies:

- **Case Study A — Land and vegetation recovery:** the University of Toronto Mississauga (UTM) Ecosystem Rehabilitation Dataset. It contains vegetation observations from 94 sampling plots at three rehabilitated quarry sites in Southern Ontario.
- **Case Study B — Mining-related water quality:** Environment and Climate Change Canada (ECCC) Environmental Effects Monitoring dataset for metal and diamond mines. Our inspected workbook contains 2,737 Ontario records and 52 Ontario facility IDs for 2019–2024.

These are **independent datasets**. We have not established that the UTM quarry sites are the same physical facilities as the ECCC mine facilities. The database must keep the two case studies separate and must not join their observations as if they came from the same mines.

---

## 2. Research source summary

| No. | Source (APA / organisation) | Type | Link | Main finding | Gap or value for this project |
|---|---|---|---|---|---|
| 1 | Noonan, M., He, Y., Nelson, D. M., Ge, H., Siu, R., & Duval, T. P. (2025). Estimating seasonal fractional green and dead vegetation cover in rehabilitated ecosystems using drone remote sensing. *Ecological Informatics, 92*, 103456. | Research paper | https://doi.org/10.1016/j.ecoinf.2025.103456 | Drone RGB imagery was used to estimate seasonal green and dead vegetation cover at three rehabilitated Southern Ontario quarry sites during 2023. | Shows how vegetation can be monitored, but the study covers only three sites and one growing season. It does not measure every part of ecosystem recovery. |
| 2 | McKenna, P. B., Lechner, A. M., Phinn, S., & Erskine, P. D. (2020). Remote sensing of mine site rehabilitation for ecological outcomes: A global systematic review. *Remote Sensing, 12*(21), 3535. | Research paper / systematic review | https://doi.org/10.3390/rs12213535 | The review found that many remote-sensing studies focus on land-cover mapping, while fewer examine complex ecological outcomes such as ecosystem function, species composition and resilience. | Supports the need to be careful when interpreting vegetation cover. More than vegetation alone is needed to establish rehabilitation success. |
| 3 | Office of the Auditor General of Ontario. (2024). *Follow-up on the 2022 performance audit: Management of hazards and emergencies in the environment*. | Report / statistics | https://www.auditor.on.ca/en/content/annualreports/arreports/en24/1-10FU_mgmthazards_en24.pdf | The report describes the scale of abandoned mine hazards under provincial jurisdiction and the progress reported on rehabilitation. | Gives background on why abandoned mine hazards and rehabilitation matter. Its figures are not measurements from either of our selected datasets. |
| 4 | Ontario Ministry of Energy and Mines. *Abandoned Mines Information System (AMIS).* | Existing system | https://data.ontario.ca/en/dataset/abandoned-mines-information | AMIS is an existing government information system about known abandoned mine sites and mine hazard features. | Shows that mine information systems already exist. AMIS is a reference for the existing-system review, not one of our selected raw datasets. Reuse terms need care. |
| 5 | University of Toronto Mississauga, RSSEM Lab. *Ecosystem Rehabilitation Dataset.* | Dataset | https://yuhonghelab.com/ecosystem-rehabilitation.html | Provides field sampling data for 94 plots, vegetation cover maps and plot-level vegetation indices for three sites surveyed in 2023. | Supplies the land/vegetation case-study records. Site Three's rehabilitation year conflicts across the dataset page and the paper's Table 1 and must not be silently resolved. |
| 6 | O’Donnell, M. S., Whipple, A. L., Inman, R. D., Tarbox, B. C., Monroe, A. P., Robb, B. S., & Aldridge, C. L. (2024). *Remote sensing for monitoring mine lands and recovery efforts* (USGS Circular 1525). U.S. Geological Survey. | Technical report | https://doi.org/10.3133/cir1525 | Explains how remote sensing can contribute to mine-land monitoring and recovery assessment. | Helps guide the technical discussion, but it is not a dataset and its recommendations must be considered in the Ontario project context. |
| 7 | Environment and Climate Change Canada. *Environmental Effects Monitoring (EEM) — Metal and Diamond Mines — Water Quality Monitoring.* | Dataset | https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea | Contains water-quality monitoring information reported under the Metal and Diamond Mining Effluent Regulations. The catalogue identifies the Open Government Licence – Canada. | Supplies the water-quality case-study records. Data are reported by mine operators and ECCC says they have not been verified for accuracy and completeness. |

### Additional legal / technical source

Ontario Regulation 35/24, *Rehabilitation of Lands*, under the *Mining Act*:  
https://www.ontario.ca/laws/regulation/240035

The Mine Rehabilitation Code of Ontario is incorporated by reference into Regulation 35/24 and took effect on 1 April 2024. This is useful background for understanding rehabilitation requirements, but it does not provide the monitoring records used in our database.

---

# 3. Detailed research observations, questions and limitations

## Source 1 — Noonan et al. (2025): Research paper

### What the source is about

This paper studies how drone images can help measure vegetation on rehabilitated surface-mining land. The researchers examined three quarry sites in Southern Ontario and estimated the amount of green and dead vegetation visible in drone images.

### Important observations

1. The study covers three rehabilitated quarry sites in Southern Ontario.
2. The researchers collected drone imagery during the 2023 growing season, from May to August.
3. The study estimated two main vegetation measures:
   - **Green vegetation cover:** the fraction of the sampled ground covered by living green vegetation.
   - **Dead vegetation cover:** the fraction covered by dead plant material.
4. The study also used red, green and blue image-band values and vegetation indices, including NDGBI and GRVI.
5. The researchers produced maps showing vegetation cover at different survey dates. This makes it possible to observe seasonal changes rather than relying on one observation.
6. The paper reports that green-cover models had R-squared values of 0.94–0.97 and dead-cover models had R-squared values of 0.74–0.95. These are model-performance results from this study; they do not mean that every individual database record is equally accurate.
7. The three sites had different vegetation patterns. The paper discusses soil and site conditions as possible reasons for differences.
8. The paper itself warns, through its results, that rehabilitation age alone does not explain vegetation condition.

### Questions to clarify

- Which rehabilitation year is correct for Site Three? The dataset webpage says 2022, the paper abstract says 2022, but Table 1 in the same paper says 2019.
- Does the original field workbook contain a clear site identifier and plot identifier for every row?
- Are the cover values stored as fractions between 0 and 1, percentages, or a mixture? Confirm this from the workbook and paper before defining Oracle column constraints.
- What exactly do NDGBI and GRVI mean, and are the formulas in the paper consistent with the values in the workbook?
- Are the dates stored as true date values or text in the workbook?
- How should repeated surveys be represented in the database: one record per plot and survey date, rather than one record per plot only?

### Limitations

1. The study includes only three quarry sites. It cannot represent every rehabilitated mine in Ontario.
2. The field dataset has 94 sampling plots. The number of rows in the workbook must not be confused with the number of all possible plot-and-date observations.
3. The study covers one growing season in 2023. It does not provide a long-term record covering many years.
4. Green and dead vegetation cover do not describe every part of ecosystem health. They do not by themselves prove that soil, water, biodiversity or the whole ecosystem has recovered.
5. The paper and dataset page disagree about Site Three's rehabilitation year. This must remain marked as unresolved until the publisher or authors clarify it.
6. The study uses drone imagery and a specific method. Its values should not be compared directly with unrelated measurements unless their methods and meanings are understood.

### What this means for our project

The UTM dataset can support a land-and-vegetation monitoring section. The database can store site, plot, survey date, vegetation cover and vegetation-index values. We must preserve the original values and record any cleaning decisions separately. We must not claim that the dataset proves full rehabilitation success.

---

## Source 2 — McKenna et al. (2020): Global systematic review

### What the source is about

This paper reviews published research from 1970 to 2019 on using remote sensing to study mine-site rehabilitation and ecological outcomes.

### Important observations

1. The review examined 99 selected publications.
2. Remote-sensing research on mine rehabilitation increased over time, especially during 2010–2019.
3. Landsat was commonly used in earlier research, while later studies increasingly used different satellite sensors, aerial imagery and drones.
4. The Normalized Difference Vegetation Index (NDVI) was one of the most commonly used vegetation indices.
5. A large share of studies focused on mapping land cover. The authors found that fewer studies measured more complex ecological attributes, such as ecosystem function, species composition and resilience.
6. The review explains that remote sensing can cover large areas, but ground-based field data are still important for checking and validating results.
7. The authors warn that more vegetation cover does not automatically mean that rehabilitation has been successful. Other factors, such as desirable plant species, invasive species, ecosystem function and the intended final land use, also matter.

### Questions to clarify

- Which ecological indicators are actually present in our two selected datasets?
- Which important rehabilitation indicators are missing from the datasets?
- Can the UTM vegetation observations be used to discuss seasonal vegetation change without claiming full ecosystem recovery?
- What additional field information would be needed to assess species composition, soil condition or ecosystem function?

### Limitations

1. This is a review of other studies, not a new dataset of mine-monitoring observations for our database.
2. The reviewed studies use different sensors, methods, locations and measurements. Their results cannot all be compared as if they were collected in the same way.
3. The review covers research published up to 2019, so it does not include every development after that date.
4. Remote sensing is not equally useful for every ecological attribute. Some conditions still require field measurements.

### What this means for our project

We should describe our system as a tool for organising and analysing selected environmental monitoring observations. We should not describe it as a complete system for proving mine rehabilitation success. The database should retain the type, unit, date and source of each measurement.

---

## Source 3 — Office of the Auditor General of Ontario (2024): Report

### What the source is about

This report follows up on an earlier performance audit about how Ontario manages environmental hazards and emergencies, including abandoned mine hazards.

### Important observations

1. The report states that 4,395 abandoned mine sites with hazards were under the Ministry's jurisdiction.
2. The report gives the rehabilitation status as of 30 September 2024 as almost 2% fully rehabilitated, 5% partially rehabilitated and 93% not rehabilitated.
3. These figures show why abandoned mine hazards and rehabilitation are important public and environmental issues.
4. The report discusses the Ministry's management of hazards and its information and rehabilitation work.
5. These statistics describe the abandoned mine sites and the scope stated in the audit report. They are not statistics calculated from the UTM or ECCC workbooks.

### Questions to clarify

- What does the report mean by a site being fully, partially or not rehabilitated?
- Does the report's population of abandoned mine sites match the facilities covered by the ECCC water-quality dataset? We have no evidence that it does.
- What date applies to each statistic? The 2024 status figures must be labelled with their stated reference date.
- Which recommendations or weaknesses in the report relate to the availability, accuracy or updating of mine information?

### Limitations

1. The figures are a snapshot as of the date stated in the report, not a live count.
2. They concern abandoned mine hazards under the Ministry's jurisdiction, not every operating or closed mine in Ontario.
3. Rehabilitation status categories do not provide the detailed vegetation and water-quality measurements in our selected datasets.
4. An audit report is background evidence; it is not a source of row-level environmental monitoring records for our Oracle tables.

### What this means for our project

The report helps explain the importance of reliable mine and environmental information. We must cite the report and its date when using its statistics and must not present those figures as results produced by our database.

---

## Source 4 — Ontario Abandoned Mines Information System (AMIS): Existing system

### What the source is about

AMIS is an Ontario government information system containing information about known abandoned mine sites and mine hazard features.

### Important observations

1. AMIS is an existing government system, so our project must acknowledge that Ontario already has a mine-information system.
2. AMIS is concerned with abandoned mine sites and mine hazards.
3. It is useful as an example of how mine locations and hazard features can be recorded and made available to users.
4. The Ontario Data Catalogue lists the AMIS dataset with King's Printer for Ontario terms rather than the Open Government Licence – Ontario.
5. The AMIS information package includes a disclaimer that information is supplied for information purposes and that users are responsible for independently checking its accuracy and completeness.

### Questions to clarify

- Which AMIS fields can a public user access through the current web and KML resources?
- Does AMIS provide environmental measurements such as vegetation cover and water chemistry, or is its main focus site and hazard information?
- How current are the individual site records?
- What exact terms apply to downloading, reusing and redistributing AMIS information?

### Limitations

1. AMIS has a different purpose from our planned monitoring database. We should not claim that it does not exist or that our project replaces it.
2. Its public resources and terms do not automatically give us permission to republish a complete AMIS download in our GitHub repository.
3. The AMIS data disclaimer warns users to verify information independently.
4. We have not selected AMIS as one of our raw project datasets.

### What this means for our project

AMIS will be used as an existing-system example in the research review. We will not upload the complete AMIS raw data to the public project repository unless the relevant permissions are confirmed.

---

## Source 5 — University of Toronto Mississauga (UTM): Ecosystem Rehabilitation Dataset

### What the source is about

This is the downloadable dataset associated with the Noonan et al. (2025) research paper. It contains plot-level field sampling information and vegetation measurements for three rehabilitated quarry sites.

### Important observations from the dataset page and workbook inspection

1. The dataset page describes three rehabilitated surface-mining sites in Southern Ontario.
2. The Excel workbook `SamplingData.xlsx` contains three worksheets: Site One, Site Two and Site Three.
3. The workbook contains 94 sampling plots:
   - Site One: 32 plots.
   - Site Two: 30 plots.
   - Site Three: 32 plots.
4. The dataset page lists survey dates in 2023:
   - Site One: 19 May, 5 July, 2 August and 28 August.
   - Site Two: 19 May, 5 July, 30 July and 28 August.
   - Site Three: 7 July, 2 August and 28 August.
5. The dataset includes green and dead vegetation cover, NDGBI, GRVI and red, green and blue band values.
6. The dataset page states that the dataset is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence. The paper should also be cited when the data are used.
7. The page provides maps as well as the Excel workbook. The maps for Sites Two and Three include world files for georeferencing.
8. The webpage says the rehabilitation years were 2006, 2017 and 2022 for the three sites. However, the research paper's Table 1 says Site Three was rehabilitated in 2019. The paper's abstract also says 2022. This is a real documentation conflict that needs clarification.
9. During the earlier workbook inspection, no blank cells or duplicate complete rows were found in the three worksheets. This should be checked again in the formal data-cleaning stage.
10. The worksheets use some inconsistent column naming or ordering. The column names should be standardised in the cleaned copy, while the original workbook remains unchanged.
11. Some green and dead vegetation cover values do not add up to 1. This may be because bare soil or another cover category is also present. We must check the paper's method and workbook definitions before drawing a conclusion.
12. Some Site One values were flagged during the earlier inspection as exceeding 100%. These need to be rechecked against the original workbook and the expected units before any decision is made.

### Questions to clarify

- Can the research team confirm whether Site Three was rehabilitated in 2019 or 2022?
- Are vegetation cover values stored as fractions (for example, 0.45) or percentages (for example, 45)?
- What is the meaning and unit of each column in all three worksheets?
- Does each plot have a stable plot ID that is unique within a site, or unique across all sites?
- Should the database identify a plot using both Site ID and Plot ID?
- Are survey dates consistent across the worksheets and the published paper?
- Why do some green and dead cover values not add up to 1?
- Are the values flagged above 100% genuine values, formatting issues or data-entry problems?

### Limitations

1. The dataset contains only 94 sampling plots from three sites.
2. The surveys cover one growing season in 2023.
3. The sites were not all surveyed on the same dates.
4. The dataset focuses on vegetation and drone-derived measurements. It does not provide a complete assessment of soil, water, biodiversity or all rehabilitation requirements.
5. The Site Three rehabilitation-year conflict remains unresolved. Do not silently replace 2019 with 2022 or 2022 with 2019.
6. Missing or unusual values must be investigated rather than automatically changed or deleted.

### What this means for our project

This dataset will form the land-and-vegetation case study. In the database, we may need separate records for sites, sampling plots, survey events and plot measurements. The final design must be based on the actual workbook structure and data dictionary/column explanations. We should keep an untouched copy of the original file and document every cleaning decision.

---

## Source 6 — O'Donnell et al. (2024): USGS technical report

### What the source is about

This USGS report explains how remote sensing can be used to monitor mine lands and recovery efforts.

### Important observations

1. Remote sensing can help monitor changes over large areas and can provide repeated observations.
2. Different sensors and methods provide different levels of detail, coverage and cost.
3. Remote sensing can support monitoring of vegetation and land conditions, but it should be selected according to the question being investigated.
4. Ground observations remain important for checking and interpreting remote-sensing results.
5. Monitoring should be linked to clear goals. A measurement is more useful when we know what condition or recovery target it is intended to assess.

### Questions to clarify

- Which parts of the report's guidance apply to our two selected Ontario case studies?
- Which measurements in our UTM dataset are derived from drone imagery, and which are field observations?
- What ground information is available to validate the drone-derived measurements?
- What additional monitoring information would be required to assess other recovery outcomes?

### Limitations

1. This is a technical report, not a downloadable dataset of the observations in our project.
2. It covers mine-land monitoring more broadly and is not specific to our two selected Ontario datasets.
3. Not every remote-sensing method described in the report will be necessary or possible in a first-year Oracle database project.

### What this means for our project

The report supports the technical background for environmental monitoring. We can use it to explain why observations should be stored with their dates, methods, units and sources. We should not claim to implement remote-sensing image analysis unless we actually build that capability.

---

## Source 7 — ECCC: Metal and Diamond Mines Water Quality Monitoring Dataset

### What the source is about

This Government of Canada dataset contains water-quality monitoring information reported under the Metal and Diamond Mining Effluent Regulations (MDMER), as part of the Environmental Effects Monitoring (EEM) programme.

### Important observations from the official catalogue

1. The official Open Government Portal identifies Environment and Climate Change Canada as the publisher.
2. The catalogue states that water-quality monitoring is conducted four times a year and at least one month apart while the mine is depositing effluent.
3. Samples are collected from exposure areas around final discharge points and from related reference areas.
4. Parameters include water temperature and dissolved oxygen. Other parameters can include pH, hardness, alkalinity, electrical conductivity and salinity, depending on the receiving environment.
5. Substances can include arsenic, copper, cyanide, lead, nickel, radium-226, suspended solids, zinc and other regulated substances.
6. The official record identifies the Open Government Licence – Canada.
7. ECCC clearly states that the data are published as reported by mines and have not been verified for accuracy and completeness.
8. The catalogue provides a separate data dictionary workbook to explain the dataset fields.

### Important findings from our inspection of the downloaded workbook

The supplied workbook was previously inspected and the following results were recorded:

- 9,392 records across Canada.
- 2,737 records for Ontario.
- 52 unique Ontario facility IDs.
- Ontario collection dates from 7 January 2019 to 30 December 2024.
- 124 columns in the workbook.
- 2 exact duplicate rows were identified.
- 611 Ontario records had no final discharge point name.
- Ontario records included both Reference and Exposure area types.
- Missing values occur in many measurement columns.
- Some results use a less-than sign (`<`) to show that a measurement is below the analytical detection limit. This must not be changed to zero.
- Three Ontario facility IDs were associated with more than one facility name in the earlier inspection. This needs investigation; it should not automatically be treated as an error.
- Some combinations of facility, date, discharge point and sampling-area details repeat. Repeated combinations are not automatically duplicate records.

These counts are results from the workbook version previously inspected. They should be recalculated and recorded again when the final raw file is loaded for the project, because government datasets can be updated.

### Questions to clarify

- What is the exact meaning, data type and unit of every column in the 124-column workbook?
- Does the data dictionary define every column, including bilingual or differently spelled headings?
- Is Facility ID the correct stable identifier for a facility in the database?
- Why do three facility IDs have more than one facility name in the inspected workbook?
- Why are 611 Ontario records missing a final discharge point name?
- What does each measurement flag mean, especially the less-than (`<`) symbol?
- Are values reported in consistent units across all facilities and years?
- How should records with missing measurements be represented in Oracle?
- How should repeated facility/date/sampling-area combinations be checked without deleting valid repeated samples?
- Does the current workbook still have the same number of records as the copy we inspected?

### Limitations

1. ECCC says that the published information is reported by mine operators and has not been verified for accuracy and completeness.
2. Many records have missing measurements. A missing value does not mean that the measured concentration was zero.
3. A result below the detection limit is not zero. The result and its flag must be preserved correctly.
4. Water-quality measurements do not directly measure vegetation recovery or prove that a mine has completed rehabilitation.
5. The ECCC dataset covers regulated metal and diamond mine facilities, while the UTM dataset covers three rehabilitated aggregate quarry sites. We have not established that these are the same sites.
6. The dataset is wide, with 124 columns. We need to study the data dictionary and select the fields relevant to the project instead of blindly creating one table with every column.
7. The workbook is updated in the government catalogue. We must record the download date and retain the exact source file used for the project.

### What this means for our project

This dataset will form the separate water-quality case study. We should preserve facility ID, facility name, collection date, sampling area type, discharge-point information, measurement values, units and measurement flags where available. We should not turn missing values or below-detection results into zero. We should also record the source file version and cleaning steps.

---

## Additional source — Ontario Regulation 35/24 and the Mine Rehabilitation Code

### What the source is about

Ontario Regulation 35/24 is a regulation under the Mining Act. It sets rehabilitation standards and requirements for closure plans. The Mine Rehabilitation Code is incorporated by reference into the regulation. The new framework took effect on 1 April 2024.

### Important observations

1. Rehabilitation has a wider meaning than planting vegetation.
2. The regulation and code address mine hazards, physical stability, water and waste management, monitoring and closure planning.
3. The regulation includes requirements for monitoring programmes in certain circumstances.
4. The regulation's schedule includes requirements for the contents of rehabilitation information, including a summary of monitoring results.
5. This legal source helps us understand the broader context in which mine rehabilitation monitoring takes place.

### Questions to clarify

- Which legal requirements are relevant background for our project, and which are outside our database scope?
- Which of those requirements can be examined using the UTM and ECCC datasets?
- What additional data would be needed to assess closure-plan compliance or the full rehabilitation status of a mine?

### Limitations

1. A regulation explains legal requirements; it is not a dataset containing the observations needed for our database.
2. Our selected datasets do not cover every rehabilitation requirement in the regulation.
3. Our project must not claim to certify legal compliance or determine that a mine is fully rehabilitated.

### What this means for our project

This regulation gives the project legal and technical context. Our database will organise selected environmental observations; it will not replace regulatory inspections, closure plans or professional rehabilitation assessments.

---

# 4. Issues investigated and clarification status

This section distinguishes issues that have been checked from issues that remain open.

| Issue | What we found | Current status / action |
|---|---|---|
| Site Three rehabilitation year in UTM source | Dataset page says 2022. The paper abstract says 2022, but Table 1 says 2019. | **Unresolved.** Ask the authors or data publisher to confirm. Until then, store the year as unconfirmed or leave it out of analysis. |
| UTM survey coverage | The three sites have 4, 4 and 3 survey dates respectively, for 11 site-survey dates. | **Clarified from the dataset page.** Do not assume all sites were surveyed on all dates. |
| UTM cover units | The dataset describes fractional cover, but the workbook values and any unusual values need to be checked directly. | **Needs workbook validation.** Confirm whether values are fractions or percentages before setting constraints or converting values. |
| UTM green plus dead cover totals | Some values do not sum to 1; the paper also discusses bare soil as a land-cover class in the sampling method. | **Partly explained, not fully resolved.** Check each worksheet and the paper's method. Do not force totals to 1. |
| UTM values above 100% | Earlier workbook inspection flagged some Site One values above 100%. | **Needs rechecking.** Confirm the exact cells, column units and whether this is a data or formatting issue before changing anything. |
| ECCC licence | The official Open Government Portal record identifies the Open Government Licence – Canada. | **Clarified.** Keep attribution and the licence information with the dataset. |
| ECCC data verification | ECCC says the data are published as reported by mines and have not been verified for accuracy and completeness. | **Clarified.** Explain this limitation in the project documentation. |
| ECCC below-detection values | The workbook uses a less-than (`<`) flag for some measurements. | **Meaning identified.** Preserve the flag and value; do not convert it to zero. Confirm the exact dictionary convention for each field. |
| ECCC missing values | Many measurement fields contain missing values. | **Observed.** Decide how to represent missing values in Oracle without treating them as zero. |
| ECCC repeated records | Two exact duplicate rows were identified; other repeated facility/date/area combinations may be valid repeated samples. | **Needs investigation.** Compare all relevant fields and source identifiers before removing anything. |
| ECCC facility-name differences | Three facility IDs were associated with more than one facility name in the inspected workbook. | **Needs investigation.** Check the data dictionary and original records; do not assume the facility ID is wrong. |
| ECCC final discharge point names | 611 Ontario records in the inspected copy had no final discharge point name. | **Observed.** Determine whether the field is optional or not applicable in those records. |
| Relationship between UTM and ECCC sites | The UTM dataset covers three aggregate quarry sites; ECCC covers regulated metal and diamond mine facilities. No shared site IDs have been established. | **Clarified for design.** Keep the case studies separate; do not create a false site-level join. |
| AMIS data reuse | The Ontario catalogue lists King's Printer for Ontario terms, and AMIS material includes a data accuracy disclaimer. | **Caution required.** Use AMIS as an existing-system reference; do not republish the full raw AMIS data without confirming permission. |
| Regulation 35/24 | The regulation and Mine Rehabilitation Code took effect on 1 April 2024. | **Clarified.** Use Regulation 35/24 as the current legal background source, not the superseded Regulation 240/00. |

---

# 5. Main research gaps identified

Based on the sources investigated, the following gaps are relevant to our project:

1. **Environmental information is published in different datasets.** Vegetation observations and mine-related water-quality observations have different structures, identifiers and measurement types. A database can organise them in one project while keeping their case studies separate.
2. **Historical observations need to be organised by date.** Both datasets contain observations from different dates. A database can support retrieval and comparison over time.
3. **Data quality needs careful handling.** The workbooks contain missing values, repeated records, inconsistent headings and special measurement flags. These must be investigated and documented.
4. **Vegetation cover is only one part of rehabilitation.** The research literature warns that vegetation cover alone cannot prove full ecological recovery.
5. **Water quality is also only one part of environmental monitoring.** Water measurements do not prove that vegetation or the whole mine site has recovered.
6. **The datasets do not provide a complete picture of every Ontario mine.** The UTM study has three quarry sites, while the ECCC data cover regulated metal and diamond mine facilities.
7. **A monitoring database must preserve source information.** Each record should retain enough information to identify where it came from, when it was collected, what was measured and in which unit.

## 6. Project scope and boundaries

The proposed Oracle database will organise and analyse two independent Ontario environmental monitoring case studies:

- **Land and vegetation case study:** UTM field sampling data from three rehabilitated quarry sites.
- **Water-quality case study:** ECCC water-quality records from Ontario metal and diamond mine facilities.

The database is intended to support structured storage, searching, historical comparisons and reports. It is not intended to:

- Prove that all Ontario mines have been rehabilitated.
- Certify that a mine meets legal closure requirements.
- Treat the UTM quarry sites and ECCC mine facilities as the same physical sites.
- Replace AMIS, ECCC reporting, field inspections or professional environmental assessments.
- Predict rehabilitation success unless a separate, properly supported analysis is developed.

---

# 7. Data handling rules for the project

1. Keep an untouched copy of every original dataset.
2. Record the download date, original filename, publisher, source link and licence.
3. Never change the original workbook directly.
4. Make a separate cleaned copy and document every change.
5. Do not convert missing measurements to zero.
6. Do not convert below-detection results to zero; preserve the result and its qualifier.
7. Do not delete repeated records until they have been checked against all relevant fields and source identifiers.
8. Keep UTM and ECCC records separate unless a verified relationship is found.
9. Record units and measurement methods wherever the source provides them.
10. Recalculate record counts during the final loading process and compare them with the counts recorded in this research log.

---

# 8. References

1. Environment and Climate Change Canada. (2026). *Environmental Effects Monitoring (EEM) — Metal and Diamond Mines — Water Quality Monitoring*. Government of Canada. https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea

2. McKenna, P. B., Lechner, A. M., Phinn, S., & Erskine, P. D. (2020). Remote sensing of mine site rehabilitation for ecological outcomes: A global systematic review. *Remote Sensing, 12*(21), 3535. https://doi.org/10.3390/rs12213535

3. Noonan, M., He, Y., Nelson, D. M., Ge, H., Siu, R., & Duval, T. P. (2025). Estimating seasonal fractional green and dead vegetation cover in rehabilitated ecosystems using drone remote sensing. *Ecological Informatics, 92*, 103456. https://doi.org/10.1016/j.ecoinf.2025.103456

4. O’Donnell, M. S., Whipple, A. L., Inman, R. D., Tarbox, B. C., Monroe, A. P., Robb, B. S., & Aldridge, C. L. (2024). *Remote sensing for monitoring mine lands and recovery efforts* (USGS Circular 1525). U.S. Geological Survey. https://doi.org/10.3133/cir1525

5. Office of the Auditor General of Ontario. (2024). *Follow-up on the 2022 performance audit: Management of hazards and emergencies in the environment*. https://www.auditor.on.ca/en/content/annualreports/arreports/en24/1-10FU_mgmthazards_en24.pdf

6. Ontario Ministry of Energy and Mines. (n.d.). *Abandoned Mines Information System (AMIS)*. Ontario Data Catalogue. https://data.ontario.ca/en/dataset/abandoned-mines-information

7. Ontario. (2024). *Ontario Regulation 35/24: Rehabilitation of Lands*, under the Mining Act. https://www.ontario.ca/laws/regulation/240035

8. University of Toronto Mississauga, RSSEM Lab. (n.d.). *Ecosystem Rehabilitation Dataset*. https://yuhonghelab.com/ecosystem-rehabilitation.html

---

## 9. Research log completion note

This log records the sources and issues identified during the initial investigation. It does not mean every uncertainty has been solved. In particular, the Site Three rehabilitation-year conflict and several workbook-level data-quality questions must remain open until they are checked with the original documentation or the data publisher.

The final database design and data-cleaning decisions must be based on the original workbooks and their data dictionaries, not only on this summary.

## Conclusion: Unresolved Issues and Limitations

Although the research and initial dataset inspections provided useful information about the suitability of the UTM and ECCC datasets, some issues could not yet be fully resolved. This is because certain details require further verification using the original data files, detailed technical documentation, or direct clarification from the organisations that published the data. The unresolved issues are listed below:

1. UTM Site Three rehabilitation year: The UTM dataset webpage and research paper abstract identify 2022 as the rehabilitation year, while Table 1 of the same published paper identifies 2019. The correct year has not yet been confirmed.

2. UTM vegetation values above 100%: Some observations in the UTM dataset were previously identified as potentially exceeding 100%. Their exact values, units and possible explanations still need to be checked against the original spreadsheet and data collection methods.

3. UTM vegetation cover measurements: It has not yet been confirmed whether green and dead vegetation cover values are recorded as fractions or percentages. This must be clarified before standardising the data.

4. ECCC facility names and identification numbers: Some ECCC Facility IDs are associated with more than one facility name. Further investigation is needed to establish whether this represents name changes, alternative naming conventions or inconsistencies in reporting.

5. Missing ECCC discharge point names: A number of Ontario records do not contain a final discharge point name. The reason for these missing values has not yet been established.

6. Repeated ECCC records: Some records have repeated combinations of facility, collection date, discharge point, sampling area and area type. It is not yet clear whether these represent genuine repeated measurements, separate sampling events or duplicate entries.

These issues have been documented rather than resolved through assumptions. Making unsupported corrections could affect the accuracy and reliability of the database. Therefore, they will remain clearly identified as data limitations until they can be verified using the original documentation or clarification from the data publishers. During the data-cleaning and database-design phases, the original values will be preserved, and any necessary corrections or assumptions will be properly documented.

Overall, the datasets remain useful for the proposed academic project, but these limitations must be considered when designing the database and interpreting its results.
