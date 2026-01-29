Task 9: Credit Card Fraud Detection using Random Forest
📌 Objective

The goal of this project is to build a machine learning model to detect fraudulent credit card transactions. The task focuses on understanding class imbalance, applying ensemble learning, and using appropriate evaluation metrics instead of misleading accuracy.

📊 Dataset

Source: Kaggle Credit Card Fraud Dataset (sampled version)

Total transactions: 1000

Fraud cases: 18

Non-fraud cases: 982

⚠️ The dataset is highly imbalanced, which realistically reflects real-world fraud detection problems.

🛠 Tools & Libraries

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Joblib

⚙️ Methodology
1️⃣ Data Understanding

Inspected dataset structure and data types

Analyzed fraud vs non-fraud distribution to identify imbalance

2️⃣ Data Preparation

Separated features and target variable (Class)

Applied stratified train-test split to preserve fraud ratio

3️⃣ Baseline Model

Trained Logistic Regression with class_weight='balanced'

Used as a baseline for comparison

4️⃣ Random Forest Model

Trained a Random Forest Classifier with:

n_estimators=200

class_weight='balanced'

This ensemble approach improves robustness over a single model

5️⃣ Evaluation Strategy

Accuracy was avoided as the main metric

Evaluated using:

Precision

Recall

F1-score

Used probability-based threshold tuning (threshold = 0.2) to improve fraud detection

6️⃣ Feature Importance

Visualized feature importances from Random Forest

Identified key variables contributing to fraud detection

7️⃣ Model Persistence

Saved the trained Random Forest model using joblib for reuse and deployment

📈 Results & Observations

Both models achieved high accuracy due to class imbalance

Initial models failed to detect fraud despite high accuracy

After applying class weighting and threshold tuning:

The model successfully identified fraudulent transactions

This demonstrates why accuracy is misleading in fraud detection tasks

🧠 Key Learnings

Fraud detection is an imbalanced classification problem

Accuracy alone is not a reliable metric

Ensemble learning (Random Forest) improves performance

Probability thresholds are crucial for business-driven decisions

📁 Project Structure
Task9-Fraud-Detection/
│
├── creditcard.csv
├── fraud_detection.ipynb
├── fraud_rf_model.pkl
├── README.md
🚀 Conclusion

This project demonstrates the challenges of fraud detection using imbalanced data and highlights the importance of proper evaluation metrics and ensemble learning techniques. The final Random Forest model, combined with probability-based decision thresholds, provides a more realistic and effective approach to identifying fraudulent transactions.

👩‍💻 Author

Pavithra Ravi Kumar
