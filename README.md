# Heart Disease Prediction using Machine Learning

## 📌 Project Overview
Heart disease is one of the leading causes of death worldwide. Early detection can significantly reduce mortality rates and improve patient outcomes.  
This project uses **Machine Learning classification algorithms** to predict whether a person has heart disease based on medical attributes.

Multiple ML models are trained, evaluated, and compared to identify the most accurate and reliable approach.

---

## 📊 Dataset Information
- **Source:** Kaggle
- **Records:** 1025 patients
- **Features:** 13 medical attributes
- **Target Variable:** `target`
  - `1` → Heart disease present  
  - `0` → No heart disease

### Key Features
- Age
- Sex
- Chest pain type (cp)
- Resting blood pressure (trestbps)
- Cholesterol (chol)
- Fasting blood sugar (fbs)
- Resting ECG (restecg)
- Maximum heart rate achieved (thalach)
- Exercise induced angina (exang)
- ST depression (oldpeak)
- Slope, CA, Thal

---

## 🛠️ Technologies & Tools
- **Programming Language:** Python
- **Libraries:**  
  - Pandas  
  - NumPy  
  - Matplotlib  
  - Seaborn  
  - Scikit-learn
- **Environment:** Jupyter Notebook

---

## 🔄 Project Workflow
1. Data Loading and Exploration
2. Data Preprocessing
   - Null value check
   - Feature & target separation
   - Train-test split
   - Feature scaling using `StandardScaler`
3. Model Training
4. Model Evaluation
5. Model Comparison
6. Prediction on new patient data

---

## 🤖 Machine Learning Models Used
- **Naive Bayes Classifier**
- **Logistic Regression**
- **Random Forest Classifier**
- **Support Vector Machine (SVM)**

---

## 📈 Model Performance

| Model | Accuracy |
|------|---------|
| Naive Bayes | ~80% |
| Logistic Regression | ~79% |
| Support Vector Machine (SVM) | ~88% |
| **Random Forest** | **~98%** ✅ |

- Random Forest achieved the **highest accuracy**
- Cross-validation confirmed model stability
- Confusion matrix and classification report used for evaluation

---

## 🏆 Best Model
**Random Forest Classifier**
- Accuracy: ~98%
- Robust to overfitting
- Captures complex feature interactions
- Suitable for medical prediction tasks

---

## 🔍 Model Evaluation Metrics
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score
- Cross-validation score

---

## 🧪 Sample Prediction
The trained Random Forest model was tested on different patient inputs to demonstrate real-world usability.

Example:
```python
rf.predict([[52, 1, 0, 125, 212, 0, 1, 168, 0, 1.0, 2, 2, 3]])
