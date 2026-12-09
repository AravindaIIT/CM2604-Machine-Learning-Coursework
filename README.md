# CM2604 – Machine Learning Coursework

## 1. Project Overview

This project uses machine learning to predict whether a customer will leave a telecommunications service.

The project uses three classification algorithms for that:

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

The aim is to explore customer information, identify patterns related to customer churn and build machine learning models to predict customer behaviour.

## 2. Requirements

Before starting, make sure you have:

1. A Google account.
2. A GitHub account.
3. A Kaggle account.

The following tools are used:

- **Google Colab** – To write and run Python code.
- **Google Drive** – To store the dataset and notebooks.
- **GitHub** – To manage and store project files.

## 3. Download the Dataset

This project uses the Telco Customer Churn dataset.

Follow these steps:

1. Open the [Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
2. Sign in to Kaggle account.
3. Click the **Download** button.
4. Extract the downloaded ZIP file.
5. Find the following CSV file:

   `WA_Fn-UseC_-Telco-Customer-Churn.csv`

6. Keep this file ready for the next step.

## 4. Upload the Dataset to Google Drive

1. Open [Google Drive](https://drive.google.com/).
2. Open the project folder.
3. Open the `CM2604_Machine_Learning_Coursework` folder.
4. Open the `dataset` folder.
5. Upload `WA_Fn-UseC_-Telco-Customer-Churn.csv`.

Your folder should look like this:

```text
CM2604_Machine_Learning_Coursework/
└── dataset/
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

**Important:** The dataset is not included in this GitHub repository. It must be downloaded separately from Kaggle.

## 5. Running the Project

The project notebooks are developed using Google Colab.

1. Open [Google Colab](https://colab.research.google.com/).
2. Open the required notebook from Google Drive or upload it from GitHub.
3. Connect Google Drive when requested.
4. Make sure the dataset file path in the notebook matches your Google Drive folder.
5. Run the notebook cells from top to bottom.

The following code is used to connect Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Example dataset loading code:

```python
import pandas as pd

file_path = "/content/drive/MyDrive/Colab Notebooks/CM2604_Machine_Learning_Coursework/dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv"

df = pd.read_csv(file_path)

display(df.head())
```

**Note:** If your Google Drive folder is in a different location, update `file_path` to match your own folder structure.

## 6. Project Structure

```text
CM2604-Machine-Learning-Coursework/
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   └── 02_Model_Training_Evaluation.ipynb
│
├── dataset/
│
├── results/
│
├── report/
│
└── README.md
```

- `notebooks/` – Contains the Python notebooks.
- `dataset/` – Stores the downloaded dataset locally.
- `results/` – Stores graphs, visualisations and model results.
- `report/` – Stores the coursework report.
- `README.md

## 7. Current Project Progress

The project is currently in the Exploratory Data Analysis (EDA) stage.

### 7.1 Dataset Inspection

The initial dataset inspection includes:

- Loading the dataset using Pandas.
- Checking the number of rows and columns.
- Inspecting column names and data types.
- Checking for missing values.
- Checking for duplicate records.
- Examining the customer churn distribution.

### 7.2 Univariate Analysis

Univariate analysis is used to understand individual variables.

The following analyses have been prepared:

- Categorical variable distributions.
- Numerical variable distributions.
- Histograms to examine numerical data.
- Boxplots to identify data spread and potential outliers.

### 7.3 Bivariate Analysis

Bivariate analysis is used to investigate relationships between variables and customer churn.

The following comparisons have been prepared:

- Categorical variables compared with customer churn.
- Numerical variables compared with customer churn.
- Boxplots comparing customer tenure, monthly charges and total charges between customers who stayed and customers who left.

### 7.4 Remaining EDA Tasks

The following tasks are still planned:

- Correlation analysis using a correlation matrix and heatmap.
- Interpretation of important EDA findings.
- Data cleaning and preparation for machine learning.

### 7.5 Machine Learning Implementation

After completing EDA, the project will move to machine learning implementation.

The planned models are:

1. K-Nearest Neighbours (KNN).
2. Logistic Regression.
3. Random Forest.

The models will be trained, evaluated and compared using suitable classification evaluation metrics and hyperparameter tuning.

### 7.6 Final Coursework Report

The final report will include:

- Dataset exploration and preparation.
- Machine learning methodology.
- Model implementation.
- Evaluation and comparison of results.
- AI ethics considerations.
- Limitations and future enhancements.

## 8. Technologies and Libraries

The project uses:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 9. GitHub Repository

The source code and project files are maintained in the following GitHub repository:

[CM2604 – Machine Learning Coursework](https://github.com/AravindaIIT/CM2604-Machine-Learning-Coursework)
