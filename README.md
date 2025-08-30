# Pipeline Win Propensity Model

## 📌 Project Overview
This project builds a machine learning model to predict the probability of winning sales opportunities.  
It simulates the **Tech Refresh pipeline analysis** I developed at Dell Technologies, helping sales teams prioritize high-propensity accounts.

## ⚙️ Tools & Libraries
- Python (Pandas, NumPy, Scikit-learn, XGBoost)  
- Matplotlib & Seaborn for visualization  
- SHAP for model explainability  

## 🔑 Methodology
1. Data preparation & feature engineering (account size, product type, past wins/losses).  
2. Train/test split and model training (Random Forest, XGBoost).  
3. Model evaluation using ROC AUC, Precision, Recall, F1 score.  
4. Explainability with SHAP values.  

## 📊 Results
- Achieved ~85% accuracy in predicting opportunity wins.  
- SHAP plots highlight **top drivers of opportunity success**.  

## 🚀 Future Improvements
- Deploy via Streamlit for interactive use.  
- Connect with real CRM data for production.
