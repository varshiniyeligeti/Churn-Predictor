Churn Predictor

Churn Predictor is an interactive machine learning project that predicts customer churn using Random Forest and XGBoost. 
It provides insights into the most important features influencing churn and allows interactive analysis for individual customers.

Features:

- Load and preprocess the Telco Customer Churn dataset.
- Handle missing values and categorical encoding.
- Normalize numerical features.
- Handle class imbalance using SMOTE.
- Train and evaluate models (Random Forest or XGBoost) with metrics like accuracy, confusion matrix, classification report, and ROC-AUC.
- Visualize feature importance with top features influencing churn.
- Interactive dashboard to inspect churn prediction and probability for individual samples.

Installation:

1. Install required packages:

   pip install numpy pandas matplotlib seaborn plotly ipywidgets scikit-learn xgboost imbalanced-learn

2. Enable widgets in Jupyter Notebook or Colab.


Usage:

1. Load the dataset:
   url = "https://raw.githubusercontent.com/alexeygrigorev/mlbookcamp-code/master/chapter-03-churn-prediction/WA_Fn-UseC_-Telco-Customer-Churn.csv"
   df = pd.read_csv(url)

2. Run all preprocessing, model training, and evaluation cells.
3. Use the interactive slider to select a sample and view its churn prediction and top features.

Requirements:

- Python 3.8+
- numpy
- pandas
- matplotlib
- seaborn
- plotly
- ipywidgets
- scikit-learn
- xgboost
- imbalanced-learn

