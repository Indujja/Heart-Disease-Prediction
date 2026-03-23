# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the likelihood of heart disease using machine learning classification algorithms. The model is trained on a structured dataset containing patient health parameters and provides predictions through an interactive Streamlit web application.

The goal is to assist in early detection by analyzing medical attributes such as age, cholesterol, blood pressure, and heart rate.

---

## 🎯 Objectives

* Build a classification model to predict heart disease
* Compare multiple machine learning algorithms
* Identify the best-performing model based on evaluation metrics
* Deploy the model using a user-friendly frontend (Streamlit)

---

## 🧠 Machine Learning Models Used

The following classification algorithms were implemented and compared:

1. Logistic Regression
2. Random Forest Classifier
3. Support Vector Machine (SVM)

After evaluation, **Logistic Regression** achieved the highest accuracy and was selected as the final model.

---

## 📊 Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 0.7000   |
| Random Forest       | 0.6250   |
| SVM                 | 0.6750   |

🏆 **Best Model: Logistic Regression**

> Note: In addition to accuracy, metrics such as precision, recall, and F1-score were also evaluated to ensure balanced performance.

---

## 🛠️ Tech Stack

### 👨‍💻 Programming Language

* Python

### 📚 Libraries & Frameworks

* Pandas → Data handling
* NumPy → Numerical computations
* Scikit-learn → Machine learning models
* Joblib → Model serialization
* Streamlit → Web application

---

## ⚙️ Project Workflow

1. **Data Collection**

   * Dataset containing patient medical records

2. **Data Preprocessing**

   * Handling missing values
   * Feature selection
   * Data normalization using StandardScaler

3. **Model Training**

   * Applied multiple classification algorithms
   * Trained models using training dataset

4. **Model Evaluation**

   * Accuracy score
   * Confusion matrix
   * Classification report

5. **Model Selection**

   * Selected best model based on performance

6. **Deployment**

   * Built an interactive UI using Streamlit
   * Integrated trained model for real-time prediction

---

## 🖥️ Streamlit Application

The frontend allows users to input medical details such as:

* Age
* Sex
* Chest Pain Type
* Blood Pressure
* Cholesterol
* Heart Rate
* And more...

### 🔍 Output:

* ✅ Low Risk of Heart Disease
* ⚠️ High Risk of Heart Disease
* 📈 (Optional) Probability Score

---

## 🚀 How to Run the Project

### 1. Clone Repository

```
git clone <your-repo-link>
cd heart-disease-prediction
```

### 2. Install Dependencies

```
pip install streamlit
```

### 3. Run Streamlit App

```
streamlit run app.py
```

---

## 📁 Project Structure

```
heart-disease-prediction/
│
├── heart_disease_dataset.csv
├── app.py
├── model_training.py
├── heart_model.pkl
├── scaler.pkl
└── README.md
```

---

---

## 🔮 Future Improvements

* Hyperparameter tuning for better performance
* Add more advanced models (XGBoost, Gradient Boosting)
* Deploy on cloud (Streamlit Cloud / AWS)
* Improve UI/UX design
* Add explainability (SHAP values)

---

## 💡 Key Learnings

* Understanding classification algorithms
* Importance of feature scaling
* Model comparison and evaluation
* Real-world deployment using Streamlit

---

## 📌 Conclusion

This project demonstrates how machine learning can be applied in healthcare for predictive analysis. It highlights the importance of model evaluation and user-friendly deployment for practical use.

---

