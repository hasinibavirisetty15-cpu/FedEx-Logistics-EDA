# FedEx Logistics EDA

## Files
- `notebooks/FedEx_Logistics_EDA.ipynb` — reproducible EDA notebook.
- `data/SCMS_Delivery_History_Dataset.csv` — source dataset supplied for the project.
- `visualizations/` — generated exploratory charts.
- `reports/` — dataset profile and delivery summary tables.

## Run
1. Install Python 3.10+.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn jupyter`.
3. Open `notebooks/FedEx_Logistics_EDA.ipynb` in Jupyter or Google Colab.
4. If using Colab, upload the CSV and update `DATA_PATH` to the uploaded file path.

## Important
Delivery status is derived from scheduled and delivered dates. Missing delivered dates are labelled `Unknown`. This is descriptive EDA; associations do not prove causation.
