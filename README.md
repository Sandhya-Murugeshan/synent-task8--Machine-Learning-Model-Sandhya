# House Price Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting house prices using Machine Learning techniques.  
The model is trained using features such as location, transaction type, and furnishing status.

---

## 🎯 Objective
To build a machine learning model that can accurately predict house prices based on different property features.

---

## 🛠 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📂 Dataset
Dataset used: House Price Dataset

Features used:
- Location
- Transaction
- Furnishing

Target Variable:
- Price (in rupees)

---

## ⚙️ Steps Performed

### 1. Data Preprocessing
- Removed unnecessary columns
- Handled missing values
- Selected useful features

### 2. Feature Engineering
- Converted categorical data into numerical format using one-hot encoding

### 3. Train-Test Split
- Split dataset into:
  - 80% Training Data
  - 20% Testing Data

### 4. Model Training
Models used:
- Linear Regression
- Decision Tree Regressor

### 5. Model Evaluation
Evaluation metric used:
- RMSE (Root Mean Squared Error)

---

## 📊 Results

### Linear Regression RMSE
21273.57

### Decision Tree RMSE
21349.78
<img width="1920" height="1080" alt="Screenshot 2026-05-07 092617" src="https://github.com/user-attachments/assets/f80cd0bb-db1f-4852-a60c-743ffd689e9d" />
<img width="1920" height="1080" alt="Screenshot 2026-05-07 092630" src="https://github.com/user-attachments/assets/53268afb-6121-4add-a753-0217b8ace574" />

Linear Regression performed slightly better than Decision Tree for this dataset.

---

## ✅ Conclusion
The project successfully predicts house prices using machine learning models.  
Among the two models used, Linear Regression achieved better performance based on RMSE values.

---
