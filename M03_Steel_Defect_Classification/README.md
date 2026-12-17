# Steel Plate Defect Classification

## Project Overview
This project focuses on classifying steel plate defects using Machine Learning techniques. The objective is to identify seven different types of defects based on numerical features.

## Dataset
- Total records: 1,941
- Input features: 27
- Target variable: Defect_Type
- Defect categories:
  - Bumps
  - Dirtiness
  - K_Scatch
  - Other_Faults
  - Pastry
  - Stains
  - Z_Scratch

## Exploratory Data Analysis
Five visualizations were created to understand:
- Distribution of defect categories
- Distribution of numerical features
- Correlation between features
- Pixels area across defect categories
- Steel plate thickness across defect categories

## Machine Learning Models
The following classification algorithms were implemented:
1. Decision Tree Classifier
2. Random Forest Classifier

Hyperparameter experiments were conducted to compare model performance and select the best configuration.

## Final Model Performance
The selected Random Forest model achieved:
- Test Accuracy: 79.45%
- Test Macro F1-score: 0.83

## Feature Importance
The most important features included:
- Length_of_Conveyer
- LogOfAreas
- Pixels_Areas
- Sum_of_Luminosity
- Orientation_Index

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Conclusion
Random Forest was selected based on its validation performance and achieved a test accuracy of approximately 79.45%. The project demonstrates exploratory data analysis, classification modelling, hyperparameter tuning and feature importance analysis.
