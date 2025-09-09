# 📌 Loan Approval Prediction  

This project focuses on predicting **loan approval status** (approved or rejected) using machine learning models.  
The dataset is obtained directly from **Kaggle API**, and preprocessing steps include handling missing values, encoding categorical variables, and balancing the data using **SMOTE**.  

---

## 📂 Dataset  
- **Source:** Kaggle – Loan Prediction Dataset  
- **Download Method:** Kaggle API  

## ⚙️ Project Workflow

1. Data Collection

   - Downloaded dataset using Kaggle API.

2. Data Cleaning & Preprocessing

   - Removed irrelevant column (`Loan_ID`).

   - Handled missing values using mode/mean imputation.

   - Encoded categorical variables using mapping and label encoding.

   - Scaled numerical features where required.

3. Balancing Data

   - Applied **SMOTE** (Synthetic Minority Over-sampling Technique) to handle class imbalance in the target variable.

4. Modeling

 - Trained multiple models:

   - ✅ Random Forest Classifier

   - Logistic Regression

   - Decision Tree

5. Evaluation

   - Compared performance using Accuracy, Precision, Recall, and F1-score.


## 📈 Future Work

 - Deploy model using Streamlit or Flask for real-time prediction.

 - Experiment with boosting models (XGBoost, LightGBM, CatBoost).

## ✨ Final Note

This project demonstrates how machine learning can be applied to real-world financial decision-making problems such as loan approvals. The Random Forest model achieved the best results, and balancing with SMOTE ensured fair learning from both approved and rejected loan cases.
