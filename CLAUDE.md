# Data storage

## Location
- Large data is stored in the Cloudflare R2 bucket `ds-data`, not in this repository.
- Credentials are provided as Codespaces secrets (`R2_ACCOUNT_ID`, `R2_KEY_ID`, `R2_SECRET`). Never print, log or hard-code them.

## Reading data
- Load data with `get_connection()` and `load_data()` from `src/data_io.py`. Do not read R2 with any other method.
- Raw datasets: `raw/application_data`, `raw/loan_transaction`, `raw/recovery_transaction`, `raw/usedcar_transaction`.

## Writing data
- Save outputs with `save_data()` to `processed/<dataset_name>/`, one folder per dataset. Never save two datasets into the same folder.
- The file in each folder is named after the folder with its extension, e.g. `processed/behaviour_factors/behaviour_factors.parquet`. `save_data()` applies this automatically.
- Processed datasets are shared across projects. Never choose a dataset name yourself: ask the user for the name before writing.
- Before writing, check that the target folder does not already exist. If it exists, stop and ask before overwriting.
- Never write to or delete anything under `raw/`.
- R2 has no recycle bin. Deleted or overwritten files cannot be recovered.

## Small files in this repository
- Small CSV outputs (e.g. summary tables, model parameters) are saved under `data/processed/<name>.csv` and committed to GitHub, not to R2.
- Small aggregated Parquet outputs (e.g. `data/processed/monthly_odr.parquet`, monthly ODR series) may also be saved under `data/processed/<name>.parquet` and committed.
- Never commit row-level Parquet datasets (e.g. training samples such as `processed/cohort_train`) or any file larger than 10 MB: those go to R2.
- Trained models (e.g. `model/model.cbm`, `model/model_study.pkl`) are saved under `model/` and committed to GitHub, not to R2.
- Notebook outputs, including row-level previews such as `df.head()`, may be committed.
