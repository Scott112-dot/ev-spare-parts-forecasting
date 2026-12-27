# Forecasting demand for EV spare parts

Can an accurate demand forecast still lead to expensive inventory decisions? Our team compared forecast errors with holding and stockout costs across 24 parts and 78 weeks of warehouse data.

## Explore the analysis

- [Notebook with saved results](ev_spare_parts_inventory_forecasting.ipynb) — data validation, demand patterns, walk-forward evaluation and reorder decisions.
- [Project report and team credits](report.pdf)
- [Reorder recommendations](reorder_recommendations.csv)

## Running locally

The original input files were absent from the submission archive. You can read the saved results without them. To rerun, place authorized copies of parts.csv, demand.csv and inventory.csv in a data directory at the repository root. Install dependencies with `python -m pip install -r requirements.txt`, launch `jupyter lab` and run the notebook from the repository root. This may overwrite the output CSV.
