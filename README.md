# Coffee Market Dynamics

Global coffee production, exports, imports and domestic consumption, 1990-2019. Python (pandas), Jupyter and Tableau.

The repository is named `global-coffee-market-analysis`; "Coffee Market Dynamics" is the name of the project and of the dashboard.

[Executive Report](https://drive.google.com/file/d/1iAplfx4dO74wpKBh7gXjRb_sYpMU0IrP/view?usp=drive_link) (also in `reports/`) | [Jupyter Notebook](notebooks/global-coffee-market-analysis.ipynb) | [Tableau Dashboard](https://public.tableau.com/app/profile/ezequiel.gonzalez6062/viz/Global_Coffe_Market_Analysis_1990-2019/Dashboard1?publish=yes)

## Dashboard Preview

![Dashboard Preview](images/Dashboard_Preview.png)

## Project Overview

The project combines four country-level coffee datasets (production, domestic consumption, exports, imports) into one analytical table, `data/processed/coffee_master.csv` (90 countries, 30 years, 2,700 rows), and explores:

* Which countries dominate coffee production and exports?
* How do producing countries differ in domestic consumption?
* Which countries appear only as importers?
* How did these figures evolve between 1990 and 2019?

Deliverables: the cleaned table, a Python EDA notebook, an interactive Tableau dashboard and an executive report.

## Dataset

The data is described by the author as coming from the International Coffee Organization (ICO). The download URLs are not recorded in this repository.

| File in `data/raw/` | Content | Used in the analysis |
| --- | --- | --- |
| `Coffee_production.csv` | Production by country and crop year (55 producing countries) | Yes |
| `Coffee_domestic_consumption.csv` | Domestic consumption by country and crop year (the same 55 producing countries) | Yes |
| `Coffee_export.csv` | Exports by country and calendar year | Yes |
| `Coffee_import.csv` | Imports by country and calendar year (35 importing countries) | Yes |
| `Coffee_importers_consumption.csv` | Consumption of importing countries (35 countries) | No |
| `Coffee_re_export.csv` | Re-exports | No |
| `Coffee_green_coffee_inventorie.csv` | Green coffee inventories | No |

Units are not stated in the source files. The ICO publishes these series in thousand 60-kg bags. The values in the files are multiples of 60,000, so they are in kilograms (bags x 60). For example, Brazil's 2018/19 production is 3,907,860,000 kg, equal to 65.1 million bags, close to the 64.8 million bags reported by USDA for the same year. The conversion was applied before the raw files were stored and is not documented; the author should confirm it. The notebook does not convert the values.

## Tools

| Tool | Purpose |
| --- | --- |
| Python, pandas, NumPy | Cleaning, reshaping and merging |
| Jupyter | Exploratory analysis |
| Matplotlib | EDA charts |
| Tableau Desktop | Interactive dashboard |
| Git and GitHub | Version control |

## Workflow

1. **Reshape and harmonize.** Each file is converted from wide (one column per year) to long format, country names are harmonized and crop years (1990/91) are mapped to their first calendar year (1990).
2. **Data quality.** Three export values for Brazil (2014, 2015 and 2019) are stored as the sentinel `-2147483648`, which is the minimum 32-bit integer and indicates an overflow in the source. They were treated as missing. Other gaps were kept as missing instead of being filled with estimates.
3. **Merge.** The four tables are joined by country and year into `coffee_master.csv`. Producing and importing countries do not overlap, so production and consumption are empty for the 35 importing countries and imports are empty for the 55 producing countries. These empty values are structural, not data errors.
4. **Explore and visualize.** Rankings, shares and trends in the notebook, then the Tableau dashboard.

## Key Findings

* **Brazil leads production in all 30 years** and has the highest cumulative production (75.1 billion units, against 28.8 for Viet Nam and 21.6 for Colombia).
* **Brazil leads exports in every year with an available value** (27 of 30). Its 2014, 2015 and 2019 export values are missing in the source, so those years cannot be ranked.
* **Brazil also has the highest domestic consumption among the 55 producing countries** in the dataset (27.8 billion units cumulative, against 4.9 for Indonesia). This comparison excludes importing countries, whose consumption is in a file that is not used.
* **Production is concentrated.** Brazil, Viet Nam and Colombia account for 55.6% of the cumulative production in the dataset, and the top five countries for 66.3%.
* **Countries play different roles.** The data separates 55 producing countries (production, consumption and exports) from 35 importing countries (imports only).

## Dashboard

The dashboard follows an explore, select, investigate flow: an interactive world map, KPI summary, a trend view of production, exports, imports and consumption by country, and tooltips.

## Repository Structure

```text
global-coffee-market-analysis/
|
+-- data/
|   +-- raw/          seven source CSV files (four are used)
|   +-- processed/    coffee_master.csv
+-- notebooks/        global-coffee-market-analysis.ipynb
+-- tableau/          Global_Coffe_Market_Analysis_1990-2019.twb
+-- reports/          Global_Coffee_Market_Analysis_Executive_Report.pdf
+-- images/           dashboard screenshots (Dashboard_Preview.png and others)
+-- README.md
```

## How to Explore

1. Open the Tableau dashboard and the executive report.
2. To rerun the analysis, open the notebook from the `notebooks/` folder; it reads `../data/raw/` and writes `../data/processed/coffee_master.csv`. Running it regenerates the same table (checked).

## Limitations

* **Units and source URLs are not documented** in the raw files; they are pending.
* **Producers and importers are separate groups.** Production and domestic consumption exist only for 55 producing countries, and imports only for 35 importing countries. "Global" production is the sum of those 55 countries in the dataset.
* **Brazil's export values for 2014, 2015 and 2019 are missing**, so cumulative Brazil exports are understated and the export ranking for those years is undefined.
* **Crop years and calendar years are combined.** Production and consumption are reported by crop year (for example 1990/91) and exports and imports by calendar year; the notebook maps each crop year to its first calendar year (1990/91 becomes 1990).
* **Three source files are not used** (importers' consumption, re-exports, inventories).
* The dataset covers only the countries listed in the source files.

## Author

**Ezequiel Gonzalez**, junior data and reporting analyst (Diplomatura en Bases de Datos, UTN FRBA).

LinkedIn: [Ezequiel Gonzalez](https://www.linkedin.com/in/ezequiel-gonzalez-data/)

GitHub: [NOSLEEPBEAST](https://github.com/NOSLEEPBEAST)
