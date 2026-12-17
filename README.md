# Decision-trees-and-random-forest
project
Decision Trees and Random Forests

Overview

This project focuses on implementing and evaluating tree-based machine learning algorithms using Python and Scikit-learn. The Heart Disease dataset is used to perform classification and analyze model performance.

Objective

- Train and visualize a Decision Tree Classifier.
- Analyze overfitting and control tree depth.
- Train a Random Forest Classifier and compare accuracy.
- Identify important features using feature importance.
- Evaluate models using cross-validation.

Dataset

- Name: Heart Disease Dataset
- Source: "Kaggle – Heart Disease Dataset" (https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- Records: 1,025 rows before duplicate removal.
- Features: 13 input features and 1 target column.

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- KaggleHub

Algorithms Implemented

1. Decision Tree Classifier
2. Random Forest Classifier

Model Evaluation Results

Model| Test Accuracy| Cross-Validation Accuracy
Decision Tree| 98.54%| 100.00%
Random Forest| 100.00%| 99.61%

Overfitting Analysis

The original Decision Tree achieved 100% training accuracy and 98.54% testing accuracy.

After limiting the maximum tree depth to 3:

- Training Accuracy: 84.51%
- Testing Accuracy: 85.37%

This demonstrates how controlling tree depth reduces model complexity.

Project Files

- "Task_5_Decision_Trees_Random_Forests.ipynb" – Complete implementation and evaluation.
- "heart_disease_cleaned.csv" – Cleaned dataset used for the analysis.

Conclusion

Both Decision Tree and Random Forest classifiers achieved high accuracy on the Heart Disease dataset. Random Forest achieved the highest test accuracy, while Decision Tree achieved the highest average cross-validation accuracy.

This project demonstrates decision tree visualization, overfitting control, feature importance analysis, and cross-validation.

---

Task: 5 – Decision Trees and Random Forests
Domain: Artificial Intelligence and Machine Learning Internship
