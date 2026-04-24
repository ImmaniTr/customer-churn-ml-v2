# Customer Churn Prediction V2 (XGBoost + Threshold Optimization)

## Project Description
This project is the second version of the Customer Churn Prediction project using the Telco Customer Churn dataset.

Version 1 established a baseline workflow using Logistic Regression and Balanced Random Forest. Version 2 builds on that foundation by implementing **XGBoost** and optimizing the classification threshold to improve churn detection.

The main objective is to identify customers at risk of leaving in order to support proactive retention strategies.

This version focuses on:
- Improving churn detection using XGBoost
- Optimizing the classification threshold based on business needs
- Comparing results against the Version 1 baseline
- Preparing the model for future deployment

---

## Previous Version

Version 1 included the full exploratory data analysis, baseline modeling, and Random Forest evaluation.

If you want to review the complete data cleaning process, full EDA, and baseline modeling workflow, please refer to the Version 1 repository:

**Version 1 Repository:**  
https://github.com/ImmaniTr/customer-churn-ml-v1 

---

## Dataset
- Source: Kaggle  
- Link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn  
- Name: Telco Customer Churn  
- Description: Customer data from a telecommunications company, including services, billing information, customer tenure, and churn behavior.

Main variables:
- `tenure`: Customer tenure  
- `MonthlyCharges`: Monthly charges  
- `TotalCharges`: Total accumulated charges  
- `Contract`: Contract type  
- `InternetService`: Type of internet service  
- `PaymentMethod`: Payment method  
- `Churn`: Target variable (Yes/No)  

---

## Methodology

### 1. Data Cleaning
The cleaning process follows the same logic as Version 1 to maintain consistency between experiments:

- Data type conversion  
- Handling missing values  
- Consistency checks for numerical variables  

### 2. Exploratory Data Analysis (EDA)
Instead of repeating the full EDA from Version 1, this version summarizes the most relevant business patterns:

- Customers with lower tenure are more likely to churn  
- Month-to-month contracts show higher churn risk  
- Customers with higher monthly charges tend to show greater churn probability  

### 3. Preprocessing
The preprocessing workflow uses a reproducible machine learning pipeline:

- Separation of numerical and categorical features  
- Encoding of categorical variables using OneHotEncoder` 
- Use of ColumnTransformer and Pipeline to prevent data leakage  

Unlike some linear models, XGBoost does not require numerical feature scaling.

### 4. Modeling
The main model developed in this version was:

- XGBoost Classifier

Additional exploratory tests were also conducted using hyperparameter adjustments and alternative models such as LightGBM. However, the improvements were not substantial compared with XGBoost combined with threshold optimization.

### 5. Threshold Optimization
After evaluating the XGBoost model with the default threshold of `0.50`, multiple threshold values were tested to improve the balance between precision and recall.

The selected final threshold was:

**Threshold = 0.45**

This threshold improved churn recall while maintaining a reasonable balance with precision and F1-score.

### 6. Evaluation
Models were evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion matrix  
- ROC-AUC  

---

## Results

### Key Findings
- XGBoost improved churn detection compared with the Version 1 Balanced Random Forest baseline  
- Threshold tuning improved recall for the churn class  
- The final model is better aligned with retention strategies, where missing a churn customer can be costly  
- The default threshold is not always the best decision boundary for business problems  

### Model Performance Comparison

| Version | Model | Threshold | Recall (Churn) | Precision (Churn) | F1-score | Accuracy | ROC-AUC |
|--------|-------|-----------|----------------|-------------------|----------|----------|---------|
| V1 | Balanced Random Forest | 0.50 | 0.71 | 0.55 | 0.62 | 0.77 | - |
| V2 | XGBoost | 0.50 | 0.76 | 0.52 | 0.62 | 0.75 | 0.84 |
| V2 Final | XGBoost | 0.45 | 0.80 | 0.51 | 0.625 | 0.74 | 0.84 |

### Final Model
The selected final model was:

**XGBoost with optimized threshold = 0.45**

Final performance:

- Recall (churn): 0.80  
- Precision (churn): 0.51  
- F1-score: 0.625  
- Accuracy: 0.74  
- ROC-AUC: 0.84  

This model provides a stronger churn detection capability than the Version 1 baseline, making it more suitable for proactive retention campaigns.

---

## Model Packaging

The final model was packaged using joblib.

The saved artifact includes:

- Trained XGBoost pipeline  
- Selected classification threshold (0.45)  

This allows the same prediction logic to be reused later in an API or cloud deployment.

---

## Conclusions

This project successfully evolved the model developed in Version 1 into a more robust and business-oriented solution.

The implementation of **XGBoost** improved the model's ability to detect customers at risk of churn compared with the Balanced Random Forest baseline. Later, through **threshold tuning**, it was possible to adjust the decision rule in order to prioritize higher churn detection without significantly harming the overall balance of performance.

### Key Findings
- Customers with lower tenure show a higher probability of churn  
- Month-to-month contracts present the highest cancellation risk  
- Higher monthly charges are associated with greater churn probability  
- Threshold optimization proved to be a practical and high-impact improvement for the business  

### Additional Validation
During development, exploratory tests were also conducted using hyperparameter tuning and alternative models such as LightGBM. However, the observed improvements were not significant compared with **XGBoost with an optimized threshold**, so a simpler, stronger, and easier-to-deploy solution was prioritized.

### Final Conclusion
The combination of **XGBoost + optimized threshold (0.45)** made Version 2 a stronger option for retention strategies by identifying a larger proportion of customers at risk of leaving.

---

## Limitations

Although the results were positive, the project still has some limitations:

- A public dataset was used, which has a more limited scope than real business data  
- No temporal variables related to recent customer behavior were included  
- Hyperparameter tuning and alternative model testing were exploratory rather than exhaustive  
- The economic cost of false positives and false negatives was not explicitly modeled  
- A formal production monitoring layer was not implemented  

---

## Next Steps

### Modeling
- Perform a deeper hyperparameter search for XGBoost  
- Revisit comparisons with LightGBM and CatBoost using cross-validation  
- Evaluate additional balancing techniques such as SMOTE  
- Optimize the threshold based on real business cost-benefit scenarios  

### Interpretability
- Implement feature importance analysis  
- Incorporate SHAP for global and individual prediction explanations  

### Production / MLOps
- Deploy the model through an API on AWS  
- Automate testing and continuous deployment  
- Monitor data drift and production model performance  
- Define a periodic retraining strategy  

---

## Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib, Seaborn  
- Joblib  

---

## Author

**Immani Trejo**  
Data Science | Machine Learning | IT Background  

Experience in data analysis, applied statistics, machine learning, cloud-based deployment, and IT operations.

---

⭐ **Recruiter Note**

This project demonstrates the evolution of a machine learning solution from a baseline Random Forest model to a more advanced XGBoost-based approach.

It highlights practical decision-making in machine learning by improving churn detection through threshold optimization, while keeping the solution simple, interpretable, and ready for future deployment.
