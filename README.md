South African Fintech Fraud Detection
Big Data Analysis with XGBoost
Project Overview

This project focuses on identifying fraudulent financial transactions within a simulated dataset of 6.3 million records. In the fintech sector, fraud is a "needle in a haystack" problem—less than 0.13% of these transactions are fraudulent. I developed an XGBoost-based classification system that prioritizes Recall, ensuring that every single fraudulent attempt is flagged for review.
Key Technical Challenges

    Extreme Class Imbalance: Handled a dataset where legitimate transactions vastly outnumbered fraud cases.

    Feature Engineering: Derived new features from account balance changes (newbalanceOrig, amount) to capture the "clearing" behavior of fraudulent actors.

    Performance Optimization: Leveraged XGBoost’s gradient boosting capabilities to handle high-dimensional data efficiently.

Performance Results

The model achieved a 100% Recall rate on the test set.

    Recall: 1.00 (Zero missed fraudulent transactions)

    AUC-PR: High performance confirmed by the Precision-Recall curve, proving reliability despite the imbalanced nature of the data.

Project Structure

    South_African_Fintech_Fraud_Detection.ipynb: The complete end-to-end Python pipeline (EDA, Feature Engineering, Model Training).

    fraud_model_xgboost.pkl: The serialized, production-ready model.

    images/:

        precision_recall_curve.png: Verification of model reliability.

        fraud_correlation_heatmap.png: Insight into feature relationships.

        feature_importance.png: Visualizing the top drivers of the model's decisions.

Technologies Used

    Python (Pandas, NumPy)

    Machine Learning: XGBoost, Scikit-Learn

    Visualization: Matplotlib, Seaborn