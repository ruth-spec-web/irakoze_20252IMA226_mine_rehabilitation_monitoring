# Mine Rehabilitation Monitoring and Environmental Recovery Database

**Course:** INSY 8311 — Database Development with PL/SQL  
**Student:** IRAKOZE RUTH LORIANE  
**Student ID:** 20252IMA226  
**Group:** B  
**Academic Year:** 2026–2027  
**Instructor:** Eric Maniraguha  

**GitHub Repository:** https://github.com/ruth-spec-web/irakoze_20252IMA226_mine_rehabilitation_monitoring

## 1. Project Overview

This project focuses on developing an Oracle database for organising and analysing mine rehabilitation and environmental monitoring information in Ontario, Canada.

The project uses two independent environmental monitoring case studies: vegetation recovery observations from rehabilitated aggregate quarry sites and water-quality monitoring records from regulated metal and diamond mine facilities.

The database will help organise monitoring records, support historical analysis and produce useful environmental monitoring reports.

## 2. Problem Statement

Environmental recovery monitoring involves different types of information, including vegetation measurements and water-quality observations. These records are available in separate datasets with different structures and identification systems.

A structured database is needed to organise these records, maintain their relationships and support the analysis of environmental monitoring information.

## 3. Project Objectives

### Main Objective

To develop an Oracle database for organising and analysing land-rehabilitation and mining-related water-quality monitoring information from two independent Ontario case studies.

### Specific Objectives

1. To examine and prepare the selected environmental monitoring datasets.
2. To design relational database tables that organise the two datasets appropriately.
3. To implement the database using Oracle SQL and PL/SQL.
4. To develop database operations and reports for retrieving and analysing monitoring information.
5. To develop an interactive way of accessing the database and presenting results.

## 4. Data Sources

### Dataset A: Ecosystem Rehabilitation Dataset

- Publisher/research source: University of Toronto Mississauga research team.
- Study year: 2023.
- Records: 94 sampling plots across three rehabilitated aggregate quarry sites.
- Information: Green vegetation cover, dead vegetation cover and vegetation spectral indices.
- Licence: Creative Commons Attribution 4.0 (CC BY 4.0).

Source: https://yuhonghelab.com/ecosystem-rehabilitation.html

### Dataset B: Metal and Diamond Mines Water Quality Monitoring

- Publisher: Environment and Climate Change Canada (ECCC).
- Data period: 2019–2024.
- Ontario records selected: 2,737.
- Ontario facility identifiers: 52.
- Information: Mine facility details, sampling dates and water-quality measurements.
- Licence: Open Government Licence – Canada.

Source: https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea

**Important scope note:** These are two independent case studies. The project will not assume that the vegetation observations and water-quality records belong to the same physical mines.

## 5. Planned Technologies

- Oracle Database
- SQL
- PL/SQL
- GitHub for project version control
- An interactive application layer to be selected during development

## 6. Planned Database Features

The planned database will support:

- Organising environmental data from the two sources.
- Storing rehabilitation-site and vegetation observations.
- Storing mine-facility and water-quality monitoring records.
- Retrieving records using queries.
- Generating monitoring summaries and reports.
- Applying database validation, exception handling and auditing.

## 7. Project Phases

The project will be developed through the following phases:

- Phase 0: Research and proposal.
- Phase I: Business process modelling.
- Phase II: Data sourcing and normalization.
- Phase III: Oracle PDB creation.
- Phase IV: Tables and data loading.
- Phase V: PL/SQL development.
- Phase VI: Advanced programming and auditing.
- Phase VII: Documentation, innovation and final presentation.

## 8. Repository Structure

The repository will contain separate folders for each project phase, including research documents, data preparation, database design, SQL scripts, PL/SQL programs, testing evidence and final documentation.

## 9. Project Status

**Current status:** Repository established. Project research and proposal preparation are in progress.

Implementation features and results will be documented as they are developed and tested.

## 10. References and Data Attribution

Noonan, M., He, Y., Nelson, D. M., Ge, H., Siu, R., & Duval, T. P. (2025). Estimating seasonal fractional green and dead vegetation cover in rehabilitated ecosystems using drone remote sensing. *Ecological Informatics, 92*, 103456. https://doi.org/10.1016/j.ecoinf.2025.103456

Environment and Climate Change Canada. Metal and diamond mines water quality monitoring dataset. https://open.canada.ca/data/en/dataset/9d1de4c5-7e6c-45f7-b71b-aee314cc79ea

Dataset reuse will follow the respective licence and attribution requirements.
