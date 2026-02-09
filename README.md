# 📊 Sales Prediction Web Application

A machine learning–powered web application that predicts **sales based on advertising budgets** across **TV, Radio, and Newspaper** channels.  
Built using **Python, Scikit-learn, and Flask**, with a clean HTML/CSS frontend.

---

## 🚀 Overview

This project demonstrates an end-to-end **ML deployment workflow**:
- Data-driven sales prediction using **Linear Regression**
- Model serialization with **Joblib**
- Backend integration using **Flask**
- Dynamic frontend rendering using **Jinja templates**

The application helps understand how advertising spend impacts sales and which channels deliver the highest ROI.

---

## 🧠 Machine Learning Details

- **Algorithm:** Linear Regression  
- **Features:**
  - TV Advertising Budget
  - Radio Advertising Budget
  - Newspaper Advertising Budget
- **Target Variable:** Sales  
- **Model Output:** Predicted sales value (rounded to 2 decimals)

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask  
- **ML:** Scikit-learn, NumPy  
- **Model Persistence:** Joblib  
- **Frontend:** HTML, CSS  
- **Templating Engine:** Jinja2  

---
sale_prediction/
│
├── app.py # Flask application
├── sales_model.pkl # Trained ML model
│
├── templates/
│ └── index.html # Frontend template
│
├── static/
│ └── style.css # Styling
│
└── README.md

---

## ⚙️ How to Run Locally

### 1️⃣ Clone the repository
```bash
git clone <repository-url>
cd sale_prediction
```
🧾 Input Constraints
Feature	Allowed Range
TV	0 – 300
Radio	0 – 50
Newspaper	0 – 100

These ranges match the training data distribution to ensure reliable predictions.

✨ Features

Clean and responsive UI

Dynamic prediction rendering

Input value persistence after prediction

Reset functionality using GET reload

Backend–frontend integration

Production-ready project structure

📈 Key Insights

Radio advertising has the strongest impact on sales

TV advertising shows significant positive influence

Newspaper advertising contributes minimally
🧪 Sample Prediction
Predicted Sales: 15.42
## 📂 Project Structure

