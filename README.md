# UK Census Country of Birth: Harmonised Classification and Crosswalk

A **reusable Python and pandas workflow** to harmonise Country of Birth classifications across the three UK census jurisdictions (England and Wales, Scotland and Northern Ireland), combining category mapping, geographical aggregation and automated validation.

## Notebook

[**View the complete harmonisation workflow →**](uk_census_country_of_birth_crosswalk.ipynb)

## Project Overview

The three UK census authorities (ONS, NRS and NISRA) publish different Country of Birth classifications, with variations in category structures, geographical granularity and coverage. These differences complicate direct comparison and integration of census data across the three jurisdictions.

This project develops a common harmonised classification and crosswalk, retaining individual country categories wherever possible and grouping less consistently represented categories into broader geographical or residual categories.

The workflow uses the NISRA classification as the initial reference domain, followed by cross-dataset category mapping and coverage assessment to refine the harmonised classification. Original source codes and labels are preserved throughout the process.

## Technical Highlights

- **Structured data preparation:** official classification tables ingested and consolidated using pandas; hierarchical category labels parsed to support geographical grouping.
- **Controlled category mapping:** initial harmonised categories established from the NISRA classification and used to guide manual crosswalk construction in LibreOffice Calc.
- **Cross-dataset coverage assessment:** category frequencies evaluated across the three classifications using `COUNTIF`; categories with insufficient coverage grouped into harmonised residual categories.
- **Documented harmonisation framework:** classification decisions and aggregation criteria recorded to ensure consistency and transparency.
- **Automated validation:** Python assertions check composite key uniqueness, missing values, valid dataset identifiers and expected source category counts.
- **Traceability and reusability:** original category codes and labels retained alongside harmonised assignments; final crosswalk exported as a standalone CSV reference.

## Requirements

- Python 3
- pandas
- Jupyter Notebook
- LibreOffice Calc (used for manual crosswalk construction)

## How to Run

1. Clone or download the repository, keeping the folder structure unchanged.
2. Open `uk_census_country_of_birth_crosswalk.ipynb` in Jupyter Notebook or JupyterLab.
3. Check the project paths and ensure the source classification CSV files are available in `DATA/RAW`.
4. Run the notebook cells in sequence to reproduce the data preparation and validation workflow.

The manual crosswalk construction stage is documented in the notebook; the final crosswalk is loaded for automated validation and export.

## Repository Structure

| Path | Content |
|---|---|
| `uk_census_country_of_birth_crosswalk.ipynb` | Jupyter Notebook documenting the complete harmonisation workflow |
| `DATA/RAW` | Original classification tables extracted from the three statistical authorities |
| `DATA/STAGED` | Intermediate files used during crosswalk construction |
| `DATA/PROCESSED` | Final validated crosswalk (`country_of_birth_crosswalk.csv`) |
| `LICENSE` | MIT Licence |

## Data Sources

The harmonisation is based on the official Country of Birth classifications published by:

- **Office for National Statistics (ONS):** [Country of Birth – Census 2021](https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/internationalmigrationvariablescensus2021/countryofbirth)
- **National Records of Scotland (NRS):** [Country of Birth – Census 2022](https://www.scotlandscensus.gov.uk/metadata/country-of-birth/)
- **Northern Ireland Statistics and Research Agency (NISRA):** [Country of Birth – Census 2021](https://build.nisra.gov.uk/en/metadata/variable?d=PEOPLE&v=COB_1000)

Original classification definitions and source materials remain subject to the respective terms of their publishing authorities.

## Tools

Python · pandas · Jupyter Notebook · LibreOffice Calc

## Licence

The code in this repository is released under the [MIT Licence](LICENSE). Original classification definitions and source materials remain subject to the terms of their respective publishing authorities.