# Iris Flower Classification

A beginner-friendly machine learning project that predicts Iris flower species from four measurements using Logistic Regression and scikit-learn.

## Dataset
Uses the built-in Iris dataset from scikit-learn (150 records, 4 features, 3 species). No CSV download is required.

## Setup
1. Open Terminal and move into this folder:
   ```bash
   cd iris_flower_classification
   ```
2. Create and activate a virtual environment (recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
   On Windows:
   ```powershell
   .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `iris_classification.ipynb` and run the cells from top to bottom.

## Project contents
- `iris_classification.ipynb` — complete workflow: load data, explore/visualize, split, scale, train, evaluate, and predict.
- `requirements.txt` — Python dependencies.

## Model
Logistic Regression with a stratified 80/20 train-test split and feature standardization. The notebook prints accuracy and a classification report, and displays a confusion matrix.

## Predict a new flower
The notebook includes an example measurement: `[5.1, 3.5, 1.4, 0.2]`.
