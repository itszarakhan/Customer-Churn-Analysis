# 🎬 Netflix Customer Churn Analysis & Recommendation System

---

## 📌 Project Overview
This project focuses on predicting customer churn in a Netflix-like OTT platform using Machine Learning. It integrates **churn prediction, customer segmentation, and a rule-based recommendation system** into a single analytical framework.

The goal is to help businesses identify at-risk users and apply targeted strategies to improve customer retention and engagement.

---

## 🎯 Objectives
- Predict customer churn using supervised learning models  
- Segment users based on behavioral patterns  
- Generate personalized recommendations to reduce churn  
- Build an interactive dashboard for real-time analysis  

---

## 🧠 Key Features
- 📊 Exploratory Data Analysis (EDA)  
- 🤖 Multiple ML models (Logistic Regression, Random Forest, Gradient Boosting)  
- 🧩 Customer segmentation using clustering techniques  
- 🎯 Rule-based recommendation system  
- 🌐 Interactive dashboard using Streamlit  

---

## ⚙️ Tech Stack
- **Programming Language:** Python  
- **Data Processing & Analysis:** Pandas, NumPy  
- **Machine Learning:** Scikit-learn  
- **Visualization:** Matplotlib, Seaborn, Plotly  
- **Web Application:** Streamlit  

---

## 📊 Dataset
- Synthetic Netflix-like dataset (5,000 records, 14 features)  
- Includes:
  - Demographics (age, gender, region)  
  - Engagement metrics (watch time, login activity)  
  - Subscription details  
  - Churn label  

---

## 🔍 Methodology

### 1. Data Preprocessing
- Removed duplicates and handled missing values  
- Outlier treatment using IQR  
- One-hot encoding for categorical variables  
- Feature scaling and feature engineering  

---

### 2. Customer Segmentation
- K-Means Clustering  
- Hierarchical Clustering  
- DBSCAN  

Users were grouped into meaningful clusters such as:
- Active users  
- Moderate users  
- Inactive/high-risk users  

---

### 3. Churn Prediction
Models used:
- Logistic Regression  
- Random Forest  
- Gradient Boosting  

📌 **Best Model:** Gradient Boosting  
- Accuracy: ~98.6%  
- ROC-AUC: ~0.997  

---

### 4. Recommendation System
- Rule-based logic combining:
  - User segment  
  - Churn probability  
  - Subscription type  

📌 Provides personalized retention strategies like:
- Discounts  
- Content recommendations  
- Engagement prompts  

---

## 🖥️ How to Run

### Step 1: Install dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Run the application
```bash
streamlit run streamlit_app/app.py
```

---