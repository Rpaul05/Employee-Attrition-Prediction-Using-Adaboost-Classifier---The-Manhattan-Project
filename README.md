# 📊 Employee Attrition Prediction – Analytics Avengers

### Exploratory Data Analysis | Statistical Analysis | Machine Learning | AdaBoost

---

## 🎯 The Mission Briefing

This project focuses on analyzing employee attrition using the IBM HR Analytics dataset to uncover patterns associated with employee turnover and develop a machine learning model for predicting attrition.

Our mission was to transform raw HR data into meaningful insights by investigating employee demographics, compensation, job satisfaction, workplace conditions, career progression, and tenure patterns.

Through comprehensive Exploratory Data Analysis (EDA), statistical investigation, data preprocessing, class imbalance handling, and machine learning, we aim to identify potential attrition risks and provide actionable recommendations to support employee retention strategies.

---

## 🎯 Project Overview

### Challenge Objectives

- **Primary Goal:** Analyze employee data and develop a binary classification model to predict employee attrition.
- **Business Focus:** Identify factors associated with employee turnover and recommend strategies for improving employee retention.
- **Technical Deliverables:** Comprehensive EDA, statistical analysis, feature engineering, data preprocessing, machine learning model development, evaluation, and business recommendations.

### Dataset Information

| Attribute | Description |
|---|---|
| Domain | Human Resource Analytics |
| Dataset | IBM HR Analytics Employee Attrition |
| Total Records | 1,470 employees |
| Total Attributes | 35 columns |
| Target Variable | Attrition |
| Problem Type | Binary Classification |
| Positive Class | Employee Left (Yes → 1) |
| Negative Class | Employee Stayed (No → 0) |

The dataset contains employee demographics, job characteristics, compensation, satisfaction ratings, workplace conditions, and career progression information.

---

# 🔍 Analysis Framework – 5 Phase Approach

## 📋 Phase 1: Data Foundation & Quality Assessment

**Objective:** Establish data reliability and understand the dataset structure.

### Key Activities

- Dataset loading and initial exploration
- Identification of numerical and categorical features
- Data type inspection
- Missing value assessment
- Duplicate record verification
- Descriptive statistical analysis
- Identification of constant and non-informative features

### Key Findings

- Dataset contains **1,470 records and 35 attributes**.
- No missing values were identified.
- No duplicate records were identified.
- `EmployeeCount`, `Over18`, and `StandardHours` are constant features.
- `EmployeeNumber` is a unique identifier and does not provide meaningful predictive information.

**Deliverables:** Clean, understood, and analysis-ready dataset.

---

## 📊 Phase 2: Descriptive Intelligence Gathering

**Objective:** Understand employee distributions, workforce characteristics, and attrition patterns.

### Key Activities

- Attrition distribution analysis
- Numerical feature distribution analysis
- Categorical feature frequency analysis
- Satisfaction rating analysis
- Compensation distribution analysis
- Tenure and career progression analysis
- Outlier identification
- Correlation analysis

### Key Findings

- **83.9%** of employees stayed, while **16.1%** left.
- The dataset exhibits significant class imbalance.
- Monthly income and several tenure-related variables are right-skewed.
- Employees are concentrated in a few departments and job roles.
- Most employees report moderate-to-high satisfaction ratings.
- Performance ratings show limited variability.

**Deliverables:** Comprehensive descriptive statistics and visual summaries of workforce characteristics.

---

## 🔍 Phase 3: Advanced Pattern Recognition

**Objective:** Investigate relationships between employee characteristics and attrition.

### Key Activities

- Attrition analysis across job roles and departments
- Compensation versus attrition analysis
- Overtime-related attrition analysis
- Satisfaction and engagement analysis
- Age and tenure segmentation
- Business travel analysis
- Marital status comparisons
- Multivariate risk-pattern investigation

### Key Findings

