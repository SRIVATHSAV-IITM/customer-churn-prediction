# Customer Churn Prediction

This repository contains a telecom customer churn analysis and prediction workflow. The project uses the Telco Customer Churn dataset to explore customer behavior, prepare features, train classification models, and compare model performance.

## Project Structure

```text
.
|-- data.csv
|-- Scripts/
|   |-- Customer churn prediction.ipynb
|   |-- data.csv
|-- output/
|   |-- model comparison charts and exploratory plots
|-- icons/
|   |-- project/social icons
|-- requirements.txt
```

## Dataset

The dataset contains 7,043 telecom customers with 21 columns, including demographics, account information, subscribed services, billing details, and the target column `Churn`.

Target distribution:

| Churn | Count |
| --- | ---: |
| No | 5,174 |
| Yes | 1,869 |

## Models Used

The notebook compares several classification algorithms, including:

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Gaussian Naive Bayes
- AdaBoost
- Gradient Boosting
- XGBoost
- CatBoost
- Voting Classifier

## Setup

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Then open:

```text
Scripts/Customer churn prediction.ipynb
```

## Notes

- The notebook reads `data.csv`; a copy is included at the repository root and inside `Scripts/` for convenience.
- Generated charts and model evaluation images are stored in the `output/` folder.
- The notebook includes exploratory data analysis, feature preprocessing, model training, evaluation metrics, ROC/AUC comparisons, and confusion matrix outputs.
