# Heart Failure Mortality Prediction – End-to-End Data Science Case Study

## Overview
This project analyzes a structured clinical dataset to identify factors associated with mortality in heart failure patients. The goal is to demonstrate a complete data science workflow, including data preparation, exploratory analysis, supervised and unsupervised modeling, model evaluation, and explainability. Multiple machine learning approaches are compared to assess performance tradeoffs between accuracy, interpretability, and model complexity.

---

## Dataset
- Clinical dataset containing demographic, laboratory, and medical features
- Binary target variable indicating whether a death event occurred
- Includes a follow-up time variable representing time-to-event information

**Key considerations:**
- Moderate class imbalance
- Limited sample size
- Time-to-event dynamics influence model behavior

---

## Methods

### Data Preparation & Exploration
- Data cleaning and feature standardization
- Exploratory Data Analysis (EDA) using statistical summaries and visualizations
- Examination of feature distributions, correlations, and outcome differences

### Supervised Learning
Models evaluated include:
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gradient Boosting
- Bagging
- Multilayer Perceptron (Neural Network)

Performance was evaluated using accuracy, confusion matrices, classification reports, ROC curves, and AUC scores.

### Unsupervised Learning
- K-Means clustering with PCA visualization
- t-SNE projection
- Hierarchical clustering with dendrogram analysis

These methods were used to explore whether natural patient groupings exist independent of outcome labels.

### Model Explainability
- Feature coefficient analysis
- Decision tree structure inspection
- SHAP (SHapley Additive exPlanations) for model-agnostic interpretability

---

## Key Results
- Logistic regression achieved the strongest overall performance (Accuracy: 0.80, AUC: 0.82)
- More complex models did not provide meaningful performance improvements
- Follow-up time, serum creatinine, and ejection fraction consistently emerged as the most influential predictors
- Unsupervised learning methods did not reveal clearly separable patient clusters
- Explainability techniques confirmed consistency across linear, tree-based, and SHAP analyses

---

## Takeaways
- Model effectiveness depends more on data characteristics than algorithmic complexity
- Interpretability is critical in healthcare-related prediction tasks
- Accuracy alone is insufficient when evaluating clinical risk models
- Time-to-event variables require careful interpretation and modeling choices

---

## Tools & Technologies
- Python
- pandas, NumPy
- matplotlib, seaborn
- scikit-learn
- SHAP
- Jupyter Notebook

---

## Limitations & Future Work
- Small dataset size limits generalization
- Class imbalance affects recall for high-risk patients
- Follow-up time dominates predictions due to time-to-event structure

Future work could include survival analysis techniques, cost-sensitive evaluation metrics, additional feature engineering, and validation on larger, more diverse datasets.

---

## How to Run
1. Clone the repository
2. Install required dependencies
3. Open and run `analysis.ipynb` in Jupyter Notebook