| Insight | Observation |
|---|---|
| Overtime | Approximately 30.5% attrition among overtime employees versus 10.4% among non-overtime employees |
| Age | Employees aged 25 or below exhibit approximately 35.8% attrition |
| Early Tenure | First-year employees exhibit approximately 34.9% attrition |
| Job Role | Sales Representatives exhibit approximately 39.8% attrition |
| Business Travel | Frequent travelers exhibit approximately 24.9% attrition |
| Job Involvement | Employees with the lowest job involvement exhibit approximately 33.7% attrition |
| Work-Life Balance | Employees with the lowest work-life balance exhibit approximately 31.2% attrition |
| Stock Options | Employees without stock options exhibit approximately 24.4% attrition |

**Deliverables:** Advanced analytical insights supported by visualizations, segment comparisons, and statistical observations.

---

## 🎯 Phase 4: Special Operations – Statistical & Tenure Deep Dive

**Objective:** Investigate employee lifecycle patterns, statistical relationships, and high-risk combinations.

### Key Activities

- Tenure-based attrition analysis
- Career progression analysis
- Age versus tenure investigation
- Years with current manager analysis
- Years in current role analysis
- IQR-based outlier detection
- Statistical significance investigation
- Correlation and multicollinearity analysis
- Combined risk-factor analysis

### Key Findings

- Attrition is concentrated during the early stages of employment.
- Approximately **43% of employees who left had departed within their first two years**.
- Employees with zero years under their current manager exhibited approximately 32.3% attrition.
- Employees with zero years in their current role exhibited approximately 29.9% attrition.
- Younger employees with shorter tenure showed elevated attrition patterns.
- The combination of younger age, short tenure, and overtime was associated with particularly high attrition.
- Strong correlation exists between JobLevel and MonthlyIncome, along with correlations across tenure-related variables.

**Deliverables:** Tenure-based insights, outlier analysis, statistical observations, and employee risk-segment findings.

---

## 🤖 Phase 5: The Final Briefing – Machine Learning & Strategic Recommendations

**Objective:** Develop a predictive model and convert analytical findings into actionable retention strategies.

### Key Activities

- Feature-target separation
- Removal of non-informative columns
- Stratified train-test split
- Categorical encoding using One-Hot Encoding
- Training data balancing using SMOTE
- AdaBoost classifier implementation
- Classification performance evaluation
- Confusion matrix analysis
- ROC-AUC evaluation
- Feature importance analysis
- Strategic recommendation development

### Machine Learning Model

**AdaBoost Classifier – Adaptive Boosting**

AdaBoost is an ensemble learning algorithm that combines multiple weak learners into a stronger predictive classifier.

The algorithm trains learners sequentially, giving greater emphasis to observations misclassified by previous learners.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | AdaBoost Classifier |
| Weak Learner | Decision Tree Classifier |
| Maximum Tree Depth | 1 |
| Number of Estimators | 200 |
| Learning Rate | 1.0 |
| Random State | 1 |

### Class Imbalance Handling

The dataset contains significantly fewer employees who left than employees who stayed.

To address this imbalance, **SMOTE (Synthetic Minority Oversampling Technique)** was applied exclusively to the training dataset.

| Class | Before SMOTE | After SMOTE |
|---|---:|---:|
| Stayed (0) | 924 | 924 |
| Left (1) | 178 | 924 |
| Total | 1,102 | 1,848 |

The test dataset was kept untouched to evaluate the model on the original class distribution.

### Model Evaluation

| Metric | Score |
|---|---:|
| Accuracy | **87%** |
| Precision – Attrition | 60% |
| Recall – Attrition | 63% |
| F1-Score – Attrition | 61% |
| Macro F1-Score | 77% |
| Weighted F1-Score | 87% |
| ROC-AUC | **0.8467** |

### Model Interpretation

- The model achieves **87% overall accuracy** on the test dataset.
- The ROC-AUC score of **0.8467** demonstrates good ability to distinguish between employees who stayed and employees who left.
- Attrition recall of 63% indicates that the model identifies approximately 63% of actual employee departures in the test data.
- Attrition precision of 60% indicates that approximately 60% of employees predicted to leave actually left.

