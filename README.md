# AIS ETA Prediction

Machine-learning experiments for predicting vessel estimated time of arrival (ETA) from AIS ship-tracking data. The notebook compares a Random Forest regressor with bidirectional LSTM and GRU sequence models.

## Dataset

The notebook downloads the processed AIS dataset from [Kaggle](https://www.kaggle.com/datasets/satyamrajput7913/ais-ship-tracking-vessel-dynamics-and-eta-data). Review the dataset page and its CC BY 4.0 attribution terms before reuse. The downloaded data is kept out of this repository.

## Setup

Use Python 3.10–3.12. Install the dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure Kaggle access without putting credentials in the notebook or repository:

- **Local:** create a Kaggle API token and set it in the `KAGGLE_API_TOKEN` environment variable, or configure the Kaggle CLI credentials normally.
- **Google Colab:** add a Colab Secret named `KAGGLE_API_TOKEN` and grant the notebook access to it.

Open `ETA_pred.ipynb` in Jupyter or upload it to Colab, then run the cells from top to bottom. The first cell downloads and extracts the dataset into `data/`.

## Workflow

The notebook performs basic data cleaning and missing-value imputation, trains and evaluates a Random Forest baseline, segments vessel records into voyages, splits by voyage to reduce data leakage, and trains/evaluates bidirectional LSTM and GRU models using 15-step sequences.

Model files, scaler files, metrics, downloaded data, and notebook checkpoints are generated locally and are ignored by Git.

## Project files

- `ETA_pred.ipynb` — end-to-end experiments and visualizations
- `requirements.txt` — Python dependencies
- `.gitignore` — excludes local data, credentials, and generated artifacts
