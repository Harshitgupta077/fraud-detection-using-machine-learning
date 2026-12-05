# Fraud Detection Using Machine Learning

A Jupyter notebook exploring transaction preprocessing and support-vector classification for fraud detection.

## Notebook workflow

The notebook fraud test.ipynb loads transaction data, encodes categorical fields, and trains an SVC classifier using scikit-learn.

## Evaluation status

The current notebook fits on the available data and does not include a separate held-out evaluation or reported performance metrics. Model performance should not be inferred from the training run; add a train/test split and suitable evaluation before presenting predictive results.

## Data and setup

The notebook expects a local fraudTest.csv file, which is not included in this repository. Obtain an authorized copy of the dataset, update the notebook's local file path, and run it in Jupyter. Install Jupyter, pandas, and scikit-learn in your Python environment.
