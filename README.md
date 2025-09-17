# 💳 Credit Card Fraud Detection

This project demonstrates how to detect fraudulent credit card transactions using different machine learning models.  
The dataset is highly **imbalanced**, so techniques like **SMOTE (Synthetic Minority Oversampling Technique)** are used to balance the classes.  

---

## 📂 Dataset
- Dataset: [Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Contains transactions made by European cardholders in September 2013
- **Classes**: 
  - `0` → Non-fraudulent  
  - `1` → Fraudulent  

---

## ⚙️ Project Workflow
1. **Data Preprocessing**  
   - Handled missing values  
   - Standardized numerical columns (e.g., `Amount`, `Time`)  
   - Addressed class imbalance using **SMOTE**  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution of classes (highly imbalanced)  
   - Correlation analysis of features  
   - Visualizations (count plots, ROC curve, AUC score)  

3. **Model Training & Evaluation**  
   - Models used: Logistic Regression, Random Forest, etc.  
   - Metrics: Accuracy, Precision, Recall, F1-score, ROC-AUC  
   - ROC Curve plotted with **AUC score annotated**  

---

## 📊 Results
- Logistic Regression performed strongly on recall (important for fraud detection).  
- Random Forest achieved a higher overall ROC-AUC score.  
- SMOTE significantly improved fraud detection compared to imbalanced training.  

---

## 📌 Key Learnings
- Fraud detection requires **handling imbalanced datasets** carefully.  
- Accuracy alone is **not sufficient** – metrics like **Recall and ROC-AUC** are more important.  
- Feature scaling and proper evaluation techniques are essential for real-world fraud detection systems.  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/ishanegi5/credit-card-fraud-detection.git

2. Install required dependencies:

pip install -r requirements.txt

3. Open Jupyter Notebook:

jupyter notebook


4. Run the notebook CreditCardFraudDetection.ipynb


📌 Future Improvements

Test with advanced models (LightGBM).

Deploy model as a web service (Flask/Django + Streamlit).

Add real-time fraud detection pipeline.

## Acknowledgements

- Dataset: [Kaggle Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Project idea and guidance: suggested by ChatGPT (OpenAI).
