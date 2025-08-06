# 🧠 Customer Churn Prediction with Machine Learning

This project builds a machine learning model to predict customer churn using the Telco Customer Churn dataset. The goal is to simulate how subscription-based businesses (like SaaS, telecom, or streaming) can proactively identify at-risk customers before they leave — and take action.

Built with a product-focused mindset, this project shows how to turn raw customer data into a deployable churn prediction engine using Python and scikit-learn.

---

## 🚀 Project Overview

- Dataset: Telco Customer Churn (via Kaggle)
- Type: Binary classification
- Target variable: `Churn` (Yes → 1, No → 0)
- Model used: `RandomForestClassifier`
- Evaluation metrics: Accuracy, Precision, Recall, F1 Score, AUC-ROC

---

## 📊 Key Features

- Data preprocessing with pandas  
- One-hot encoding of 20+ categorical features  
- Missing value handling and feature engineering  
- Train-test split with stratified sampling to preserve class balance  
- Model training using Random Forest  
- Evaluation using multiple performance metrics  
- Feature importance analysis to explain churn drivers

---

## 🧪 Dataset

- Source: [Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Rows: ~7,000 customers
- Features: Contract type, tenure, billing behavior, services subscribed, etc.

📌 The dataset is not included in this repo due to licensing. Please download it from the Kaggle link above and place it in the `/data` folder.

---

# ⚙️ Setup & Usage

#Clone this repo 
   git clone https://github.com/yourusername/churn-prediction-ml.git
   cd churn-prediction-ml
#Create a virtual environment and install dependencies
pip install -r requirements.txt
#Download the dataset from Kaggle
Place the CSV file in the /data folder

#Run the Jupyter Notebook

jupyter notebook notebooks/churn_modeling.ipynb

