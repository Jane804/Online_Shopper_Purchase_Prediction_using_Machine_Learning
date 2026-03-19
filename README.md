# 🛍️ Online Shopper Purchase Prediction using Machine Learning

## 📒 Google Colab Notebook

You can view and run the project here:
https://colab.research.google.com/drive/1YaFmeTqOEaBW6u1b4NtkRntgpNwyLgEW?usp=sharing

## 📌 Project Overview

This project aims to predict whether an online shopper will make a purchase based on their browsing behavior. By analyzing user session data, the model helps businesses understand customer intent and improve marketing strategies.

---

## 🎯 Objective

To build a machine learning model that accurately predicts whether a website visitor will complete a purchase (Revenue = 1) or not (Revenue = 0).

---

## 📊 Dataset Information

* **Dataset Name:** Online Shoppers Purchasing Intention Dataset
* **Source:** UCI Machine Learning Repository
* **Number of Rows:** 12,330
* **Number of Columns:** 18
* **Problem Type:** Binary Classification

### 🎯 Target Variable

* **Revenue**

  * 1 → Purchase made
  * 0 → No purchase

---

## 🧾 Features Description

The dataset contains 17 input features:

* Administrative
* Administrative_Duration
* Informational
* Informational_Duration
* ProductRelated
* ProductRelated_Duration
* BounceRates
* ExitRates
* PageValues
* SpecialDay
* Month
* OperatingSystems
* Browser
* Region
* TrafficType
* VisitorType
* Weekend

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Flask

---

## 🔄 Machine Learning Workflow

1. Data Loading
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Feature Scaling
6. Handling Data Imbalance (SMOTE)
7. Model Training
8. Model Evaluation
9. Hyperparameter Tuning
10. Model Deployment

---

## ⚖️ Handling Data Imbalance

The dataset was imbalanced (more non-purchase cases than purchase cases).

To solve this:

* Applied **SMOTE (Synthetic Minority Over-sampling Technique)**
* Balanced both classes to improve prediction performance

---

## 🤖 Models Used

* Logistic Regression
* Decision Tree
* Random Forest (Best Performing Model)

---

## 📈 Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

### 🏆 Best Model

**Random Forest** achieved the best performance after hyperparameter tuning.

---

## 🔧 Hyperparameter Tuning

Used **GridSearchCV** to optimize:

* Number of estimators
* Maximum depth

This improved model accuracy and reduced misclassification.

---

## 🌐 Model Deployment

The model is deployed using **Flask**.

### How it works:

* User enters input values in the web form
* Data is sent to Flask backend
* Model predicts purchase outcome
* Result is displayed on the webpage

---

## 📁 Project Structure

```
ml_flask_app/
│
├── app.py
├── model.pkl
├── scaler.pkl
├── requirements.txt
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css
```

---

## ▶️ How to Run the Project

1. Clone the repository:

```
git clone https://github.com/your-username/project-name.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the Flask app:

```
python app.py
```

4. Open in browser:

```
http://127.0.0.1:5000/
```

---

## 📌 Key Insights

* Returning visitors are more likely to purchase
* Higher page values increase purchase probability
* Bounce rate negatively impacts conversions

---

## 🧠 Conclusion

This project successfully predicts customer purchase behavior using machine learning. The model can help businesses:

* Improve marketing strategies
* Target potential buyers
* Increase conversion rates

---

## 🚀 Future Improvements

* Deploy model on cloud (AWS / Render)
* Use Deep Learning models
* Add real-time data integration
* Improve UI with advanced frontend

---

## 📚 References

* UCI Machine Learning Repository
* Scikit-learn Documentation
* Python Libraries Documentation

---

## 👩‍💻 Author

**Jane J Reji**
Machine Learning Project - Entri Elevate
