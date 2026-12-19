# Los Angeles | Restaurant Market Analysis

**Author:** Ingryd Oliveira · TripleTen Data Analyst bootcamp (educational project)

## Business objective
Assess the restaurant market to inform a proposed robot-served cafe.

## Methodology
Cleaned establishment data, compared business types and chain status, analyzed seating capacity and street concentration.

## Key findings
Analyzed 9,648 establishments. Cafes represented 4.51% of the dataset and had a median of 21 seats. Results inform market investigation rather than guarantee business viability.

## Technologies
pandas, numpy, matplotlib, seaborn.

## Project files
- `analysis.ipynb`: original analysis, with reviewer feedback removed and local data paths adapted.
- `requirements.txt`: required Python packages (versions not pinned).

## Data and reproducibility
The original TripleTen datasets were not present in the recovered files. To reproduce the analysis, place the following files in a `data/` directory next to the notebook:

- `rest_data_us_upd.csv`

## How to run
From this repository's directory, create and activate a Python virtual environment, then run:

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The saved results are from the educational notebook; this portfolio copy has not been rerun against the original data.

## Contributions
Suggestions and feedback are welcome via repository issues.
