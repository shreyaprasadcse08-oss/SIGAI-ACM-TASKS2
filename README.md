SIGAI M01 – Machine Failure Prediction

1. Project Overview

In manufacturing industries, unexpected machine failures can interrupt production, increase maintenance costs, and cause delays.

Traditional maintenance approaches often involve repairing machines after they break down or maintaining them at fixed time intervals. These approaches can be inefficient.

This project explores **Predictive Maintenance**, an approach that uses machine learning to identify patterns in machine operating conditions and predict potential machine failures.

Using the AI4I 2020 Predictive Maintenance Dataset, this project develops classification models to predict machine failure based on operational measurements.

2. Problem Statement

The objective is to build a machine learning model that predicts whether a machine will experience a failure.

This is a binary classification problem:

- `0` – Machine does not fail.
- `1` – Machine failure occurs.

The goal is not only to achieve high accuracy but also to identify failing machines effectively, since missing a potential failure can be costly in an industrial environment.

 3. Dataset Description

Dataset: AI4I 2020 Predictive Maintenance Dataset

The dataset contains 10,000 records and 14 columns describing machine operating conditions and failure information.

Important measurements include:

- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear
- Machine type

 Target Variable

The target variable is `Machine failure`.

- 0 – No machine failure
- 1 – Machine failure

 Class Distribution

- Non-failure cases: 9,661
- Failure cases: 339

The dataset is imbalanced because failure cases are significantly fewer than non-failure cases.

This makes accuracy alone an insufficient evaluation metric. A model could achieve high accuracy while failing to identify actual machine failures.

4. Project Workflow

The project follows these major steps:

1. Data Loading: Loaded the dataset using Pandas.
2. Data Inspection: Examined dataset dimensions, column names, data types, missing values, and duplicate records.
3. Data Cleaning: Checked data quality and identified columns that should not be used as predictors.
4. Exploratory Data Analysis: Used visualisations to compare failed and non-failed machines.
5. Feature Engineering: Created additional features from existing machine measurements.
6. Data Preprocessing: Applied numerical scaling and categorical encoding using a Scikit-learn Pipeline.
7. Model Training: Trained Logistic Regression and Random Forest classifiers.
8. Model Tuning: Used hyperparameter tuning to improve model performance.
9. Model Evaluation: Compared models using multiple evaluation metrics.
10.Prediction: Demonstrated predictions on new machine data.

5. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset, identify patterns, and compare operating conditions between failed and non-failed machines.

Visualisations were created using Matplotlib and Seaborn.

 Key Findings

1. The dataset contains significantly fewer failure cases than non-failure cases, showing class imbalance.
2. Some operating measurements show differences between failed and non-failed machines, but their distributions also overlap. Therefore, individual features may not be sufficient to predict failures reliably.
3. Machine failure involves multiple operating conditions, making the combination of different features important for prediction.

These observations motivated feature engineering and the use of classification models.

 6. Feature Engineering

Feature engineering was performed to create additional information from existing machine measurements.

The following features were created:

1. Temperature Difference: Difference between process temperature and air temperature.
2. Torque-Speed Product: Product of torque and rotational speed.
3. Temperature Ratio: Ratio between process temperature and air temperature.

These features were introduced to capture additional relationships between machine operating conditions.

Their usefulness was evaluated by comparing model performance with the original and engineered features.

 7. Data Preprocessing

Data preprocessing was implemented using Scikit-learn's `ColumnTransformer` and `Pipeline`.

The preprocessing included:

- StandardScaler for numerical features.
- OneHotEncoder for the categorical machine type feature.
- Separate handling of training, validation, and test data.

The pipeline ensures that preprocessing transformations are learned from training data rather than the test set, helping prevent data leakage.

Identifier columns and failure-mode indicators were excluded from model predictors to avoid using information that could lead to leakage.

 8. Handling Class Imbalance

Since the dataset contains far fewer failure cases than non-failure cases, class imbalance was considered during model training.

Class weighting was used to give greater importance to the minority failure class.

Precision, recall, F1-score, and PR-AUC were also considered instead of relying only on accuracy.

 9. Models Used

Two classification algorithms were explored:

Logistic Regression

Logistic Regression was used as a baseline classification model. It estimates the probability of a machine failure based on the input features.

Random Forest Classifier

Random Forest combines multiple decision trees to make predictions. It can capture complex relationships between machine operating measurements.

Hyperparameter tuning was performed to improve model performance.

 10. Model Evaluation and Comparison

The models were evaluated using:

- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC

 Model Comparison

Random Forest performed better overall in the model comparison, achieving stronger precision, F1-score, ROC-AUC, and PR-AUC.

Logistic Regression achieved higher recall at the default classification threshold, but generated more false positives.

Random Forest was selected as the final model based on its overall validation performance.

 Final Model Evaluation

The final Random Forest model used a decision threshold selected using validation data to improve failure detection.

Final test results:

| Metric | Score |
|---|---:|
| Accuracy | 0.9615 |
| Precision | 0.4651 |
| Recall | 0.8824 |
| F1-score | 0.6091 |
| ROC-AUC | 0.9757 |
| PR-AUC | 0.8268 |

 Confusion Matrix

```text
[[1863   69]
 [   8   60]]
```

The model correctly identified 60 out of 68 actual failure cases while missing 8 failures. It also produced 69 false alarms.

This demonstrates the trade-off between detecting more failures and generating false positive predictions.

 11. Conclusion

This project demonstrates how machine learning can be applied to predictive maintenance.

The analysis involved data inspection, exploratory analysis, feature engineering, preprocessing, model training, hyperparameter tuning, and evaluation.

Random Forest was selected as the final model because of its overall performance. The decision threshold was adjusted using validation data to improve failure detection.

The project highlights the importance of handling imbalanced datasets and evaluating models using multiple metrics, particularly when missing a failure can have significant consequences.

12. Limitations and Future Improvements

- The dataset is a simulated predictive maintenance dataset and may not represent every real-world industrial environment.
- False positive predictions may result in unnecessary maintenance checks.
- Further models and feature engineering techniques could be explored.
- The model could be tested on real industrial machine data to assess its practical performance.

 13. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

 14. How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Place `ai4i2020.csv` in the same folder as the notebook.
4. Open the notebook using Jupyter Notebook or JupyterLab.
5. Restart the kernel and run all cells from beginning to end.

