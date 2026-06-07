# Feature Engineering Project

A beginner-friendly, end-to-end feature engineering workflow on a classification dataset. This project uses explicit step-by-step code (no `Pipeline`) with `SimpleImputer`, scalers, outlier detection, manual feature creation, and feature selection via `RandomForestClassifier`.

---

## 📌 Overview

**Goal**: Transform a raw dataset into a clean, scaled, outlier-handled, and feature-selected dataset ready for model training.

**Target variable**: `TARGET_COLUMN` (replace with your actual target name)

**Dataset**: `data/DATASET.csv` (replace with your actual filename)

**Key techniques**:
- Missing value imputation with `SimpleImputer`
- Scaling with `StandardScaler` / `MinMaxScaler`
- Outlier detection using IQR and Z-score methods
- Feature creation from existing columns (e.g., ratios, sums, encodings)
- Feature selection using `RandomForestClassifier` importance

---

## 🗂️ Repository Structure
```text
Feature-Engineering/

├─ Feature Engineering Pdf
│ checkpoits
├─ USA Saas Churn notebook
├─ License
├─ requirements.txt
├─ README.md

```

---

## ⚙️ Environment Setup

### Python version
- Recommended: **Python 3.8+**

### Install dependencies

```bash
pip install -r requirements.txt
```
---

## 🚀 Quick Start

### 1. Prepare your data

Replace the placeholder dataset:

```bash
# Place your dataset in:
.csv file
```

Update `TARGET_COLUMN` in the notebooks and scripts with your actual target name.

### 2. Run the workflow

####  Jupyter notebooks (recommended for learning)

```bash

jupyter notebook USA SaaS Churn.ipynb
```


---



## 📈 Expected Outputs

After running the workflow, you will have:

--missing values filled
--  numeric features scaled
— outliers capped/removed
— dataset with engineered features
— dataset with selected features only

All files are saved in 'noteboook'.

---

## 🧠 Notes & Best Practices

- No `Pipeline` is used; all steps are explicit to keep the code beginner-friendly.
- Imputers and scalers are trained once and their transformations are applied directly.
- Outlier handling is done per numeric column.
- Feature creation is manual and domain-guided .
- Feature selection is based on `RandomForestClassifier` importance; you can adjust `n_estimators` and `K`.

---

## 🔧 Customization

To adapt this project to your dataset:

1. Replace `DATASET.csv` with your dataset.
2. Update `TARGET_COLUMN` in all notebooks.
3. Adjust:
   - Imputation strategy (`median`, `mean`, `most_frequent`, etc.)
   - Scaling method (`StandardScaler`, `MinMaxScaler`, `RobustScaler`)
   - Outlier method (IQR, Z-score, or both)
   - Number of selected features (`K` in feature selection)
4. Add your own engineered features in `src/feature_creation.py`.

---

## 🧪 Testing (Optional)

Run basic tests:

```bash
pytest tests/
```

---

## 📜 License

This project is provided for educational purposes. Feel free to use and modify as needed.

---

## 👤 Author

Ameer Hamza 
ameerhamza81227@gmail.com  
(https://github.com/ameerhamza18)

