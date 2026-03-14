### Healthcare-Patient-Analytics
Healthcare Patient Analytics Dashboard built using SQL, Python (Pandas), and Power BI to analyze hospital admissions, department workload, patient demographics, and healthcare performance metrics.

### Healthcare Patient Analytics Dashboard
Project Overview

This project analyzes hospital patient data to understand patient distribution, hospital performance, and healthcare operational metrics. The goal is to transform raw healthcare data into meaningful insights using SQL, Python, and Power BI.

The dashboard provides a visual overview of patient admissions, department workload, hospital branch performance, doctor activity, and patient demographics.

Tools Used

Python
Pandas
SQL (MySQL)
Power BI

Project Workflow

Raw Dataset → SQL Analysis → Python Data Cleaning → Power BI Dashboard

1 Data Extraction

The dataset contains information about:
Patient ID
Age
Gender
Department
Doctor
Hospital Branch
Admission Date
Discharge Date
Treatment Cost

2 Data Cleaning (Python)

Data cleaning was performed using Python and Pandas.

Steps included:
Removing duplicates
Handling missing values
Creating calculated columns
Exporting cleaned dataset for analysis

Clean dataset used in dashboard:

data/healthcare_cleaned.csv

3 SQL Analysis

SQL was used to perform exploratory analysis including:

Total patients by department
Total treatment cost
Average hospital stay
Patient distribution by hospital branch

4 Power BI Dashboard

An interactive dashboard was built to visualize healthcare insights.

Dashboard includes:

KPIs
Total Patients
Total Treatment Cost
Average Treatment Cost
Average Hospital Stay

Visualizations
Patients by Department
Patients by Hospital Branch
Patients by Doctor
Monthly Patient Admissions
Patient Age Distribution

Key Insights

Pediatrics department has the highest patient volume among departments.

Hyderabad hospital branch records the highest number of patient admissions.

Average patient hospital stay is approximately 5 days.

Patient admissions show noticeable variation across different months.

Project Structure

Healthcare-Analytics

data
 healthcare_dataset.csv
 healthcare_cleaned.csv

python
 healthcare_cleaning.ipynb

powerbi
 healthcare_dashboard.pbix

docs
 dashboard.png

README.md

Dashboard Preview

The final Power BI dashboard can be found in the docs folder.

docs/dashboard.png

Author

Mohit Choudhary
LinkedIn: https://www.linkedin.com/in/mohitchoudhary2004
