# Model Results – Credit Card Fraud Detection

### Dataset Summary
- Transactions: 284,807  
- Features: `Time`, `Amount`, `V1–V28` (PCA components), and `Class`  
- Fraud Cases: 492 (0.17 %)  

---

### Models Evaluated
#### 1. Logistic Regression
- Used `class_weight='balanced'`  
- ROC-AUC = 0.972  
- Recall (Fraud) = 0.918  
- Precision (Fraud) = 0.060  
- Comment: Good baseline recall, but many false positives.

#### 2. Random Forest + SMOTE
- 200 trees, trained on oversampled data  
- ROC-AUC = 0.976  
- Recall (Fraud) = 0.837  
- Precision (Fraud) = 0.863  
- Comment: Balanced recall & precision, minimal false alarms.

---

### Feature Importance
Top predictors (by Gini importance):  
`V14`, `V10`, `V4`, `V12`, `V17`.

---

### Visuals
Saved in `/visuals`:  
- `confusion_matrix.png`  
- `roc_curve.png`  
- `feature_importance.png`

---

### Conclusion
The Random Forest model with SMOTE delivered the best trade-off between fraud detection and false-positive control.  

**Future Improvements:**
- Test Gradient Boosting models (XGBoost, LightGBM)  
- Add explainability with SHAP  
- Integrate into a streaming detection system (Kafka + Spark)
