# CM2604 – Machine Learning Coursework

A machine learning project that explores customer churn in the telecommunications industry and compares three classification models: **K-Nearest Neighbours (KNN), Logistic Regression, and Random Forest**.

The project uses the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and evaluates the models using classification metrics.

## Project Structure

```text
CM2604-Machine-Learning-Coursework/
├── dataset/
├── notebooks/
│   ├── 01_EDA.ipynb
│   └── 02_Model_Training_Evaluation.ipynb
├── results/
└── README.md
```

The dataset and generated results are stored in Google Drive and are not included in the GitHub repository.

## Requirements

- Google account
- Kaggle account
- Internet connection

The notebooks use **Google Colab** to run Python code and **Google Drive** to access the dataset and store project outputs.

## Setup

### 1. Download the dataset

1. Open the [Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
2. Sign in to Kaggle and download the dataset.
3. Extract the ZIP file and locate `WA_Fn-UseC_-Telco-Customer-Churn.csv`.

### 2. Upload the dataset to Google Drive

Upload the CSV file into the `dataset` folder:

```text
CM2604_Machine_Learning_Coursework/
└── dataset/
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

### 3. Open and run the notebooks

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Open notebook → GitHub**.
3. Enter this repository URL:  
   `https://github.com/AravindaIIT/CM2604-Machine-Learning-Coursework`
4. Open the required notebook from the `notebooks` folder.
5. Run the notebook cells in order.

The notebooks connect to Google Drive. When prompted, authorise access and make sure the dataset path in the notebook matches the location where you uploaded the CSV file.

## Notebooks

| Notebook | Description |
|---|---|
| `01_EDA.ipynb` | Explores the dataset and examines patterns associated with customer churn. |
| `02_Model_Training_Evaluation.ipynb` | Preprocesses the data, trains and tunes the classification models, and compares their performance. |

## Models

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

## Repository

[CM2604 – Machine Learning Coursework](https://github.com/AravindaIIT/CM2604-Machine-Learning-Coursework)
