# 🩺 Comparative Experimental Study of Machine Learning Algorithms for Diabetes Classification

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Study_Type-Experimental_Research_Practice-amber)]()
[![Affiliation](https://img.shields.io/badge/Affiliation-Cairo_University-1e3a8a)]()

> **⚠️ Methodological & Clinical Disclaimer:**  
> This repository documents a **controlled experimental research exercise** conducted for academic practice. It evaluates three classical supervised learning algorithms on a specific 394-record processed working file (`proc_pima_2_withheader.csv`). The reported findings **do not represent a clinically validated diagnostic system** and should not be used for medical decision-making.

---

## 📌 Overview

Diabetes mellitus is a chronic metabolic disorder where early pattern identification in clinical measurements plays a critical role in medical data analysis. This study conducts a reproducible comparative evaluation of three foundational machine learning classifiers:
1. **Logistic Regression** (Probabilistic linear baseline)
2. **Decision Tree** (Rule-based non-linear partitioning)
3. **Random Forest** (Bagging ensemble of decision trees)

All classifiers were trained and evaluated under identical experimental conditions using a shared **80:20 stratified train-test split** and leakage-free **Scikit-learn preprocessing pipelines**.

---

## 📂 Repository Structure

```text
├── index.html                                                                 # Interactive web documentation & live Canvas visualizations
├── proc_pima_2_withheader.csv                                                 # Working dataset (394 records, 8 predictors, -1/+1 target)
├── diabetes_model_comparison.csv                                              # Exported test-set evaluation metrics
├── A_Comparative_Experimental_Study_..._.ipynb                                # Google Colab / Jupyter Notebook
├── a_comparative_experimental_study_..._.py                                   # Standalone Python source script
├── A Comparative Experimental Study..._3.pdf                                  # Full experimental research paper (PDF)
├── A Comparative Experimental Study... - Colab_2.pdf                          # Executed Colab notebook report with outputs (PDF)
└── README.md                                                                  # Project documentation
```

---

## 📊 Dataset Summary (`proc_pima_2_withheader.csv`)

* **Dimensions:** `394` records $\times$ `9` columns (`8` numerical predictors + `1` binary target `Outcome`).
* **Target Encoding:** Recoded binary labels where `-1` denotes **Non-Diabetic** and `+1` denotes **Diabetic**.
* **Data Integrity:** `0` missing values initially, `0` duplicate rows. Implausible clinical zeros (`1` in `Glucose` and `1` in `Insulin`) were converted to `NaN` and imputed via training-set medians.

| Subset | Total Records | Negative (`-1`) | Positive (`+1`) | Positive Proportion |
| :--- | :---: | :---: | :---: | :---: |
| **Complete Working File** | 394 | 263 | 131 | 33.25% |
| **Training Set (80%)** | 315 | 210 | 105 | 33.33% |
| **Testing Set (20%)** | 79 | 53 | 26 | 32.91% |

---

## ⚙️ Experimental Pipeline

To eliminate data leakage, partitioning (`random_state=42`, `stratify=y`) was performed **prior** to fitting any transformations:

* **Logistic Regression:** `SimpleImputer(strategy='median')` $\rightarrow$ `StandardScaler()` $\rightarrow$ `LogisticRegression(max_iter=1000, random_state=42)`
* **Decision Tree:** `SimpleImputer(strategy='median')` $\rightarrow$ `DecisionTreeClassifier(random_state=42)`
* **Random Forest:** `SimpleImputer(strategy='median')` $\rightarrow$ `RandomForestClassifier(n_estimators=100, random_state=42)`

---

## 📈 Key Results (Held-Out Test Set, $n = 79$)

### Performance Comparison

| Classifier Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.7848** | 0.6957 | **0.6154** | **0.6531** | 0.8512 |
| **Decision Tree** | 0.7215 | 0.5833 | 0.5385 | 0.5600 | 0.6749 |
| **Random Forest** | **0.7848** | **0.7647** | 0.5000 | 0.6047 | **0.8687** |

### Confusion Matrices Summary

* **Logistic Regression:** `TN = 46`, `FP = 7`, `FN = 10`, `TP = 16` *(Highest sensitivity / positive-case detection)*
* **Decision Tree:** `TN = 43`, `FP = 10`, `FN = 12`, `TP = 14`
* **Random Forest:** `TN = 49`, `FP = 4`, `FN = 13`, `TP = 13` *(Fewest false positives & highest ROC-AUC)*

> **Key Takeaway:** Neither Logistic Regression nor Random Forest dominates across all metrics. **Logistic Regression** is preferable when maximizing positive-case recall and F1-score, whereas **Random Forest** excels in precision and overall discrimination (ROC-AUC).

---

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/pima-diabetes-ml-benchmark.git
   cd pima-diabetes-ml-benchmark
   ```

2. **Install dependencies & run the script:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   python a_comparative_experimental_study_of_machine_learning_algorithms_for_diabetes_classification_using_the_pima_indians_diabetes_dataset_.py
   ```

3. **Explore the Interactive Web Dashboard:**
   Open `index.html` in your browser (or enable **GitHub Pages** in repository settings) to view live `Canvas` charts, confusion matrices, and download project artifacts.

---

## 👩‍💻 Authors

* **Nada Khaled Said** — *Cairo University*  
  [![YouTube](https://img.shields.io/badge/YouTube-NadaAlEaqrab-FF0000?logo=youtube&logoColor=white)](https://youtube.com/@NadaAlEaqrab)
  [![Medium](https://img.shields.io/badge/Medium-@nada--al--eaqrab-000000?logo=medium&logoColor=white)](https://medium.com/@nada-al-eaqrab)
  [![Telegram](https://img.shields.io/badge/Telegram-Nada__Al__Eaqrab-26A5E4?logo=telegram&logoColor=white)](https://t.me/Nada_Al_Eaqrab)
* **Zeinab Ezz** — *Cairo University*
