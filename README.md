# Credit Card Fraud Detection 🚨💳  

This project focuses on detecting fraudulent credit card transactions using **Machine Learning models**. Fraud detection is a critical task in the financial sector, where datasets are often highly imbalanced (very few fraud cases compared to legitimate ones).  

I experimented with **two datasets** to compare performance. Initially, I used a **simulated dataset generated using AI** (with 1000 fraudulent and ~99,000 non-fraudulent transactions). Later, I switched to the **CreditCard2023 dataset**, which has PCA-transformed features (`V1`–`V28`), `Amount`, and `Class`. This dataset is more balanced compared to the simulated one, and provided better model performance.  

---

## 📂 Datasets  

### 1. Simulated Fraud Dataset (AI-generated)  
- Contains **100,000 transactions**  
  - **~1000 fraud cases**  
  - **~99,000 non-fraud cases**  
- Artificially generated for experimentation.  
- Link: [Simulated Fraud Dataset](https://www.kaggle.com/datasets/chitwanmanchanda/fraudulent-transactions-data)  

### 2. CreditCard2023 Dataset (Chosen for Final Model ✅)  
- Based on real anonymized credit card transactions.  
- Features include:  
  - `V1`–`V28` → PCA-transformed numerical features (to protect confidentiality)  
  - `Amount` → Transaction amount  
  - `Class` → Target variable (0 = Non-fraud, 1 = Fraud)  
- Slightly more balanced compared to the simulated dataset.  
- Link: [CreditCard2023 Dataset](https://www.kaggle.com/datasets/kartik2112/fraud-detection)  

---

## ⚙️ Models Used  

The following models were trained and evaluated:  
- **Logistic Regression** (baseline linear model)  
- **Random Forest Classifier** (bagging-based ensemble)  
- **XGBoost Classifier** (boosting-based ensemble)  

To handle class imbalance, I experimented with:  
- **Class Weights** (built-in option for models)  
- **SMOTE (Synthetic Minority Oversampling Technique)**  

---

## 📊 Results  

- On the **Simulated Fraud Dataset**, models struggled with **recall** (detecting fraud cases) due to severe imbalance.  
- On the **CreditCard2023 dataset**, results were more balanced and recall improved significantly.  
- **Random Forest and XGBoost** consistently outperformed Logistic Regression.  

---

## 🛠️ Tech Stack  

- **Python** 🐍  
- **Pandas, NumPy** – Data processing  
- **Matplotlib, Seaborn** – Visualization  
- **Scikit-learn** – Logistic Regression, Random Forest, metrics  
- **XGBoost** – Gradient boosting classifier  
- **Imbalanced-learn (SMOTE)** – Class imbalance handling  

---

## 🚀 How to Run  

1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/credit-card-fraud-detection.git
   cd credit-card-fraud-detection
