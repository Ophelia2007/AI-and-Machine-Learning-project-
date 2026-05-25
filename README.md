# 🤖 AI & Machine Learning — CA1 Project

Two end-to-end machine learning projects covering classification and regression, completed as part of the Applied AI & Analytics diploma at Singapore Polytechnic.

---

## 📁 Part A — Factory Machine Status Prediction (Classification)

**Goal:** Predict whether a factory machine is working (0) or faulty (1).

**Dataset:** factory_data.csv

### Workflow
- Exploratory Data Analysis (EDA) — distributions, correlation heatmap, class imbalance analysis
- Preprocessing — missing value imputation, categorical encoding, stratified train-test split
- Model Building — Logistic Regression vs Random Forest
- Hyperparameter Tuning — achieved 99% accuracy, 0.99 weighted F1-score
- Baseline comparison using Dummy Classifier

### Key Finding
Mechanical load indicators (load ratio, tool wear, torque) are the strongest predictors of machine failure.

---

## 📁 Part B — House Price Prediction (Regression)

**Goal:** Predict house prices based on property features.

**Dataset:** housing_price_data.csv

### Workflow
- EDA — feature distributions, correlation matrix, price by city and renovation status
- Preprocessing — One-Hot Encoding, feature engineering, train-test split
- Model Building — Linear Regression vs Random Forest
- Hyperparameter Tuning — GridSearchCV on Random Forest
- Baseline comparison using Dummy Regressor

### Key Finding
Linear Regression outperformed all Random Forest variants (R²=0.52). House area is the strongest price predictor.

---

## 🛠️ Tools & Libraries
- Python, pandas, NumPy
- scikit-learn
- Matplotlib, Seaborn

---

## 👩‍💻 Author
Thoon Wai Si (Ophelia) | Singapore Polytechnic | Applied AI & Analytics
