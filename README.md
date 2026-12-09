# BAN 6003 Final Project Option 1: Movies and Audience Ratings

**BAN 6003: Data Management and Analytics Integration**  
**Predicting Movie Success to Guide Content Strategy**  
**Matthew Flores, December 2026**

This repository contains my final project for the Movies option: the final report notebook, milestone notebooks, curated data files, the final ABT, the data dictionary, and model outputs.

## Start Here

Open:

```bash
notebooks/Movies_Final_Project.ipynb
```

An HTML copy of the report is in:

```bash
reports/Movies_Final_Project.html
```

The final notebook includes all 12 report sections:

- business problem and analytical question
- data sources, profiling, cleaning and transformation
- integration, SQL validation and ABT construction
- data dictionary and final ABT checks
- modeling, results and business interpretation
- limitations, ethics, recommendations and AI use disclosure

The milestone notebooks (`Milestone_1.ipynb`, `Milestone_2.ipynb`, `Milestone_3.ipynb`) show the work that built up to the final report.

## Data

The curated CSV files are in:

```bash
data/raw/
```

See `data/README.md` for row meaning, expected keys, and join guidance for each file.

## Working Environment

Local path:

```bash
python -m pip install -r requirements.txt
code .
```

Open the final notebook and run cells from top to bottom.

## Repository Organization

- `notebooks/`: final report and milestone notebooks
- `data/`: provided data files
- `outputs/`: final ABT (`movies_final_abt.csv`), data dictionary (`movies_data_dictionary.csv`), cleaning log, and processed tables
- `reports/`: HTML report, model metrics, threshold chart, and presentation slides