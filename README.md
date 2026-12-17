# K-Nearest-Neighbor--KNN-
# 🍎 Fruit Classification Using K-Nearest Neighbors (KNN)

## 📌 Project Overview

This project uses the **K-Nearest Neighbors (KNN)** machine learning algorithm to classify fruits into two categories: Apple and Orange.

The model predicts the fruit category based on two important features:
- Weight (grams)
- Size (centimeters)

The main objective is to understand how a supervised machine learning classification algorithm works using real-world fruit classification data.

## 🎯 Problem Statement

A fruit shop wants to automatically classify fruits based on their weight and size.

This project builds a KNN classification model that learns from existing fruit records and predicts whether a new fruit is an Apple or an Orange.

## 📊 Dataset Information

The dataset contains 100 fruit records.

| Feature | Description |
|---|---|
| Weight_g | Weight of the fruit in grams |
| Size_cm | Size of the fruit in centimeters |
| Fruit | Target category (Apple / Orange) |

- Total Records: 100
- Input Features: 2
- Target Variable: Fruit
- Classification Types: Apple and Orange

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load and explore the dataset.
3. Perform data cleaning and preprocessing.
4. Check missing values and duplicate records.
5. Analyze fruit categories.
6. Visualize the dataset.
7. Separate input features and target variable.
8. Split data into training and testing sets.
9. Apply StandardScaler for feature scaling.
10. Build the KNN classification model.
11. Train the model using training data.
12. Predict fruit categories.
13. Evaluate model performance.
14. Generate a confusion matrix.
15. Predict the category of a new fruit.

## 🤖 Machine Learning Algorithm

**K-Nearest Neighbors (KNN)**

KNN is a supervised machine learning algorithm used for classification and regression.

It classifies a new data point by finding the nearest data points and selecting the majority class among its neighbors.

In this project:
- Algorithm: K-Nearest
