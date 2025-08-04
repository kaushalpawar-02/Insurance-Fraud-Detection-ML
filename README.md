# 🛡️ Insurance Fraud Detection using Machine Learning

This project is a Capstone submission for detecting fraudulent insurance claims using Machine Learning techniques. Built as part of my Data Science and Analytics PG program.

---

## 📌 Problem Statement

Insurance fraud leads to significant financial losses for companies. Manual fraud detection is time-consuming and error-prone. This project predicts whether an insurance claim is fraudulent using claim, vehicle, and policyholder information.

---

## 🎯 Objective

- Build a **binary classification model** to identify Fraudulent (1) vs Non-Fraudulent (0) claims.
- Analyze features like vehicle condition, claim details, and customer profile.
- Help insurers flag suspicious claims for manual investigation.

---

## 📊 Dataset Overview

- ~15,000 records and 33 features (reduced post-cleaning)
- Data cleaning:
  - Dropped irrelevant columns (IDs, duplicates)
  - Fixed invalid entries in 'Age', grouped rare entries
  - Imbalanced target variable: ~6% fraud

---

## 🔍 Exploratory Data Analysis

- Low-priced & older vehicles had higher fraud rates.
- External agents filed more fraudulent claims than internal staff.
- Driver rating had low correlation with fraud.
- Guided feature selection and preprocessing.

---

## 🛠️ Preprocessing

- **Ordinal Encoding:** VehiclePrice, AgeOfVehicle, Days:Policy-Accident
- **Label Encoding:** Binary features like Gender, Witness
- **One-Hot Encoding:** Multi-class features (Make, MaritalStatus, VehicleCategory)
- **SMOTE:** Applied to balance class distribution during training

---

## 🤖 Model Building & Tuning

- **Baseline:** Random Forest (Recall: 11%, ROC AUC: 0.74)
- **Final Model:** XGBoost with `scale_pos_weight`
- **Tuning:** RandomizedSearchCV (20 iterations, ROC AUC scoring)
- **Results:**  
  - **Recall:** 88%  
  - **ROC AUC:** 0.80  
  - Excellent at detecting fraud (high recall)

---

## ✅ Conclusion

- XGBoost + SMOTE + tuning delivered strong fraud detection.
- High recall reduces missed frauds → business value.
- Suitable for flagging claims for detailed investigation.

---

## 📂 Files

| File | Description |
|------|-------------|
| `CP_2.ipynb` | Final model notebook |
| `Dataset-carclaims.csv` | Processed dataset used |
| `Insurance_Fraud_Detection_Presentation.pptx` | Summary slides |

---

## 👤 Author

Kaushal Kundan Pawar  
🔗 [LinkedIn](www.linkedin.com/in/kaushalpawar-0208k)  
📬 Open to feedback, collaboration, or opportunities!
