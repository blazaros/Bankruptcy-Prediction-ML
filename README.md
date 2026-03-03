# Corporate Bankruptcy Prediction using Machine Learning

## Project Overview
This project focuses on identifying companies at risk of declaring bankruptcy using various financial and activity indicators. It was developed as part of a Machine Learning academic course and aims to evaluate the performance of multiple classification algorithms on a highly imbalanced dataset.

## Business Objectives & Constraints
The primary goal is not just high overall accuracy, but minimizing credit risk. The system was evaluated against strict business constraints:
* **Recall (Bankrupt Companies):** Must correctly identify at least 60% of the companies that will go bankrupt.
* **Specificity (Healthy Companies):** Must correctly identify at least 70% of the companies that will remain healthy.

## Methodology
1. **Data Preprocessing:** Handled missing values (NaNs) and applied Min-Max scaling to normalize features into the [0, 1] range.
2. **Imbalanced Data Handling:** Addressed the class imbalance by undersampling the healthy companies to achieve a strict 3:1 ratio (Healthy to Bankrupt) in the training set.
3. **Validation:** Used Stratified 4-Fold Cross-Validation to ensure robust model evaluation.
4. **Modeling:** Trained and evaluated 8 different classification models:
   * Linear Discriminant Analysis (LDA)
   * Logistic Regression
   * Decision Trees
   * Random Forests
   * k-Nearest Neighbors (k-NN)
   * Naïve Bayes
   * Support Vector Machines (SVM)
   * Grade Boosting (GB)

## Technologies Used
* **Python**
* **Pandas** (Data manipulation and export to CSV/Excel)
* **Scikit-Learn** (Machine Learning models, Cross-Validation, Metrics)
* **Matplotlib / Seaborn** (Data visualization and Confusion Matrices)

## Repository Structure
* `docs/`: Contains the official project report and the initial assignment description.
* `src/`: Contains the main Python scripts (`classification_problems.py` and `Visualisations.py`).
* `results/`: Contains the generated CSV/Excel files detailing Accuracy, Precision, Recall, F1 Score, and ROC-AUC for each model.