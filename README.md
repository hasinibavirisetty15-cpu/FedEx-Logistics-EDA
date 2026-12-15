# FedEx Logistics — Exploratory Data Analysis

Exploratory analysis of the SCMS Delivery History dataset using Python.

## Repository contents

All files are currently stored in the repository root:

- `SCMS_Delivery_History_Dataset.csv` — source dataset.
- `FedEx_Logistics_EDA.ipynb` — Jupyter notebook containing the analysis code.
- `FedEx_Logistics_EDA_Report.pdf` — PDF report.
- `01_shipment_mode.png` through `10_value_hist.png` — exported visualizations.
- `PROJECT_SUMMARY.md` — brief project summary.
- `dataset_profile.csv`, `delivery_status_counts.csv`, `delay_by_shipment_mode.csv` — supporting analysis tables.

## Project presentation video

[▶ Watch the FedEx Logistics EDA presentation](https://drive.google.com/file/d/1j14PYXjpBlzmh9KzDB3ikqQIxsEt0gG_/view?usp=sharing)

Make sure the Google Drive file's General access is set to **Anyone with the link** so reviewers can watch it.

## Run the notebook

1. Download or clone this repository.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open `FedEx_Logistics_EDA.ipynb` in Jupyter Notebook or upload it to Google Colab.
4. Keep `SCMS_Delivery_History_Dataset.csv` in the same folder as the notebook when running locally. In Colab, upload the CSV to the session's `/content` folder.
5. Run the notebook cells from top to bottom.

The notebook checks several common dataset locations automatically and reports a clear error if the CSV cannot be found.

## Notes

Delivery status is derived by comparing scheduled and delivered dates. Records without a usable delivered date are labelled `Unknown`. This is descriptive exploratory analysis; observed associations do not establish causation.
