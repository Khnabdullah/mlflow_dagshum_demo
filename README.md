# mlflow_dagshum_demo
Anomaly Detection with MLflow
Compares 4 binary classifiers (Logistic Regression, Random Forest, XGBClassifier, and XGBClassifier With SMOTE) on a synthetic imbalanced dataset and tracks runs locally with MLflow (replacing DagsHub).

Quick Start
Start MLflow: python -m mlflow server --port 5000

Run the notebook (ml_flow_dagshub.html / .ipynb) pointing to http://localhost:5000.

Open http://localhost:5000 to view runs and register models.

Logged Metrics
accuracy, recall_class_1, recall_class_0, f1_score_macro.
