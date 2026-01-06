# German Credit Risk Analysis & Prediction 

#### Project Overview

This project focuses on predicting customer credit risk using the German Credit dataset. The objective is to classify customers as Good Credit or Bad Credit based on financial, demographic, and behavioral attributes. The project covers the complete machine learning lifecycle, including data analysis, preprocessing, model comparison, dimensionality reduction, and end-to-end deployment using a Tkinter-based desktop application.

#### Dataset Description

The German Credit dataset contains customer information such as:

Personal and demographic details

Credit history

Loan purpose and duration

Employment and financial status

Target Variable:

Credit Risk

Good Credit

Bad Credit

#### Exploratory Data Analysis (EDA)

EDA was conducted to understand patterns and relationships within the data:

Distribution analysis of numerical features

Credit risk comparison across customer attributes

Correlation analysis between features

Visualization of important trends affecting creditworthiness

These insights helped identify influential variables affecting credit risk classification.

#### Data Preprocessing

The following preprocessing steps were applied:

Encoding of categorical variables

Feature scaling using StandardScaler

Dimensionality reduction using Principal Component Analysis (PCA)

Train-test split to evaluate model generalization

PCA was applied to reduce feature dimensionality while retaining important variance in the data.

#### Machine Learning Models

Multiple classification models were trained and evaluated:

Logistic Regression

Support Vector Machine (SVM)

Decision Tree Classifier

Random Forest Classifier

Models were compared using standard classification metrics, and the best-performing model was selected for deployment.

#### Model Evaluation

Model performance was evaluated using:

Accuracy score

Confusion matrix

Classification report

The selected model demonstrated stable performance on the test data and was suitable for deployment.

#### Model Deployment (Tkinter)

The finalized model was deployed as a Tkinter-based desktop application that:

Accepts user inputs for customer attributes

Applies the same preprocessing pipeline used during training

Generates real-time credit risk predictions

This demonstrates an end-to-end machine learning deployment workflow.

### Important Observation (Model Behavior in Deployment)

During deployment testing, it was observed that the Tkinter application predicts “Good Credit” more frequently than “Bad Credit”, even when valid inputs are provided and no runtime or preprocessing errors are present.

#### Explanation:

The German Credit dataset is class-imbalanced, with a higher proportion of good credit cases

This causes models to be biased toward the majority class

PCA reduces dimensionality but does not address class imbalance

As a result, predictions may favor good credit outcomes in real-time deployment

##### This is a known and realistic challenge in credit risk modeling, not a coding or deployment error.

#### Tech Stack

Language: Python

Libraries:

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Tkinter
