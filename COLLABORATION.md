# Collaboration Agreement & Workflow (`COLLABORATION.md`)

**Project:** A Comparative Experimental Study of Machine Learning Algorithms for Diabetes Classification Using the Pima Indians Diabetes Dataset  
**Collaborators:** Nada Khaled Said & Zeinab Ezz  
**Institution Context:** Cairo University (Experimental Research Practice — 2026)

---

## 1. Purpose of This Document
This file defines how **Nada Khaled Said** and **Zeinab Ezz** collaborate on experiments, documentation, code updates, and repository artifacts so that all changes remain traceable, consistent, and aligned with the experimental scope of the project.

---

## 2. Roles & Responsibilities
* **Shared Responsibilities:**
  * Reviewing experimental findings, tables, figures, and methodological limitations before updating the paper or repository.
  * Ensuring full consistency between the paper (`PDF`), executed notebook (`Colab` / `.ipynb` / `.py`), exported metrics (`diabetes_model_comparison.csv`), and web documentation (`index.html`).
  * Maintaining clear attribution and academic transparency (explicitly noting that this is an experimental study on `proc_pima_2_withheader.csv` with 394 records, not a clinical diagnostic tool).
* **Code & Reproducibility Tracking:**
  * Any change to preprocessing (`SimpleImputer`, `StandardScaler`), train-test split settings (`80:20`, `random_state=42`, `stratify=y`), or model parameters (`LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`) should be documented in commit messages or notebook notes.
* **Paper & Documentation Review:**
  * Both collaborators verify metric values, confusion matrix counts, and class encoding (`-1` and `+1`) prior to sharing or submitting drafts.

---

## 3. Repository & File Guidelines
* **Core Project Artifacts:**
  * Research paper PDF
  * Executed Colab notebook PDF and source `.ipynb` / `.py` files
  * Working dataset (`proc_pima_2_withheader.csv`) and results summary (`diabetes_model_comparison.csv`)
  * Interactive documentation (`index.html`), `README.md`, and `LICENSE.md`
* **Naming & Version Hygiene:**
  * Avoid duplicate or ambiguous filenames when publishing final versions to the repository.
  * Clearly note if a new dataset version or cross-validation experiment is added in future iterations.

---

## 4. Communication & Decision-Making
* Major structural edits to the manuscript, conclusions, or public repository files are agreed upon by both collaborators.
* Minor formatting, typo fixes, or documentation improvements can be applied directly and noted clearly in the update summary.

---

## 5. Academic & Ethical Note
This collaboration covers an experimental research-methods study for educational and analytical practice. Neither collaborator represents the outputs or models in this repository as clinically validated medical advice or diagnostic software.