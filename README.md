# Diabetes ML Pipeline

An end-to-end machine-learning project for exploring an imbalanced diabetes dataset and comparing conventional classification with a clustering-assisted workflow. The notebook covers exploratory analysis, preprocessing, resampling, clustering, classification, hyperparameter optimization, and model evaluation.

> This is an educational machine-learning project, not a validated medical diagnostic system.

## Project overview

The workflow includes:

- exploratory data analysis and clinical-feature visualization;
- duplicate and outlier handling;
- categorical encoding and feature engineering;
- class-imbalance handling with under-sampling and hybrid sampling techniques;
- feature scaling and Principal Component Analysis (PCA);
- K-Means, agglomerative clustering, and DBSCAN analysis;
- Logistic Regression, Random Forest, SVM, and XGBoost classification;
- hyperparameter optimization with GridSearchCV, RandomizedSearchCV, and Optuna;
- evaluation using accuracy, precision, recall, F1 score, and confusion matrices;
- comparison of whole-dataset and cluster-based classification.

## Dataset

The repository includes the Kaggle [100,000 Diabetes Clinical Dataset](https://www.kaggle.com/datasets/priyamchoksi/100000-diabetes-clinical-dataset), published by Priyam Choksi for predictive modeling and health-data analysis. The Kaggle dataset is distributed under the [CC0 1.0 public-domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).

- Rows: 100,000
- Columns: 16
- Missing values: 0
- Duplicate rows: 14
- Positive diabetes cases: 8,500 (8.5%)
- Negative diabetes cases: 91,500 (91.5%)
- Target: `diabetes`

Features include age, gender, location, race indicators, hypertension, heart disease, smoking history, BMI, HbA1c, and blood-glucose level. See [`data/README.md`](data/README.md) for the complete schema and integrity information.

## Recorded results

The notebook compares models on the original feature workflow and on clusters derived during the analysis.

| Model | Evaluation | Accuracy | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|
| Logistic Regression | Whole dataset | 0.9353 | 0.3926 | 0.6508 | 0.4897 |
| Random Forest | Whole dataset | 0.9685 | 0.7108 | 0.5731 | 0.6346 |
| SVM | Whole dataset | 0.9424 | 0.4289 | 0.6299 | 0.5103 |
| XGBoost | Whole dataset | 0.9714 | 0.7979 | 0.5360 | 0.6412 |
| Logistic Regression | Cluster-based | 0.9412 | 0.4163 | 0.5800 | 0.4847 |
| Random Forest | Cluster-based | 0.9700 | 0.7458 | 0.5615 | 0.6406 |
| SVM | Cluster-based | 0.9582 | 0.5671 | 0.5197 | 0.5424 |
| XGBoost | Cluster-based | **0.9739** | **0.8654** | 0.5371 | **0.6628** |

Cluster-based XGBoost records the highest F1 score and precision in the saved comparison. Because only 8.5% of records belong to the positive class, F1, recall, and precision are more informative than accuracy alone. The result should be interpreted as an experiment on this dataset rather than evidence of clinical performance.

## Repository structure

```text
.
|-- data/
|   |-- diabetes_dataset.csv
|   `-- README.md
|-- notebooks/
|   `-- diabetes_ml_pipeline.ipynb
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Installation

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/MaralMohajer/diabetes-ml-pipeline.git
cd diabetes-ml-pipeline
python -m venv .venv
pip install -r requirements.txt
```

## Usage

Start Jupyter from the repository root:

```bash
jupyter notebook notebooks/diabetes_ml_pipeline.ipynb
```

The notebook loads the included dataset through the relative path `../data/diabetes_dataset.csv`.

## Limitations

- The dataset is highly imbalanced, so high accuracy can coexist with limited positive-class recall.
- Results are based on a single held-out split rather than external clinical validation.
- Cluster-specific models add methodological complexity and only modestly improve the recorded F1 score over whole-dataset XGBoost.
- Sampling, feature engineering, and model-selection choices should be evaluated through a consolidated scikit-learn pipeline and repeated cross-validation in future work.
- Dataset documentation does not establish that the records represent a clinically validated cohort; the project must not be used for medical decisions.
