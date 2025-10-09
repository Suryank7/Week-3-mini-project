💳 Transaction Fraud Detection (Finance)

Fraudulent transactions are a massive challenge for financial institutions and e-commerce platforms. Even though frauds make up a tiny fraction (<0.2%) of all transactions, their financial and reputational cost is huge.

This project aims to:
Detect fraudulent credit card transactions using machine learning.
Explore unsupervised anomaly detection (useful when no labels are available).
Build supervised models (Random Forest, XGBoost) to classify transactions.
Evaluate using ROC-AUC, PR-AUC, and Business cost metrics.
Save the model for deployment (API / dashboard).

📊 Dataset
Source: Kaggle – Credit Card Fraud Detection Dataset
Contains ~284,807 transactions
Only 492 frauds (~0.17%) → highly imbalanced
Features: Time, Amount, and anonymized PCA features V1–V28
Label: Class (0 = Legit, 1 = Fraud)

⚙️ Step 1: Setup Environment
We install necessary Python libraries for ML, imbalance handling, and visualization.
!pip install imbalanced-learn xgboost -q

📦 Step 2: Import Libraries
Libraries used:
Data handling → pandas, numpy
Visualization → matplotlib, seaborn
ML Models → scikit-learn, XGBoost
Imbalance handling → SMOTE
Unsupervised learning → IsolationForest, LocalOutlierFactor

🧾 Step 3: Load Dataset
Load the dataset from Kaggle or Google Drive and inspect its structure.
df = pd.read_csv('/content/creditcard.csv')
print("Shape:", df.shape)
df.head()

Shape: (284807, 31)

🔍 Step 4: Exploratory Data Analysis (EDA)
EDA helps in:
Understanding class imbalance (legit vs fraud)
Checking data quality (nulls, distribution)
Visualizing transaction patterns (Amount, Time)

Insights:
Dataset is highly imbalanced (~0.17% frauds)
Amount distribution is skewed
Fraud detection must optimize recall while minimizing false alarms

🧹 Step 5: Preprocessing
Scale numerical features (Time, Amount)
Split data into train-test sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

🎨 Step 6: Visualize Data with PCA & t-SNE
Visualize clusters of fraudulent vs legitimate transactions.
Helps understand feature separability using dimensionality reduction.

🕵️ Step 7: Unsupervised Fraud Detection
When labels are unavailable, use anomaly detection:
Isolation Forest
Local Outlier Factor (LOF)
Results showed moderate recall — useful for unlabeled data scenarios.

🤖 Step 8: Supervised Fraud Detection
With labels, supervised models like Random Forest and XGBoost perform better.
To address class imbalance, SMOTE oversampling was applied.

Model	Precision	Recall	ROC-AUC	PR-AUC
RandomForest (Balanced)	0.961	0.755	0.957	0.858
RandomForest + SMOTE	0.875	0.857	0.971	0.883

⚡ Step 9: Hyperparameter Tuning (XGBoost + SMOTE)
Used GridSearchCV with cross-validation to optimize:
Learning rate
Depth
Estimators
Subsample ratio

Best Parameters:
n_estimators=300, max_depth=6, learning_rate=0.1, subsample=0.8

🧮 Step 10: Model Evaluation
Metric	Value
Accuracy	99.95%
Recall (Fraud)	85.7%
ROC-AUC	0.982
PR-AUC	0.885

The tuned XGBoost + SMOTE model achieved the best trade-off between precision and recall.

💰 Step 11: Business Cost Analysis
In fraud detection, false negatives (missed frauds) are costlier than false positives.
Example cost function:
Cost(FN) = ₹1000
Cost(FP) = ₹10
Estimated Business Cost: ₹14,120

💾 Step 12: Save Model
joblib.dump(best_model, "fraud_model.pkl")
joblib.dump(scaler, "scaler.pkl")

Conclusion-
We explored fraud detection using both unsupervised and supervised learning.
Unsupervised models (Isolation Forest, LOF) provided a baseline, while Random Forest and XGBoost with SMOTE achieved superior performance.
Business cost analysis proved that minimizing False Negatives is key for financial safety.
The final XGBoost + SMOTE model was saved and is ready for deployment.

👨‍💻 Author
Suryank Malik
🎓 B.Tech (3rd Year)
💼 AI & Machine Learning Internship – Global Next Consulting India Pvt. Ltd.
📅 Sep 2025

📚 References
Kaggle: Credit Card Fraud Detection Dataset
Scikit-learn Documentation
Imbalanced-Learn Docs
XGBoost Official Guide
