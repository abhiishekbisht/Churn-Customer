# Customer Churn Prediction

## Problem
A telecom company needs to predict which customers are most likely to cancel their subscriptions (churn). By identifying these at-risk customers early, the business can proactively offer retention incentives to reduce churn and protect revenue.

## Dataset
- **Source**: IBM Sample Dataset (Telco Customer Churn)
- **Size**: 7,043 rows, 21 key features
- **Target Variable**: `Churn` (Yes / No)

## Approach
1. **Exploratory Data Analysis (EDA)**: Analyzed churn rates across different contract types, tenures, and monthly charges to identify initial trends.
2. **Feature Engineering**: Handled missing `TotalCharges` values, removed non-predictive identifiers, label-encoded binary features, one-hot encoded multi-category variables, and scaled numerical data using `StandardScaler`.
3. **Modeling**: Trained two models—Logistic Regression (as an interpretable baseline) and a Random Forest Classifier—using stratified train-test splits to handle the class imbalance (~26% churn rate).
4. **Evaluation**: Evaluated models based on accuracy, precision, and especially **recall**, since correctly identifying actual churners is more critical than reducing false alarms in retention campaigns.

## Key Results
- **Logistic Regression**: 
  - Accuracy: 80.45%
  - Recall on churn class: 60.16%
- **Random Forest Classifier**: 
  - Accuracy: 79.03%
  - Recall on churn class: 52.41%

*Note: Logistic Regression proved to be the stronger model for this dataset in its default state, capturing a higher percentage of actual churners (higher recall).*

## Business Insights
1. **Contract Type is Crucial**: Customers on month-to-month contracts churn at a significantly higher rate than those on 1-year or 2-year contracts.
2. **Tenure Matters**: Newer customers (especially those in their first few months) are at the highest risk of churning. Retention efforts should focus heavily on the onboarding and first-year experience.
3. **Monthly Charges**: Higher monthly charges correlate with a higher likelihood of churn. Pricing sensitivity is a major factor.
4. **Lack of Services**: Customers without Tech Support or Online Security are much more likely to churn. Bundling these services or offering them as free initial perks might significantly improve retention.

## What I'd Improve
- **Address Class Imbalance**: Implement SMOTE (Synthetic Minority Over-sampling Technique) or adjust class weights to improve the recall score further.
- **Advanced Modeling**: Try gradient boosting algorithms like XGBoost or LightGBM which often perform better on tabular data.
- **Hyperparameter Tuning**: Use GridSearchCV or RandomizedSearchCV to optimize the Random Forest and Logistic Regression parameters.
- **Deployment**: Expose the best model as a simple REST API (using FastAPI or Flask) for real-time predictions.

---

## LinkedIn Post Draft
🚀 **Just finished building an end-to-end Customer Churn Prediction Model!** 🚀

Understanding why customers leave is crucial for any subscription-based business. I recently worked with the IBM Telco dataset to predict churn using Logistic Regression and Random Forest. 

One of the most interesting insights? Customers on month-to-month contracts are at a *drastically* higher risk of churning compared to those on 1- or 2-year contracts. Additionally, customers lacking tech support are much more likely to leave. 

**Takeaway for the business:** Focus heavily on the first-year onboarding experience and consider bundling services like tech support to increase stickiness.

You can check out the full Jupyter Notebook, EDA charts, and my methodology in my latest GitHub repo here: [Link to Repo]

#MachineLearning #DataScience #DataAnalytics #CustomerChurn #Python #ScikitLearn
