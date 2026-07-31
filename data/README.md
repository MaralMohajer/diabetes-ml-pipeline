# Diabetes dataset

`diabetes_dataset.csv` contains 100,000 tabular records for diabetes-related analysis and binary classification.

## Source and license

- Source: [100,000 Diabetes Clinical Dataset on Kaggle](https://www.kaggle.com/datasets/priyamchoksi/100000-diabetes-clinical-dataset)
- Publisher: Priyam Choksi
- License: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Schema

| Column | Description |
|---|---|
| `year` | Record year |
| `gender` | Reported gender category |
| `age` | Age in years |
| `location` | US state or location category |
| `race:AfricanAmerican` | African-American race indicator |
| `race:Asian` | Asian race indicator |
| `race:Caucasian` | Caucasian race indicator |
| `race:Hispanic` | Hispanic race indicator |
| `race:Other` | Other race indicator |
| `hypertension` | Hypertension indicator |
| `heart_disease` | Heart-disease indicator |
| `smoking_history` | Smoking-history category |
| `bmi` | Body mass index |
| `hbA1c_level` | HbA1c measurement |
| `blood_glucose_level` | Blood-glucose measurement |
| `diabetes` | Binary prediction target |

## Integrity summary

- Shape: 100,000 rows × 16 columns
- Missing values: 0
- Duplicate rows before preprocessing: 14
- Positive class: 8,500 records (8.5%)
- Negative class: 91,500 records (91.5%)
- Years represented: 2015, 2016, 2018, 2019, 2020, 2021, and 2022
- SHA-256: `2797de9377339a814ae5a748154c5035d4db5560415f62ffe4133e794e719594`

This dataset contains no direct identifiers such as names, email addresses, phone numbers, or patient IDs. It is still intended for educational analysis and must not be treated as a clinically validated diagnostic dataset.
