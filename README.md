#  Machine Learning for Customer Churn Prediction & Profit Optimization
#### Python • DataRobot • Machine Learning • Predictive Modeling  • R


## 1. Project Overview
- Banks lose millions annually due to delayed fraud detection and inefficient rule-based systems.
- This project develops a profit-optimised fraud detection model that improves early detection while maximising financial return.
- Instead of focusing solely on prediction accuracy, the model integrates a profit-based decision framework to support operational actions such as transaction blocking or account suspension.
  
---
## 2. Business Context
- A bank aims to improve its fraud detection system, which currently relies on rule-based classification.
- While simple to implement, this approach struggles to detect fraud early and often leads to missed cases or inefficient interventions.

- The objective is to build a predictive system that:
  - Detects fraud earlier
  - Minimises financial loss
  - Balances fraud prevention with operational costs (e.g., false positives)

---

## 3. Data & Methodology

#### Dataset
- 463,000+ credit card transactions  
- 23 features (numeric, categorical, geolocation, datetime)  
- Highly imbalanced (~0.5% fraud cases)

#### Feature Engineering
- Transaction distance (Haversine formula)  
- Purchase frequency (time, merchant, category)  
- Time-based features (hour of transaction, customer age)  

#### Data Processing
- Removed leakage features (e.g., account_status)  
- Log transformation for skewed variables  
- Handled missing values and first-time transactions  

#### Modeling
- Model: Gradient Boosted Trees (via DataRobot)
- Class imbalance: SMOTE
- Removed data leakage (e.g., account_status)
- Log transformation for skewed variables
- Model selection via cross-validation and leaderboard ranking

#### Evaluation Approach
- Profit-based evaluation instead of accuracy  
- Threshold optimization based on profit curve  
- Optimal threshold: **0.1**

---

## 4. Key Results
- Increased profit by **~70%** vs existing system on test data
- Identified optimal decision threshold that balances fraud detection and operational cost
- Demonstrated scalable approach with estimated **~$1.43M** annual impact

---

## 5. Key Insights
- Fraud detection improves when combining behavioral patterns and transaction context  
- First-time transactions carry significantly higher fraud risk  
- Geographic distance and purchase frequency are strong fraud indicators  
- Profit-based evaluation provides more realistic business value than accuracy metrics  

## 6. Key Contribution
- Reframed fraud detection from an accuracy-driven problem → profit-driven decision system
- Demonstrated that threshold optimisation (0.1) significantly improves financial outcomes
- Highlighted limitations of traditional rule-based systems in dynamic environments

## 7. Business Recommendations
- Implement ML-based fraud detection with threshold = 0.1 in production
- Transition from rule-based to hybrid system (ML + rules) during deployment phase
- Monitor false positives to balance customer experience vs fraud risk
- Continuously retrain model using new transaction data to maintain performance

## 8. Tools & Technologies
- Python  
- DataRobot  
- Machine Learning (Gradient Boosting)  
- Feature Engineering  
- SMOTE (Imbalanced Data Handling)  
- Excel (Profit curve analysis)
