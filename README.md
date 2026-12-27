# 100 Days of ML

A collection of hands-on Jupyter notebooks and datasets covering machine learning data preprocessing, exploratory data analysis (EDA), missing value imputation, and outlier handling.

## Contents

### 1. Web Scraping & Data Collection
- `webScrapping.ipynb` — Web scraping workflow (saved output in `ambitionBox_company.pkl`)

### 2. Exploratory Data Analysis (EDA)
- `univariet-analysis.ipynb` — Univariate analysis
- `multiveriate-analysis.ipynb` — Multivariate analysis
- `pandas(sweetviz)-profiling.ipynb` — Automated EDA profiling with Sweetviz (`report.html`)

### 3. Feature Scaling & Transformation
- `day24_Standardization.ipynb` — Feature standardization
- `day24-ColumnTransformer.ipynb` — Preprocessing pipelines with `ColumnTransformer`

### 4. Handling Missing Data
- `35_missingData_removeValue.ipynb` — Complete Case Analysis (removing missing values)
- `36_missingData_univariate.ipynb` — Univariate imputation (mean / median)
- `36_missingData_ArbitariValueImputation.ipynb` — Arbitrary value imputation
- `37_missing-category-imputation.ipynb` — Missing category imputation
- `37_missingData_categorical_frequent_imputatio.ipynb` — Most frequent categorical imputation
- `38_missingData_random_imputation.ipynb` — Random sample imputation
- `38_missingData_missing-indicator.ipynb` — Missing indicator technique
- `39_missingData_KNN_Imputer.ipynb` — Multivariate imputation using `KNNImputer`
- `40_missingData_mice.ipynb` — Multivariate Imputation by Chained Equations (MICE / `IterativeImputer`)

### 5. Outlier Detection & Treatment
- `41_outlier_introduction.ipynb` — Introduction to outliers
- `42_Outler_treamming_and_zScore.ipynb` — Z-score method and trimming
- `43_outlier_IQR.ipynb` — Interquartile Range (IQR) method
- `44_outlier_persentile.ipynb` — Percentile-based outlier handling (winsorization / capping)

## Datasets (`data/`)

Includes practice CSV datasets used across the notebooks:
- `50_Startups.csv`
- `Social_Network_Ads.csv`
- `Titanic-Dataset.csv`
- `covid_toy.csv`
- `data_science_job.csv`
- `placement.csv`
- `titanic_toy.csv`
- `train.csv`
- `train_titanic.csv`
- `weight-height.csv`

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/PrashikGondane/100-days-of-ml.git
   cd "100 days of ml"
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv env
   # Windows (PowerShell)
   .\env\Scripts\Activate.ps1
   # macOS / Linux
   source env/bin/activate
   ```

3. Install the required libraries (such as `jupyter`, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `sweetviz`) and launch Jupyter:
   ```bash
   jupyter notebook
   ```
