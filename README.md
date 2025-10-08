# ❤️ Heart Stroke Prediction Web App

[![Python](https://img.shields.io/badge/Python-3.13-blue)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-brightgreen)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🚀 Project Overview
An **interactive web application** that predicts the risk of heart stroke based on user-provided health parameters.  
The app uses a **machine learning model** trained on a **Kaggle heart disease dataset** and is deployed on **Streamlit Cloud** for real-time predictions.

---

## ✨ Features
- End-to-end **ML pipeline**: data cleaning, preprocessing, feature scaling, and model training.  
- Multiple models supported: **Linear Regression, KNN, Decision Tree, Naive Bayes, Logistic Regression**.  
- **Interactive Streamlit interface** to input health parameters.  
- Real-time **heart stroke risk prediction**.  
- Deployed online for easy access.

---

## 🛠 Technologies Used
- **Python**: Pandas, NumPy, Scikit-learn, Joblib  
- **Frontend**: Streamlit  
- **Deployment**: Streamlit Cloud

---

## 📂 Project Structure
heart_disease_prediction/
- │
- ├── app.py # Streamlit frontend and model integration
- ├── train_model.py # Script for training and saving the ML model
- ├── knn_heart_model.pkl # Trained ML model
- ├── heart_scaler.pkl # Scaler for feature scaling
- ├── heart_columns.pkl # Expected columns for model input
- ├── requirements.txt # Required Python packages
- └── README.md # Project documentation

---

## ⚡ Live Demo & Repo
- GitHub Repository: [https://github.com/Prashant963478/heart_disease_prediction](https://github.com/Prashant963478/heart_disease_prediction)  
- Live App: [https://heart-disease-pridictor.streamlit.app/](https://heart-disease-pridictor.streamlit.app/)

---

## 🏃 How to Run Locally
1. Clone the repo:
git clone https://github.com/Prashant963478/heart_disease_prediction.git
2. streamlit run app.py
