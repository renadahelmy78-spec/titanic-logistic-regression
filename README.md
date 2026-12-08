# titanic-logistic-regression
Titanic survival prediction using Logistic Regression (Binary Classification)
# Titanic Survival Prediction 

A Binary Classification project using Logistic Regression to predict whether a passenger survived the Titanic disaster.

## Workflow
- **Data:** Titanic dataset (891 passengers, 12 features) from Kaggle
- **EDA:** missing values, duplicates, outliers, survival by class and fare
- **Preprocessing:** dropped Cabin, filled Age/Fare with median, encoded Sex/Embarked, extracted Title from names, scaled numeric features
- **Modeling:** Logistic Regression
- **Evaluation:** accuracy and confusion matrix

## Results
- Accuracy: ~81%
- Confusion matrix: 112 TN, 69 TP, 22 FP, 20 FN

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
