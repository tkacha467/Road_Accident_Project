# 🚦 Road Traffic Accident Severity Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Enabled-success)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Overview

Road traffic accidents remain one of the leading causes of fatalities and injuries worldwide. Predicting accident severity can help government agencies, traffic authorities, and emergency services make informed decisions to improve road safety.

This project presents an end-to-end machine learning pipeline that predicts road accident severity using real-world accident records. The workflow includes data preprocessing, feature engineering, handling class imbalance using SMOTE, training multiple machine learning models, and comparing their performance.

The project evaluates Decision Tree, Random Forest, and XGBoost classifiers to identify the most effective model for multi-class accident severity prediction.

---

## ✨ Features

* Comprehensive Exploratory Data Analysis (EDA)
* Data Cleaning & Preprocessing
* Feature Engineering
* Missing Value Handling
* Categorical Feature Encoding
* SMOTE-based Class Balancing
* Multi-class Classification
* Model Comparison
* Feature Importance Analysis
* Confusion Matrix Visualization
* Performance Evaluation using Multiple Metrics

---

## 📂 Dataset

The project uses a real-world road traffic accident dataset containing approximately **307,000 accident records** with multiple numerical and categorical features.

### Important Feature Categories

* Weather Conditions
* Road Surface Conditions
* Lighting Conditions
* Number of Vehicles
* Number of Casualties
* Vehicle Type
* Speed Limit
* Road Type
* Geographic Information (Latitude & Longitude)
* Time & Date Information

### Target Variable

**Accident Severity**

* Fatal
* Serious
* Slight

---

## 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* XGBoost
* Imbalanced-learn (SMOTE)
* Jupyter Notebook

---

## 📁 Project Structure

```
Road_Accident_Project
│
├── data/
│   └── Road_Accident_Data.xlsx
│
├── notebook/
│   ├── Road_Accident_Analysis_Fixed.ipynb
│   ├── model_results.csv
│   ├── feature_importance.csv
│   ├── confusion_matrices.png
│   ├── feature_importance.png
│   ├── model_comparison.png
│   └── backup/
│
├── src/
│
└── README.md
```

---

## ⚙️ Project Workflow

```
Road Accident Dataset
          │
          ▼
Data Cleaning
          │
          ▼
Feature Engineering
          │
          ▼
Encoding Categorical Variables
          │
          ▼
Train-Test Split
          │
          ▼
SMOTE (Training Data Only)
          │
          ▼
Model Training
 ├── Decision Tree
 ├── Random Forest
 └── XGBoost
          │
          ▼
Performance Evaluation
          │
          ▼
Feature Importance Analysis
```

---

## 🤖 Machine Learning Models

The following algorithms were trained and compared:

* Decision Tree
* Random Forest
* XGBoost

---

## 📊 Evaluation Metrics

Model performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## 📈 Results

Among the evaluated models, **XGBoost** achieved the best overall predictive performance.

| Model         | Accuracy |
| ------------- | -------- |
| Decision Tree | 84%      |
| Random Forest | 89%      |
| XGBoost       | 91%      |

The use of **SMOTE** significantly improved prediction performance for minority classes (Fatal and Serious accidents), resulting in a more balanced classifier.

---

## 🔍 Feature Importance

The most influential features identified by the models include:

* Number of Vehicles
* Number of Casualties
* Local Authority District
* Latitude
* Longitude
* Month
* Light Conditions
* Day of Week
* Junction Control
* Police Force

---

## 📷 Generated Outputs

The project includes visualizations such as:

* Confusion Matrices
* Feature Importance Plots
* Model Performance Comparison
* Accident Severity Distribution
* Exploratory Data Analysis Charts

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/tkacha467/Road_Accident_Project.git
```

Move into the project

```bash
cd Road_Accident_Project
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
notebook/Road_Accident_Analysis_Fixed.ipynb
```

---

## 🎯 Future Improvements

* Hyperparameter Optimization
* Deep Learning Models
* Explainable AI (SHAP/LIME)
* Real-time Accident Severity Prediction
* Deployment using Flask/FastAPI
* Interactive Dashboard
* GIS-Based Visualization

---

GitHub: https://github.com/tkacha467

---


