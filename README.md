#  Machine Learning for Customer Churn Prediction & Profit Optimization
#### Python • DataRobot • Machine Learning • Predictive Modeling  • R


## 1. Project Overview
- This project builds a machine learning model to detect fraudulent credit card transactions and optimize business profit.
- Instead of focusing only on prediction accuracy, the analysis incorporates a profit-based evaluation framework, comparing the machine learning model against the bank’s existing rule-based system.
- The model identifies high-risk transactions and supports operational decisions (e.g., suspending accounts), resulting in a significant improvement in financial performance.

### 🛠 Tools & Technologies
- Python  
- DataRobot  
- Machine Learning (Gradient Boosting)  
- Feature Engineering  
- SMOTE (Imbalanced Data Handling)  
- Excel (Profit curve analysis)
  
---
## 2. Business Context
- A bank aims to improve its fraud detection system. The current approach relies on rule-based account status classification, which may fail to detect fraud early and reduce financial losses.
- The objective is to develop a predictive model that enhances fraud detection while maximizing profit by balancing fraud prevention and operational costs.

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
- Model: Light Gradient Boosted Trees (DataRobot)  
- Class imbalance handling: SMOTE  
- Model selection via cross-validation and leaderboard ranking  

#### Evaluation Approach
- Profit-based evaluation instead of accuracy  
- Threshold optimization based on profit curve  
- Optimal threshold: **0.1**

---

## 4. Key Results
- ML model significantly outperformed baseline rule-based system  
- Profit increased from **~$334K → ~$570K (test set)**  
- Estimated annual profit: **~$1.43M**  
- Improved fraud detection while controlling false positives  

---

## 5. Key Insights
- Fraud detection improves when combining behavioral patterns and transaction context  
- First-time transactions carry significantly higher fraud risk  
- Geographic distance and purchase frequency are strong fraud indicators  
- Profit-based evaluation provides more realistic business value than accuracy metrics  

## 6. Conclusion
This project focuses on applying machine learning in a real-world business setting, emphasizing financial impact and decision-making rather than purely technical performance.
