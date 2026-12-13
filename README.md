# HISSN | حصن

**AI-powered medical claims fraud risk screening**

I built HISSN to explore how machine learning can help identify suspicious medical claims before payment and support reviewers in prioritizing high-risk cases.

## The problem

Manual claims review can be time-consuming, especially when billing patterns are complex. The goal is to flag unusual claims for further investigation, not to automatically reject them.

## The approach

1. Prepare healthcare claims data and explore billing patterns.
2. Engineer features and derive a rule-based fraud-risk label.
3. Train an XGBoost classifier to estimate risk.
4. Evaluate model performance and explore feature contributions with SHAP.
5. Demonstrate a risk-screening interface using Streamlit.

## Technologies

Python · Pandas · NumPy · Scikit-learn · XGBoost · SHAP · Streamlit · Jupyter

## Explore the project

- [Latest numbered experiment notebook](Hissn4.ipynb)
- [Initial experiment](Hissn.ipynb)
- Earlier revisions are retained for reference.

## Run locally or in Colab

Open the notebook and review the dependency installation and data-loading cells. Update the dataset paths for your environment. Use only data you are authorized to process.

## Current status

Research prototype. The target in the notebook is derived from a rule-based score, not independently confirmed fraud cases. Model metrics therefore measure agreement with that constructed target, not real-world fraud detection performance. Some interface explanations use simulated values; they are not live SHAP explanations. Independent validation and a production integration are future steps.

**Objective:** Help claims reviewers make better-informed decisions, while keeping final decisions with authorized reviewers.
