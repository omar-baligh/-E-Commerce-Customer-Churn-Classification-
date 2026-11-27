# E-Commerce Customer Churn Classification

Advanced Machine Learning (AIE322) project: a leakage-free binary classification workflow for predicting customer churn.

## Project contents

- `E-Commerce Customer Churn Classification.ipynb` — executed notebook with data cleaning, exploratory analysis, preprocessing pipelines, bias–variance and logistic-regression regularization experiments, and bagging, pasting, AdaBoost, and voting comparisons.
- `requirements.txt` — Python packages needed to run the notebook.

The customer spreadsheet is not stored in this repository. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction), then place the workbook in this repository's root folder using the filename `customer churn data.xlsx`. The notebook reads the `data` sheet locally; no Kaggle credentials or network access are required at run time.

## Run the notebook

1. Use Python 3.11 or newer.
2. From the repository folder, install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Open `E-Commerce Customer Churn Classification.ipynb` in VS Code, select the same Python environment as the notebook kernel, and choose **Run All**.

The notebook uses a fixed random seed and a stratified train/test split. Its preprocessing transformers are fitted within training folds to avoid leakage.