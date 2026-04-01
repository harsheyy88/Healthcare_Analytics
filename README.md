# Healthcare_Analytics
Machine learning-based healthcare analytics project for predicting patient outcomes and analyzing medical data.

## Overview

This project focuses on analyzing healthcare data to uncover meaningful patterns and predict patient outcomes using machine learning techniques. It helps in understanding relationships between patient demographics, medical conditions, and treatment results to support data-driven healthcare decisions.


## Objectives

* Analyze healthcare dataset to identify trends and patterns
* Perform data preprocessing and feature engineering
* Build and compare multiple machine learning models
* Evaluate models using performance metrics
* Generate insights for better healthcare decision-makin
  

##  Tech Stack

* **Programming:** Python
* **Libraries:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn, XGBoost


##  Dataset

* Contains patient-related information such as:

  * Age
  * Gender
  * Medical Conditions
  * Test Results
* Used for predicting healthcare outcomes and analysis


##  Workflow

1. Data Collection & Understanding
2. Data Preprocessing (handling missing values, encoding, scaling)
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Model Evaluation


##  Models Used

* Logistic Regression
* Random Forest
* XGBoost


## Results

| Model               | ROC-AUC Score |
| ------------------- | ------------- |
| Logistic Regression | 0.499         |
| Random Forest       | 0.629         |
| XGBoost             | 0.54          |

 **Random Forest performed the best among all models.**


##  Key Insights

* Healthcare data shows non-linear relationships between features
* Random Forest captured patterns better than linear models
* Feature engineering significantly impacts model performance
* 

##  Project Structure

```bash
Healthcare_Analytics/
│── Healthcare analytics.ipynb
│── README.md
│── LICENSE
```

---


##  License

This project is licensed under the MIT License.