Since attrition is the minority class, accuracy alone is insufficient. Precision, recall, F1-score, and ROC-AUC were considered for a more balanced assessment.

**Deliverables:** A baseline AdaBoost model, evaluation report, confusion matrix, feature importance analysis, and strategic HR recommendations.

---

# 📈 Key Findings & Insights

## 🎯 Employee Attrition Insights

- Identified substantial imbalance between employees who stayed and employees who left.
- Discovered higher attrition among younger employees.
- Identified the first years of employment as a critical retention period.
- Highlighted overtime as a major attrition-associated factor.
- Found elevated attrition among certain job roles, particularly Sales Representatives.

## 🏢 Workplace & Job Characteristics

- Investigated the influence of job involvement, work-life balance, and satisfaction.
- Identified relationships between business travel and attrition.
- Examined department-wise and job-role-wise employee turnover.
- Investigated manager and role transition patterns.

## 💰 Compensation & Career Progression

- Analyzed monthly income and salary distribution.
- Investigated compensation differences between employees who stayed and left.
- Examined stock option levels and attrition.
- Identified relationships among job level, income, and tenure.

## ⏳ Tenure & Employee Lifecycle

- Identified attrition concentration during the early employment period.
- Investigated years in the current role and years with current manager.
- Examined employee career progression and tenure-related patterns.
- Identified high-risk combinations involving age, tenure, and overtime.

## 🤖 Predictive Analytics

- Developed an AdaBoost-based binary classifier.
- Addressed class imbalance through SMOTE.
- Evaluated predictive performance using multiple metrics.
- Generated feature importance values to understand model behavior.

---

# 🛠️ Technical Implementation

## Technologies Used

### Core Libraries

```python
pandas
numpy
matplotlib
seaborn
scipy
```

### Machine Learning & Analysis

```python
scikit-learn
imbalanced-learn
```

### Development Environment

```python
Jupyter Notebook
Python
```

---

## 📁 Project Structure

```text
Employee-Attrition-Prediction/
│
├── Employee_Attrition_AdaBoost_Analytics_avengers.ipynb
├── README.md
├── requirements.txt
│
└── data/
    └── HR_Employee_Attrition.csv
```

---

# 📊 Analysis Methodology

### Statistical Rigor

Analytical findings were supported by descriptive statistics, comparisons, and statistical investigation wherever applicable.

### Visualization-First Approach

Visualizations were used to identify patterns, distributions, outliers, relationships, and differences across employee segments.

### Business-Focused Analysis

Each major analytical finding was connected to potential HR implications and employee retention strategies.

### Responsible Machine Learning

- Stratified splitting to preserve class proportions.
- Preprocessing fitted on training data.
- SMOTE applied only to the training dataset.
- Independent test set retained for model evaluation.
- Multiple metrics used rather than relying only on accuracy.

### Reproducible Analysis

The notebook is structured into logical sections with documented methodology, interpretations, and visual outputs.

---

# 🎯 Strategic Recommendations Summary

## Priority 1 – Immediate Actions (0–30 Days)

### High-Risk Employee Monitoring

- Identify employees with combinations of risk factors.
- Develop structured employee feedback mechanisms.
- Use predictive insights as an early-warning support system rather than an automatic decision tool.

### Overtime & Workload Management

- Review departments and roles with excessive overtime.
- Monitor employee workload and burnout risk.
- Improve workload distribution and staffing.

## Priority 2 – Short-Term Initiatives (1–3 Months)

### Early-Career Retention Program

- Strengthen onboarding and mentorship.
- Provide structured career guidance.
- Improve support during the first 24 months of employment.

### Compensation & Career Development Review

- Evaluate entry-level compensation.
- Review promotion pathways.
- Investigate attrition in high-risk job roles, particularly Sales Representatives.

## Priority 3 – Long-Term Strategy (3–12 Months)

### Employee Engagement & Manager Development

