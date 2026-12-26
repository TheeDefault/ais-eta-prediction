# AIS ETA Prediction

[![Python 3.10–3.12](https://img.shields.io/badge/python-3.10%E2%80%933.12-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Kaggle Dataset](https://img.shields.io/badge/dataset-Kaggle-20BEFF.svg)](https://www.kaggle.com/datasets/satyamrajput7913/ais-ship-tracking-vessel-dynamics-and-eta-data)

An end-to-end machine-learning notebook for predicting vessel estimated time of arrival (ETA) from AIS ship-tracking data. The project compares a Random Forest baseline with bidirectional LSTM and GRU sequence models.

## Highlights

- Cleans AIS records and imputes missing values
- Converts invalid heading values to missing data
- Evaluates a Random Forest baseline
- Segments vessel movements into voyages to reduce temporal leakage
- Builds 15-step voyage sequences
- Trains and evaluates bidirectional LSTM and GRU networks
- Produces loss curves, prediction plots, and residual diagnostics

## Repository Structure

```text
AIS ETA Prediction/
|-- ETA_pred.ipynb    # End-to-end data preparation and model experiments
|-- requirements.txt  # Python dependencies
|-- .gitignore        # Local data and generated artifact exclusions
|-- LICENSE           # MIT license for this repository
`-- README.md
```

## Dataset

The notebook downloads the processed AIS dataset from [Kaggle](https://www.kaggle.com/datasets/satyamrajput7913/ais-ship-tracking-vessel-dynamics-and-eta-data). Review the dataset page and its attribution terms before reuse; the downloaded data is kept outside this repository.

## Setup

Python 3.10–3.12 is recommended.

```bash
python -m venv .venv
# Windows activation
.venv\Scripts\activate
# macOS/Linux activation
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure Kaggle access without placing credentials in the notebook or repository:

- **Local:** configure the Kaggle CLI normally or set `KAGGLE_API_TOKEN`.
- **Google Colab:** add a Colab Secret named `KAGGLE_API_TOKEN` and grant the notebook access to it.

Open `ETA_pred.ipynb` in Jupyter or upload it to Colab, then run the cells from top to bottom. The first cell downloads and extracts the dataset into `data/`.

## Workflow

1. Download and inspect the processed AIS dataset.
2. Clean missing values and invalid sentinel values.
3. Train and evaluate the Random Forest regression baseline.
4. Segment AIS observations into voyages by vessel and time gaps.
5. Standardize numerical features and construct 15-step sequences.
6. Train and evaluate bidirectional LSTM and GRU models.
7. Compare performance with MAE, RMSE, and R-squared metrics.

## Generated Files

The following outputs are generated locally and excluded by `.gitignore`:

- `data/` — downloaded and extracted dataset files
- `*.keras` — trained neural-network models
- `*.pkl` — serialized preprocessing artifacts
- Notebook checkpoints and evaluation artifacts

## License

The source code in this repository is licensed under the [MIT License](LICENSE). The dataset remains subject to its original Kaggle license and terms.
