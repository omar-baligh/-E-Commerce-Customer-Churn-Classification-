# E-Commerce Customer Churn Classification

Advanced Machine Learning (AIE322) project: a leakage-free binary classification workflow for predicting customer churn.

## Project contents

- `E-Commerce Customer Churn Classification.ipynb` — executed notebook with data cleaning, exploratory analysis, preprocessing pipelines, bias–variance and logistic-regression regularization experiments, and bagging, pasting, AdaBoost, and voting comparisons.
- `customer churn data.xlsx` — the workbook used by the notebook.
- `requirements.txt` — Python packages needed to run the notebook.

## Dataset source and license

The assignment references Ankit Verma's [E-Commerce Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction). The Kaggle dataset page lists the **CC BY-NC-SA 4.0** license. The supplied workbook is included here for educational use. When sharing the dataset, retain attribution and this license, indicate any changes, and follow its non-commercial and share-alike terms. This notice applies to the dataset; it does not assign a license to the notebook code.

The notebook reads the `data` sheet from the workbook in the repository root. No Kaggle credentials or network access are required at run time.

## Run the notebook

1. Use Python 3.11 or newer.
2. From the repository folder, install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Open `E-Commerce Customer Churn Classification.ipynb` in VS Code, select the same Python environment as the notebook kernel, and choose **Run All**.

The notebook uses a fixed random seed and a stratified train/test split. Its preprocessing transformers are fitted within training folds to avoid leakage.