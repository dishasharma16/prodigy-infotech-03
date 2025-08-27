# 📊 Bank Direct Marketing Campaign Prediction (Task 03)

This project is a solution to Task-03 of the Prodigy Internship.
The goal is to build a Decision Tree Classifier to predict whether a customer will purchase a product/service based on their demographic and behavioral data.
---

## 📂 Dataset
The dataset used is **bank-direct-marketing-campaigns.csv** which contains client information, campaign details, and macroeconomic indicators.

- **Target Variable:** `deposite_Subscription` (Yes/No → encoded as 1/0)  
- **Features:** client demographics, financial status, previous campaign interactions, and economic indicators.

---

## ⚙️ Steps Performed

### 1. Data Preprocessing
- Loaded dataset using **Pandas**
- Renamed columns for clarity  
- Checked missing values  
- Encoded categorical variables using **LabelEncoder**

### 2. Train-Test Split
- Splitted data into **80% train** and **20% test**
- Stratified split to maintain class balance

### 3. Model Training
- Used **Decision Tree Classifier** (`criterion="entropy"`, `max_depth=5`, `random_state=42`)

### 4. Model Evaluation
- **Accuracy Score**
- **Classification Report** (Precision, Recall, F1-score)
- **Confusion Matrix**

### 5. Visualization
- Plotted the trained **Decision Tree**
- Analyzed **Feature Importance**

---

## 📈 Results
- Achieved good performance in predicting deposit subscription  
- Identified key features influencing decisions  

---

## 📊 Libraries Used
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  

---

