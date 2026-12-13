# Collaboration Agreement & Workflow

**Project:** A Comparative Experimental Study of Machine Learning Algorithms for Diabetes Classification Using the Pima Indians Diabetes Dataset  
**Collaborators:** Nada Khaled Said & Dr. Zeinab Ezz  
**Context:** Cairo University — Experimental Machine Learning Research Practice (2026)

---

## 1. Purpose
This document establishes a clear, collaborative workflow between **Nada Khaled Said** and **Dr. Zeinab Ezz** for managing experiments, code updates, manuscript revisions, and repository files so that every version stays consistent and traceable.

---

## 2. Shared Standards & Responsibilities
* **Data & Experimental Integrity:**
  * All reported findings remain tied to the working dataset (`proc_pima_2_withheader.csv`, 394 records, binary outcome `-1` and `+1`) and the documented 80:20 stratified split (`random_state=42`).
  * Any modification to preprocessing pipelines (`SimpleImputer`, `StandardScaler`), model parameters (`LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`), or evaluation metrics must be clearly noted.
* **Cross-Artifact Consistency:**
  * Before finalizing any update, both collaborators verify that numbers, tables, confusion matrices, and charts match across the research paper (`PDF`), executed Colab notebook (`PDF` / `.ipynb` / `.py`), exported results (`diabetes_model_comparison.csv`), and the web documentation (`index.html`).
* **Scope & Transparency:**
  * Both collaborators uphold the experimental scope of the work—presenting it as a controlled comparative research exercise rather than a clinically validated diagnostic tool.

---

## 3. Repository & File Management
* Keep core files clearly organized in the repository root:
  * `README.md` (project overview and setup)
  * `LICENSE.md` (copyright and usage terms)
  * `COLLABORATION.md` (collaboration guidelines)
  * `index.html` (interactive documentation and live charts)
  * Research paper PDF, Colab notebook PDF, `.ipynb`, `.py`, and `.csv` files
* Avoid uploading conflicting duplicate filenames when updating an existing artifact.

---

## 4. Review & Decision Workflow
* **Major Changes:** Structural edits to the paper, new experiments, or changes to core conclusions are reviewed and agreed upon together.
* **Routine Improvements:** Typo fixes, formatting polish, and documentation clarity updates can be applied directly with a clear note explaining what changed.
