# Credit Card Fraud Detection

### Overview
This project builds a machine-learning pipeline to detect fraudulent credit-card transactions using the [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud).  
The dataset contains **284,807 transactions** with only **0.17 % fraud cases**, making it a highly imbalanced classification problem.

---

### Objective
Develop an ML model that accurately identifies fraudulent transactions while minimizing false positives.

---

### Workflow
1. **Data Preprocessing**
   - Standardized `Time` and `Amount` using `StandardScaler`
   - Retained PCA-transformed components `V1–V28`
   - Stratified train/test split to preserve class ratio  

2. **Modeling**
   - Baseline: **Logistic Regression** with class-weights  
   - Oversampling: **SMOTE** to balance minority class  
   - Final: **Random Forest Classifier** trained on balanced data  

3. **Evaluation Metrics**

| Metric | Logistic Regression | Random Forest (SMOTE) |
|:--|:--:|:--:|
| ROC-AUC | 0.972 | **0.976** |
| Recall (Fraud = 1) | 0.91 | **0.84** |
| Precision (Fraud = 1) | 0.06 | **0.86** |
| F1-Score (Fraud = 1) | 0.11 | **0.85** |

---

### Visualizations
| Visualization | Description |
|:--|:--|
| ![Confusion Matrix](visuals/confusion_matrix.png) | Shows correct vs incorrect classifications |
| ![ROC Curve](visuals/roc_curve.png) | Demonstrates AUC ≈ 0.98 — excellent separation |
| ![Feature Importance](visuals/feature_importance.png) | Highlights top contributing variables |

---

### Technologies Used
- **Python 3.12**
- **Pandas**, **NumPy**
- **Scikit-learn**, **Imbalanced-learn (SMOTE)**
- **Matplotlib**, **Seaborn**
- **Random Forest Classifier**

---

### Reproduce This Project
```bash
git clone https://github.com/<your-username>/credit-card-fraud-detection.git
cd credit-card-fraud-detection
conda env create -f environment.yml
conda activate fraud
jupyter lab

Results Summary
The Random Forest model achieved:
ROC-AUC = 0.98
Recall = 83 %
Precision = 86 %
Detected almost all fraudulent transactions with minimal false positives.

Author
Varun Murali
M.S in Data Science, Analytics & Engineering
Arizona State University