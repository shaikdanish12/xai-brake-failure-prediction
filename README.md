# Explainable AI Brake Failure Prediction

This project explores explainable machine learning for predicting brake or vehicle system failures with the APS failure dataset. Its main implementation is the Jupyter notebook at [`code/brake_failure.ipynb`](code/brake_failure.ipynb).

The notebook preprocesses the data, imputes missing values, applies SMOTE, trains a Random Forest classifier, evaluates it, and uses SHAP to explain feature contributions. It saves trained model artifacts and generates plots. The supplied `models/` folder contains the included model files and visualization images.

## Data

The supplied datasets are in [`dataset/`](dataset/):

- `aps_failure_training_set.csv`
- `aps_failure_test_set.csv`

The notebook currently reads `/content/aps_failure_training_set.csv`, which is a Google Colab path. When running locally, update that path to `dataset/aps_failure_training_set.csv` (and set up the test data path as needed).

## Materials

The archive also includes project reports, papers, presentation files, and submission documents in the root and the `paper/`, `report/`, `submission/`, `upload/`, and `refernce paper/` folders. They are retained as supplied.

## Run

Open `code/brake_failure.ipynb` in Jupyter or Google Colab. Install the Python packages imported by the notebook in the selected environment, and make sure its dataset paths point to the files in `dataset/`.

This is a research/academic project. Predictions are experimental and should not be used as the sole basis for vehicle maintenance or safety decisions.
