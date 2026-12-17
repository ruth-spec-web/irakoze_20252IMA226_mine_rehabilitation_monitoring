# Phase III: Oracle Pluggable Database Creation

## Project Information
- **Project:** Mine Rehabilitation Monitoring and Environmental Recovery Database
- **Student:** IRAKOZE RUTH LORIANE
- **Student ID:** 20252IMA226
- **Group:** B
- **Database:** Oracle Database

## 1. Pluggable Database (PDB)

The project PDB was successfully created with the following name:

`B_20252IMA226_RUTH_MR_DB`

The PDB was opened in READ WRITE mode, and its open state was saved so that Oracle can automatically reopen it after a database restart.

## 2. Administrator Account

The project administrator account is:

- **Username:** `RUTH_ADMIN`
- **Role:** `DBA`

The account was configured and successfully tested by connecting to the project PDB.

## 3. Tablespaces

Three tablespaces were created:

| Tablespace | Initial Size | Maximum Size | Purpose |
|---|---:|---:|---|
| MR_DATA | 100 MB | 1 GB | Stores project data |
| MR_IDX | 50 MB | 500 MB | Stores indexes |
| MR_TEMP | 50 MB | 500 MB | Temporary database operations |

All three tablespaces and their physical files were verified using Oracle data dictionary views.

## 4. Verification

The following items were checked:
- PDB exists and is open in READ WRITE mode.
- PDB saved state is OPEN.
- RUTH_ADMIN has the DBA role.
- All three tablespaces exist with the required types and initial sizes.
- Tablespace data files and temporary files are present.

## 5. Evidence

Screenshots of the SQL*Plus commands and their successful outputs are stored in the `screenshots/` folder.
