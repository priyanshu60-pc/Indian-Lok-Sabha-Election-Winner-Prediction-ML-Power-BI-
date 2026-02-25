# Indian-Lok-Sabha-Election-Winner-Prediction-ML-Power-BI-
Machine learning project predicting Lok Sabha election winners using historical data (2009–2024). Implemented time-based training, handled class imbalance with threshold tuning, enforced one-winner-per-constituency logic, and built a Power BI dashboard for seat share and performance insights.

🏛 Indian Lok Sabha Election Winner Prediction (ML + Power BI)

📌 Project Overview

This project builds a Machine Learning model to predict Lok Sabha election winners using historical election data (2009–2024).

The system analyzes:

Candidate demographics

Financial assets & liabilities

Criminal records

Party information

Historical election trends

The final output includes:

🗳 Predicted winners per constituency

📊 Party-wise seat projections

📈 Model performance evaluation

📍 Interactive Power BI dashboard

🎯 Business Objective

To develop a predictive system that:

Identifies likely winners for upcoming elections (simulated 2029)

Estimates party seat share

Provides state-wise political insights

Demonstrates structured ML workflow for real-world forecasting

📂 Project Structure

Election_Winner_Prediction/
│
├── data/
│   ├── Remove_IND_cleaned_LokSabha2009_final.csv
│   ├── Remove_IND_cleaned_LokSabha2014_final.csv
│   ├── Remove_IND_cleaned_LokSabha2019_final.csv
│   └── Remove_IND_cleaned_LokSabha2024_final.csv
│
├── notebooks/
│   └── Indian Election winner prediction.ipynb
│
├── outputs/
│   ├── Predicted_Winners_2029.csv
│   ├── Seat_Share_Projection.csv
│   └── Model_Performance_Metrics.csv
│
├── dashboard/
│   └── Election_Prediction_Dashboard.pbix
│
└── README.md
🛠 Technologies & Libraries Used
Tool	Purpose
Python	Core ML pipeline
Pandas	Data cleaning & transformation
NumPy	Numerical operations
Scikit-learn	Random Forest modeling
Matplotlib / Seaborn	Visualization
XGBoost (optional)	Model comparison
Power BI	Interactive dashboard
🔄 Complete ML Workflow
1️⃣ Data Collection

Combined Lok Sabha datasets from:

2009

2014

2019

2024

2️⃣ Data Cleaning

Removed missing target rows

Cleaned financial columns (currency → numeric)

Removed leakage features (Total Votes, Vote Share, etc.)

Dropped irrelevant metadata fields

3️⃣ Feature Engineering

Added election year feature

One-hot encoded categorical variables

Preserved constituency structure

4️⃣ Time-Based Train-Test Split

To prevent data leakage:

Train → 2009, 2014, 2019

Test → 2024

This ensures realistic forecasting.

5️⃣ Model Used
🌲 Random Forest Classifier

Why Random Forest?

Handles structured tabular data well

Robust to overfitting

Works with mixed feature types

Handles class imbalance using class_weight

6️⃣ Class Imbalance Handling

Election data is highly imbalanced (only 1 winner per constituency).

Techniques used:

class_weight='balanced'

Stratified sampling

Threshold tuning (0.5 → 0.25)

7️⃣ Model Evaluation Metrics

Metric	Value (Approx.)

Accuracy	93%

Precision (Winner)	53%

Recall (Winner)	52%

F1 Score	52%

ROC-AUC	~0.80

📌 Accuracy is high due to class imbalance.

📌 Recall & F1 score are more important for winner prediction.

8️⃣ Election Logic Enforcement

To ensure realism:

✔ Exactly 1 winner per constituency selected

✔ Winner chosen based on highest predicted probability

This prevents unrealistic seat counts.

9️⃣ 2029 Prediction Simulation

Using historical patterns:

Generated win probability for candidates

Selected predicted winner per constituency

Aggregated party seat share
