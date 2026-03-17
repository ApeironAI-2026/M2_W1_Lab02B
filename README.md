# APEIRON AI | M2-W1-Lab02B: Lead Scoring Engine

Welcome to your Production ML Lab repository! 

## 📋 Lab Instructions
Please refer to the official **Lab Instruction Document** provided in your Google Classroom. It contains the complete, step-by-step guide to building your data exploration, cleaning, feature engineering, and modeling scripts. Follow the steps in that document carefully to build a production-grade classification pipeline.

## 📂 Required Project Structure
As you work through the lab, you will build out the following directory structure. Make sure your final repository matches this exactly to ensure your automated scripts run correctly:

    ├── configs/
    │   ├── config.yaml           # Centralized configuration 
    │   └── requirements.txt      # Python dependencies
    ├── data/
    │   ├── raw/                  # Place the raw bank-additional-full.csv here
    │   └── processed/            # Cleaned data and engineered features will be saved here
    ├── models/                   # Serialized pipeline (logistic_regression_pipeline.pkl)
    ├── notebooks/
    │   └── lead_scoring_audit.ipynb  # Your exploratory sandbox & leakage audit
    ├── reports/
    │   ├── figures/              # Diagnostic EDA and model evaluation plots
    │   ├── statistics/           # Statistical CSV summaries
    │   ├── metrics.txt           # Final model evaluation & optimal business threshold
    │   └── risk_notes.md         # Your Marketing Audit report
    └── src/
        ├── data/                 # Cleaning (cleaning.py) and utility scripts
        ├── features/             # Feature engineering (build_features.py)
        ├── EDA/                  # Automated visualization & stats scripts
        └── models/               # Training (train.py) and inference (predict.py) scripts

---

## ⚠️ Final Task: Rewrite this README!

**Before you push your final code and submit the assignment**, you must delete this placeholder text and rewrite this `README.md` file. 

A professional Machine Learning Engineer always documents their repository. Your final README should serve as the "front page" of your project and include:
* A brief description of the business problem (Bank Marketing Lead Scoring / CAC Reduction).
* Quick-start instructions on how to set up the Python environment (`pip install -r requirements.txt`).
* Clear commands on how to execute your pipeline sequentially (cleaning -> features -> EDA -> train -> predict).
* A short summary of your key findings regarding **Data Leakage** (the `duration` trap), **Class Imbalance**, and why the **Optimal Business Threshold** is better than the default 0.5. 

Good luck!