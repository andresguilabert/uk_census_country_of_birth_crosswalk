# UK Census Country of Birth: Harmonised Classification and Crosswalk

A reusable workflow using Python and pandas to harmonise Country of Birth classifications across the three UK census jurisdictions (England and Wales, Scotland and Northern Ireland), combining data preparation, manual category mapping, cross-dataset coverage assessment and automated validation.

## Notebook

[**View the complete harmonisation workflow →**](https://github.com/andresguilabert/uk_census_country_of_birth_crosswalk/blob/main/uk_census_country_of_birth_crosswalk.ipynb)

## Project Overview

The three UK census authorities (ONS, NRS and NISRA) publish different Country of Birth classifications, with variations in category definitions, geographical granularity and coverage. These differences make it difficult to compare and integrate census data across the three jurisdictions.

The NISRA classification provides the initial reference framework for harmonisation because it identifies fewer countries individually than the ONS and NRS classifications. During crosswalk construction, categories from all three sources are reviewed and standardised. Individual country categories are retained only where the countries are represented in all three datasets. Countries of birth within the UK (England, Scotland, Wales and Northern Ireland), together with the Crown Dependencies, are grouped into a single **United Kingdom and Crown Dependencies** category. Other countries not individually represented across all three datasets are assigned to broader geographical or residual categories. Each mapping is assigned a `match_type` to describe the type of correspondence. Original source codes and labels are retained to ensure traceability.

## Technical Highlights

- **Data ingestion and consolidation:** official classification tables from ONS, NRS and NISRA loaded into pandas and combined into a common working dataset.
- **Hierarchical label parsing:** compound source labels split into their geographical components to extract country names, usually the final element, simplifying subsequent harmonisation.
- **Harmonised classification design:** NISRA used as the starting point for defining common categories, retaining individual countries represented in all three datasets and grouping others into broader geographical or residual categories.
- **Manual crosswalk construction:** source categories assigned to harmonised categories in LibreOffice Calc, using controlled category selection and documented `match_type` values.
- **Cross-dataset category coverage:** `COUNTIF` used to count how many source classifications contain each country or category, identifying those present in only one or two classifications and informing harmonisation decisions.
- **Mapping cardinality:** source-to-harmonised relationships classified as `1:1` or `n:1`, distinguishing individual mappings from mappings that combine multiple source categories.
- **Automated validation:** Python checks used to assess source category uniqueness, data completeness and the validity of mapping classifications.
- **Traceability and export:** original source codes and labels retained alongside harmonised assignments; the validated crosswalk exported as a standalone CSV reference.


## Requirements

- Python 3
- Dependencies listed in `requirements.txt`
- Jupyter Notebook or JupyterLab
- LibreOffice Calc (required for manual crosswalk construction)

## How to Run

1. Clone or download the repository, keeping the folder structure unchanged.
2. Install the Python dependencies using `pip install -r requirements.txt`.
3. Open `uk_census_country_of_birth_crosswalk.ipynb` in Jupyter Notebook or JupyterLab.
4. Ensure the original classification CSV files are available in `DATA/RAW`.
5. Run the notebook cells in sequence to reproduce the data ingestion, preparation, validation and export stages.

The crosswalk construction involves an intermediate manual stage in LibreOffice Calc. The resulting preliminary crosswalk is subsequently processed and validated using Python before final export.

## Repository Structure

| Path | Content |
|---|---|
| `uk_census_country_of_birth_crosswalk.ipynb` | Jupyter Notebook documenting the harmonisation workflow |
| `DATA/RAW` | Original classification tables from the three statistical authorities |
| `DATA/STAGED` | Intermediate files used during category preparation and crosswalk construction |
| `DATA/PROCESSED` | Final validated crosswalk (`country_of_birth_crosswalk.csv`) |
| `requirements.txt` | Python project dependencies |
| `README.md` | Project documentation |
| `LICENSE` | MIT Licence |

## Data Sources

The harmonisation is based on the official Country of Birth classifications published by:

- **Office for National Statistics (ONS):** [Country of Birth – Census 2021](https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/internationalmigrationvariablescensus2021/countryofbirth)
- **National Records of Scotland (NRS):** [Country of Birth – Census 2022](https://www.scotlandscensus.gov.uk/metadata/country-of-birth/)
- **Northern Ireland Statistics and Research Agency (NISRA):** [Country of Birth – Census 2021](https://build.nisra.gov.uk/en/metadata/variable?d=PEOPLE&v=COB_1000)

The resulting harmonised classification is an independent analytical framework developed for cross-dataset comparison. It does not replace or represent an official classification published by any of the three statistical authorities.

Original classification definitions and source materials remain subject to the respective publishing authorities' terms.

## Tools

Python · pandas · matplotlib · IPython · Jupyter Notebook · LibreOffice Calc

## Licence

The code in this repository is released under the [MIT Licence](https://github.com/andresguilabert/uk_census_country_of_birth_crosswalk/blob/main/LICENSE). Original classification definitions and source materials remain subject to the terms of their respective publishing authorities.