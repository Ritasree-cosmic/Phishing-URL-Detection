# Phishing URL Detection (ML)

## Overview
A Streamlit app that classifies URLs (phishing vs legitimate) using a trained XGBoost model.

## How to run (Hugging Face Spaces)
1. Upload files to the root of a Streamlit Space:
   - app.py
   - xgb_phishing_model.pkl
   - scaler.pkl
   - requirements.txt
2. Hugging Face will build and host the app automatically.

## Note
- The app expects a CSV of numeric features (columns must match training order).
- For quick testing, use the "Quick single-sample test" input in the app.
