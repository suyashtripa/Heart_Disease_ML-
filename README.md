# Heart Disease Prediction Project

This project focuses on predicting heart disease using machine learning techniques. The goal is to build and evaluate various classification models to identify individuals at risk of heart disease based on several health parameters.

## Dataset
The project utilizes a publicly available dataset containing various attributes such as Age, Sex, Chest Pain Type, Resting Blood Pressure, Cholesterol, Fasting Blood Sugar, Resting Electrocardiographic results, Maximum Heart Rate, Exercise Induced Angina, Oldpeak, and ST Slope, along with the target variable `HeartDisease` (0 for no disease, 1 for disease).

## Methodology
1.  **Data Loading and Initial Exploration**: The dataset is loaded using pandas, and initial checks like `df.head()`, `df.info()`, `df.describe()`, and null/duplicate value checks are performed.
2.  **Data Preprocessing**: 
    *   Handling of zero values in 'Cholesterol' and 'RestingBP' by replacing them with the mean of non-zero values.
    *   Categorical features are converted into numerical format using one-hot encoding (`pd.get_dummies`).
    *   Numerical features are scaled using `StandardScaler` to ensure all features contribute equally to the model training.
3.  **Model Training and Evaluation**: 
    *   The preprocessed data is split into training and testing sets.
    *   Several machine learning models are trained and evaluated:
        *   Logistic Regression
        *   K-Nearest Neighbors Classifier (`KNeighborsClassifier`)
        *   Support Vector Classifier (`SVC`)
        *   Decision Tree Classifier
        *   Gaussian Naive Bayes
        *   Random Forest Classifier
    *   Models are evaluated based on their accuracy and F1-score on the test set.

## Outcome
The project provides a comparative analysis of different classification algorithms for heart disease prediction, highlighting their performance metrics.
