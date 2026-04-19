# 🫀 Heart Attack Risk Prediction

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Machine Learning Project for Predicting Heart Attack Risk Based on Clinical Metrics**

[Dataset](#-dataset) • [Key Findings](#-inspiration--key-findings) • [Modeling Approach](#-modeling-approach) • [Results](#-model-performance)

</div>

---

## 📖 About The Project

This project aims to build classification machine learning models to predict the risk of a heart attack (`num` variable) based on patient health metrics. By utilizing algorithms such as **Random Forest** and **Logistic Regression**, this project compares model performances trained on all available features versus the top 5 highly correlated features. 

### 🎯 Key Objectives

- 🔍 Perform comprehensive Exploratory Data Analysis (EDA) using manual visualizations and `ydata_profiling`.
- 🧹 Execute data preprocessing, including handling massive missing values and duplicate rows.
- ⚖️ Address class imbalance using **SMOTE** integrated properly within scikit-learn Pipelines to avoid data leakage.
- 🤖 Build, train, and compare **Random Forest** and **Logistic Regression** classifiers.
- 🎯 Fine-tune models using a Coarse-to-Fine Search strategy (RandomizedSearchCV → GridSearchCV).
- 📈 Evaluate models using comprehensive metrics: F1-Score, ROC-AUC, Confusion Matrix, and Learning Curves.

---

## 💡 Inspiration & Key Findings

### ❓ Can we predict heart attack risk using standard clinical metrics?

**✅ YES!** Our machine learning models successfully classify the diagnosis with strong and robust performance:

- **Logistic Regression (Tuned)** proved to be highly robust despite its linear nature. With proper scaling (`RobustScaler`) and oversampling (`SMOTE`), it maintained a stable Precision-Recall balance.
- **Random Forest (Tuned)** demonstrated excellent class separation capabilities, reflected in its dominant ROC-AUC scores.
- **Minimizing False Negatives** was prioritized due to the medical context (failing to identify a sick patient is fatal). Using `class_weight='balanced'` and `SMOTE` successfully mitigated this risk.

### ❓ Top 5 Features vs All Features?
Models trained on only the **Top 5 features** achieved F1-Score and ROC-AUC metrics that are highly competitive with models utilizing all features. This highlights the potential for computationally lighter models that are easier for medical practitioners to interpret without sacrificing much accuracy.

### ❓ Which features significantly affect the prediction?

Based on **Feature Importance / Coefficient Analysis**, the top indicators are:
1. 🥇 **Chest Pain Type (`cp`)**
2. 🥈 **Maximum Heart Rate Achieved (`thalach`)**
3. 🥉 **ST Depression Induced by Exercise (`oldpeak`)**

---

## 📊 Dataset

The dataset is sourced from Kaggle:

🔗 **[Heart Attack Prediction Dataset](https://www.kaggle.com/datasets/imnikhilanand/heart-attack-prediction)**

### General Description:
The dataset contains medical records with 14 clinical attributes:
- `age`, `sex`, `cp` (chest pain type), `trestbps` (resting blood pressure), `chol` (cholesterol), `fbs` (fasting blood sugar), `restecg` (resting ECG), `thalach` (max heart rate), `exang` (exercise induced angina), `oldpeak`, `slope`, `ca`, `thal`.

*Note: Features with >50% missing values (`ca`, `thal`, `slope`) were systematically dropped to prevent statistical bias.*

---

## 🚀 Modeling Approach

### Pipeline Architecture
To prevent **Data Leakage** during cross-validation, models were constructed using `imblearn.pipeline.Pipeline`:
1. **Scaler**: `RobustScaler` (specifically for Logistic Regression to handle outliers).
2. **Oversampling**: `SMOTE` (Synthetic Minority Over-sampling Technique) to address class imbalance.
3. **Classifier**: `RandomForestClassifier` or `LogisticRegression`.

### Hyperparameter Tuning
A Coarse-to-Fine search method was utilized:
- **Phase 1**: `RandomizedSearchCV` to narrow down the viable hyperparameter space.
- **Phase 2**: `GridSearchCV` to pinpoint the optimal parameters (e.g., estimating exact `C` and `max_iter` for LR, and `max_depth` for RF).

---

## 📈 Model Performance

### Post-Tuning Highlights

| Model | Feature Set | Key Strengths |
|---|---|---|
| **Random Forest** | Top 5 Features | Fast, competitive AUC, highly interpretable |
| **Random Forest** | All Features | Best overall AUC, captures complex non-linear patterns |
| **Logistic Regression** | Top 5 Features | Extremely stable learning curve, robust metrics |
| **Logistic Regression** | All Features | Best feature coefficient interpretability |

*(Detailed metrics including exact F1-Scores and AUCs can be viewed generated at the end of the Jupyter Notebook execution).*

### 🧪 Evaluation Details
- **Learning Curves**: Verified that RF avoided severe overfitting post-tuning (via depth limitations), while LR maintained tight training-validation convergence.
- **Confusion Matrix**: Focused heavily on Class 1 (Heart Attack) Recall to minimize fatal False Negatives.

---

## 👤 Author

**Bagus Rahmadani**

- Task: Async 4 - Applied Machine Learning
- Program: Celerates CAMP 4 Data Science & Generative AI
- GitHub: [@Bagus2510](https://github.com/Bagus2510)
- LinkedIn: [bagusrahmadani](https://www.linkedin.com/in/bagusrahmadani/)
- Portfolio Website: [bagusrahmadani.vercel.app](https://bagusrahmadani.vercel.app/)
- Email: bagusrajin465@gmail.com

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you learn or inspired your own work!