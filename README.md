# Customer Segmentation Using RFM Analysis

## Project Overview

This project focuses on customer segmentation using **RFM (Recency, Frequency, and Monetary) Analysis** to understand customer purchasing behaviour and identify valuable customer groups.

Python was used to perform data cleaning, data processing, RFM calculations, customer scoring, segmentation, and exploratory data analysis.

The project also explores customer spending patterns based on age groups and marital status to generate meaningful business insights.

## Objectives

- Analyze customer purchasing behaviour.
- Calculate Recency, Frequency, and Monetary values.
- Assign RFM scores to customers.
- Identify different customer segments.
- Analyze customer distribution across age groups.
- Understand spending patterns based on age and marital status.
- Generate visual insights to support business decisions.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Description

The project uses two datasets:

**1. Customer Master Data**
- CustomerID
- Gender
- Age
- JoinDate
- MaritalStatus

**2. Customer Transactions Data**
- CustomerID
- TransactionDate
- TransactionAmount

## Project Workflow

### 1. Data Loading and Exploration
- Imported customer and transaction datasets.
- Examined dataset structures and data types.
- Explored customer gender distribution.

### 2. Data Cleaning and Preprocessing
- Converted date columns into datetime format.
- Identified valid customer transactions.
- Removed transactions associated with unknown customers.
- Combined customer and transaction datasets.

### 3. RFM Calculation

Calculated three important customer metrics:

- **Recency:** Number of days since the customer's last transaction.
- **Frequency:** Total number of transactions made by the customer.
- **Monetary:** Total amount spent by the customer.

### 4. RFM Scoring

Assigned scores from 1 to 5 based on predefined business rules.

- Recency: Lower recency receives a higher score.
- Frequency: Higher transaction frequency receives a higher score.
- Monetary: Higher spending receives a higher score.

### 5. Customer Segmentation

Customers were classified into the following groups:

- Champions
- Loyal Customers
- Potential Loyalist
- At Risk
- Lost
- Big Spenders
- Others

### 6. Exploratory Data Analysis

Performed additional analysis to understand:

- Customer distribution across different segments.
- Customer segmentation by age brackets.
- Average and median spending across age groups.
- Total spending by marital status.
- Spending distribution using box plots.

## Key Visualizations

The project includes:
- Customer Segment Distribution.
- Age Bracket Distribution by Customer Segment.
- Average Customer Spending by Age Group.
- Spending Distribution by Age Group.
- Average Customer Spending by Marital Status.
- Spending Distribution by Marital Status.

## Business Applications

The analysis can help businesses:

- Identify high-value customers.
- Understand customer purchasing behaviour.
- Identify customers who may be at risk of leaving.
- Develop targeted marketing campaigns.
- Improve customer retention strategies.
- Understand demographic spending patterns.

## How to Run This Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Place the two CSV datasets in the appropriate data directory.
5. Update the dataset file paths in the notebook.
6. Run the notebook cells sequentially.

## Author

**Deepakjyoti Rout**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

