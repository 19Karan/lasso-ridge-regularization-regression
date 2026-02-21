# Lasso & Ridge Regression – Regularization Techniques

## 📌 Overview
This project demonstrates L1 (Lasso) and L2 (Ridge) regularization
to reduce overfitting and improve model generalization.

## 🧠 Concepts Covered
- Overfitting & Bias-Variance Tradeoff
- Regularization
- L1 vs L2 Penalty
- Feature Shrinkage
- Elastic Net
- Model comparison

## 📊 Dataset
- Boston Housing Dataset

## 📁 Project Structure
- `data/` → Dataset
- `notebooks/` → Experiments & visualization
- `docs/` → Theoretical notes
- `src/` → Deployment app

## ⚙️ Run Project

pip install -r requirements.txt
streamlit run src/app.py


## 📌 Note
Models are trained dynamically at runtime.
No serialized model files included.


lasso-ridge-regularization-regression/
│
├── data/
│   └── boston.csv
│
├── notebooks/
│   └── lasso_ridge.ipynb
│
├── docs/
│   └── lasso_ridge_notes.pdf
│
├── src/
│   └── app.py
│
├── README.md
├── requirements.txt
└── .gitignore
