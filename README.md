# Customer Churn Prediction V2 (XGBoost + Threshold Optimization)

## Project Overview

This repository represents the iterative improvement phase of a multi-stage end-to-end Machine Learning project focused on customer churn prediction.

Version 1 established the baseline workflow using Logistic Regression and Balanced Random Forest. Version 2 builds upon that foundation by improving predictive performance through:

- XGBoost implementation
- Threshold optimization
- Business-oriented model evaluation
- Comparative analysis against previous production candidates
- Preparation for production-oriented deployment workflows

The main objective remains identifying customers at risk of leaving in order to support proactive retention strategies.

---

# Project Ecosystem

This repository is part of a complete Machine Learning lifecycle project.

## Repository Flow

| Stage | Repository | Purpose |
|---|---|---|
| 1 | [customer-churn-ml-v1](https://github.com/ImmaniTr/customer-churn-ml-v1) | Baseline modeling, EDA and first production candidate |
| 2 | [customer-churn-ml-api-v1](https://github.com/ImmaniTr/customer-churn-ml-api-v1) | Local FastAPI implementation |
| 3 | [customer-churn-ml-api-aws-v1](https://github.com/ImmaniTr/customer-churn-ml-api-aws-v1) | Initial AWS deployment |
| 4 | [customer-churn-aws-deployment-v1](https://github.com/ImmaniTr/customer-churn-aws-deployment-v1) | Production-oriented deployment with monitoring and CI/CD |
| 5 | [customer-churn-ml-v2](https://github.com/ImmaniTr/customer-churn-ml-v2) | Improved XGBoost model with threshold optimization |
| 6 | [customer-churn-aws-deployment-v2](https://github.com/ImmaniTr/customer-churn-aws-deployment-v2) | Production deployment with metric validation gates and MLOps improvements |

---

# Project Evolution

The project evolved through multiple stages:

### Version 1 Foundation
- Exploratory Data Analysis
- Baseline machine learning models
- Random Forest deployment candidate
- FastAPI serving layer
- AWS deployment
- Monitoring and CI/CD

### Version 2 Improvement Cycle
This repository focuses on:
- stronger predictive performance
- improved churn detection
- business-oriented threshold optimization
- iterative model comparison
- production-oriented deployment preparation

The project later evolved into:
- metric validation gates
- stronger CI/CD workflows
- basic ML governance practices
- production-oriented MLOps workflows

through:

[customer-churn-aws-deployment-v2](https://github.com/ImmaniTr/customer-churn-aws-deployment-v2)

---

## Relationship with Previous Version

Version 1 established:
- full EDA workflow
- preprocessing pipeline
- baseline model evaluation
- Balanced Random Forest deployment candidate

See:
[customer-churn-ml-v1](https://github.com/ImmaniTr/customer-churn-ml-v1)

This repository extends that work by focusing on iterative machine learning improvement rather than repeating the entire exploratory workflow.

---

## Dataset

- Source: Kaggle
- Dataset: Telco Customer Churn
- Link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

### Dataset Description

Customer information from a telecommunications company including:
- billing information
- service subscriptions
- customer tenure
- churn behavior

### Main Variables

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

The cleaning process follows the same logic as Version 1 to maintain consistency across experiments.

Implemented steps:
- data type conversion
- missing value handling
- numerical consistency validation

---

### 2. Exploratory Data Analysis (EDA)

Instead of repeating the full Version 1 EDA, this version summarizes the most relevant business insights:

- Customers with lower tenure show higher churn probability
- Month-to-month contracts present elevated churn risk
- Higher monthly charges correlate with greater churn probability

---

### 3. Preprocessing

The preprocessing workflow uses reproducible machine learning pipelines:

- numerical and categorical feature separation
- OneHotEncoder for categorical variables
- ColumnTransformer and Pipeline
- data leakage prevention

Unlike some linear models, XGBoost does not require feature scaling.

---

### 4. Modeling

The main model implemented in this version was:

- XGBoost Classifier

Additional exploratory tests included:
- hyperparameter experimentation
- LightGBM comparisons
- alternative threshold evaluations

However, XGBoost combined with threshold optimization provided the best balance between:
- predictive performance
- simplicity
- deployment readiness

---

### 5. Threshold Optimization

After evaluating the default threshold (`0.50`), multiple threshold values were tested to improve the balance between:
- recall
- precision
- business-oriented churn detection

Final selected threshold:

## Threshold = 0.45

This improved churn recall while maintaining a reasonable balance with precision and F1-score.

This phase represents one of the most important business-oriented improvements of the project.

---

### 6. Model Evaluation

Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC

---

## Results

### Key Findings

- XGBoost improved churn detection compared with the Version 1 baseline
- Threshold tuning improved recall for the churn class
- Business-oriented threshold selection improved retention alignment
- The default classification threshold is not always optimal for business problems

---

## Model Performance Comparison

| Version | Model | Threshold | Recall (Churn) | Precision (Churn) | F1-score | Accuracy | ROC-AUC |
|---|---|---|---|---|---|---|---|
| V1 | Balanced Random Forest | 0.50 | 0.71 | 0.55 | 0.62 | 0.77 | - |
| V2 | XGBoost | 0.50 | 0.76 | 0.52 | 0.62 | 0.75 | 0.84 |
| V2 Final | XGBoost | 0.45 | 0.80 | 0.51 | 0.625 | 0.74 | 0.84 |

---

## Final Model

Selected final model:

**XGBoost with optimized threshold = 0.45**

Final performance:
- Recall: 0.80
- Precision: 0.51
- F1-score: 0.625
- Accuracy: 0.74
- ROC-AUC: 0.84

This model improved churn detection capability compared with the Version 1 deployment candidate.

---

## Business Perspective

From a business standpoint, failing to identify a customer likely to churn can be more costly than generating additional false positives.

For this reason, Version 2 prioritizes:
- higher churn recall
- proactive customer retention
- business-oriented decision thresholds

Threshold optimization became one of the highest-impact improvements of the project.

---

## Model Packaging

The final model was packaged using joblib.

Packaged artifacts include:
- trained XGBoost pipeline
- optimized threshold (0.45)

This allows the same prediction logic to be reused later in APIs and production deployments.

---

## Implemented Production Extensions

The deployment and operationalization phase of this model was implemented in:

[customer-churn-aws-deployment-v2](https://github.com/ImmaniTr/customer-churn-aws-deployment-v2)

Implemented additions include:
- AWS deployment
- CI/CD automation
- metric validation gates
- monitoring with CloudWatch
- production-oriented API deployment
- basic MLOps governance practices

---

## Limitations

Although results improved significantly, the project still has limitations:

- public dataset limitations
- no temporal behavioral variables
- exploratory hyperparameter tuning
- no explicit cost modeling
- no formal drift monitoring

---

## Future Improvements

Potential future improvements include:
- deeper hyperparameter optimization
- LightGBM and CatBoost benchmarking
- SHAP explainability
- drift monitoring
- automated retraining
- MLflow integration
- periodic retraining strategies

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Joblib

---

## Key Insight

This repository demonstrates the transition from:

**Baseline Machine Learning → Iterative ML Improvement**

It introduces:
- threshold optimization
- business-oriented evaluation
- iterative experimentation
- deployment-oriented model packaging

and serves as the modeling foundation for the Version 2 production deployment workflow.

---

## Author

**Immani Trejo**  
Data Science | Machine Learning | Cloud Deployment

Background in:
- machine learning
- applied statistics
- cloud deployment
- IT operations
- end-to-end ML workflows

---

## Recruiter Note

This repository demonstrates the evolution of a machine learning solution from a baseline Random Forest model into a stronger XGBoost-based approach focused on business-oriented churn detection.

It showcases:
- iterative machine learning improvement
- threshold optimization
- comparative model analysis
- deployment-oriented thinking
- production-ready packaging

This repository represents the iterative improvement stage of a broader end-to-end Machine Learning and MLOps workflow.
