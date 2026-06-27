# Customer Churn Analysis

## Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. This project analyzes customer behavior to identify the key factors that lead to subscription cancellations. Using data preprocessing and exploratory data analysis (EDA), the project uncovers customer behavior patterns and provides actionable recommendations to improve customer retention.

---

# Project Objectives

- Analyze customer activity and engagement.
- Identify the major factors contributing to customer churn.
- Clean and preprocess the dataset.
- Perform exploratory data analysis (EDA).
- Generate business insights.
- Recommend customer retention strategies.

---

# Technologies Used

- Python
- Pandas
- Matplotlib
- CSV Dataset

---

# Dataset Description

The dataset contains the following customer information:

- Customer ID
- Subscription Tenure
- Login Frequency
- Support Contacts
- Churn Status

---

# Project Structure

```text
Customer-Churn-Analysis/
│
├── customer_churn.csv
│   └── Original customer dataset
│
├── cleaned_customer_churn.csv
│   └── Cleaned dataset after preprocessing
│
├── churn_analysis.py
│   └── Python script for customer churn analysis
│
├── requirements.txt
│   └── Required Python libraries
│
├── report.txt
│   └── Project summary and recommendations
│
├── README.md
│   └── Project documentation
│
└── output/
    ├── churn_distribution.png
    ├── login_frequency_analysis.png
    ├── support_contacts_analysis.png
    ├── tenure_analysis.png
    └── correlation_heatmap.png
```

---

# Workflow Structure

```text
Customer Dataset
        │
        ▼
Data Collection
        │
        ▼
Data Cleaning
(Remove Duplicates,
Handle Missing Values,
Validate Records)
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Feature Analysis
(Login Frequency,
Support Contacts,
Customer Tenure)
        │
        ▼
Churn Pattern Identification
        │
        ▼
Business Insights
        │
        ▼
Retention Strategy Recommendations
        │
        ▼
Final Report
```

---

# System Architecture

```text
                    +-------------------------+
                    |   Customer Dataset      |
                    +-------------------------+
                               |
                               ▼
                    +-------------------------+
                    | Data Preprocessing      |
                    |-------------------------|
                    | • Remove Duplicates     |
                    | • Handle Missing Data   |
                    | • Validate Records      |
                    +-------------------------+
                               |
                               ▼
                    +-------------------------+
                    | Exploratory Analysis    |
                    |-------------------------|
                    | • Login Frequency       |
                    | • Customer Tenure       |
                    | • Support Contacts      |
                    +-------------------------+
                               |
                               ▼
                    +-------------------------+
                    | Churn Pattern Detection |
                    +-------------------------+
                               |
                               ▼
                    +-------------------------+
                    | Business Insights       |
                    +-------------------------+
                               |
                               ▼
                    +-------------------------+
                    | Retention Strategies    |
                    +-------------------------+
```

---

# How to Run

## Install Required Libraries

```bash
pip install -r requirements.txt
```

## Execute the Project

```bash
python churn_analysis.py
```

---

# Expected Output

- Cleaned Customer Dataset
- Churn Distribution Analysis
- Customer Behavior Analysis
- Login Frequency Analysis
- Support Contact Analysis
- Customer Tenure Analysis
- Business Insights
- Retention Recommendations

---

# Key Findings

- Customers with low login frequency are more likely to churn.
- Customers who frequently contact customer support have a higher churn rate.
- Customers with shorter subscription durations are more likely to cancel.
- Higher customer engagement leads to better customer retention.

---

# Business Recommendations

- Improve customer onboarding experience.
- Send personalized engagement emails.
- Reward loyal customers with discounts and offers.
- Monitor inactive customers and re-engage them.
- Improve customer support response time.
- Provide proactive retention campaigns before subscription renewal.

---

# Future Scope

- Develop a machine learning model for churn prediction.
- Build an interactive Power BI dashboard.
- Perform customer segmentation.
- Integrate real-time churn monitoring.
- Deploy the model as a web application.

---

# Learning Outcomes

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Customer Behavior Analysis
- Business Intelligence
- Data Visualization
- Python Programming
- Customer Retention Analytics

---

# Author

**Muriki Siddeshwari**

---

# Task ID

**task2**