- Improve employee involvement.
- Strengthen manager-employee relationships.
- Promote employee recognition and training.

### Work-Life Balance & Retention Initiatives

- Explore flexible working arrangements where feasible.
- Review frequent business travel.
- Improve employee satisfaction and workplace support.

---

# 📌 Key Performance Indicators

## Business Metrics

- Overall Employee Attrition Rate
- Department-Wise Attrition Rate
- Job-Role-Wise Attrition Rate
- First-Year Employee Attrition Rate
- Employee Retention Rate
- Employee Satisfaction Score
- Overtime Participation Rate
- High-Risk Employee Retention

## Model Metrics

- Attrition Recall
- Attrition Precision
- Attrition F1-Score
- ROC-AUC
- Confusion Matrix
- Model Performance Across Different Employee Segments

*These KPIs are proposed for future monitoring and do not represent achieved business improvements.*

---

# 🚀 Getting Started

## Prerequisites

Python 3.8 or higher is recommended.

```bash
python --version
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Employee-Attrition-Prediction.git
```

### Navigate to the Project Directory

```bash
cd Employee-Attrition-Prediction
```

### Install Required Packages

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn imbalanced-learn jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
Employee_Attrition_AdaBoost_Analytics_avengers.ipynb
```

Run the notebook cells sequentially to reproduce the analysis.

---

# 📋 Analysis Execution Guide

| Step | Analysis |
|---|---|
| 1 | Import libraries and dataset |
| 2 | Perform data understanding and quality checks |
| 3 | Conduct descriptive statistical analysis |
| 4 | Perform univariate and bivariate EDA |
| 5 | Conduct multivariate and tenure-based analysis |
| 6 | Perform statistical investigations and outlier analysis |
| 7 | Engineer features and preprocess the dataset |
| 8 | Apply stratified train-test splitting |
| 9 | Encode categorical variables |
| 10 | Apply SMOTE to training data |
| 11 | Train the AdaBoost classifier |
| 12 | Evaluate model performance |
| 13 | Analyze feature importance |
| 14 | Develop strategic HR recommendations |

---

# 🤝 Contributing

### Team Collaboration Guidelines

- **Collaborative Analysis:** Analytical tasks divided among team members.
- **Code Review:** Review preprocessing, analytical logic, and model implementation.
- **Documentation:** Findings and interpretations documented alongside analysis.
- **Reproducibility:** Maintain a structured notebook and consistent methodology.
- **Quality Assurance:** Validate observations, metrics, and conclusions before final reporting.

---

# 🏆 Acknowledgments

- **IBM HR Analytics Dataset** – For providing the employee attrition dataset used in this analysis.
- **Analytics Avengers** – For collaborative effort, analysis, visualization, documentation, and implementation.
- **Open-Source Python Community** – For the tools and libraries supporting data science and machine learning.

---

# 📄 Disclaimer

This project is intended for educational, analytical, and research purposes.

The findings are based on a historical dataset and should not be interpreted as causal relationships or direct predictions of an individual's employment decisions.

Machine learning predictions should not be used as the sole basis for employment-related decisions. Responsible use, transparency, fairness, and human oversight are essential.

---

# 🎯 Executive Summary

The Analytics Avengers conducted a comprehensive Exploratory Data Analysis and developed a baseline machine learning model to investigate employee attrition using the IBM HR Analytics dataset.

The analysis identified key attrition-associated patterns involving overtime, early-career tenure, employee age, job role, business travel, job involvement, work-life balance, and compensation-related factors.

A baseline AdaBoost classifier was trained using SMOTE-balanced training data and achieved **87% accuracy with a ROC-AUC score of 0.8467** on the independent test dataset.

The project demonstrates how data analysis, statistical investigation, and machine learning can be integrated to transform HR data into meaningful insights and support proactive employee retention strategies.

**Result:** An end-to-end data analytics and machine learning workflow delivering actionable employee attrition insights and a baseline predictive model.

---

### Generated by Analytics Avengers 🚀
