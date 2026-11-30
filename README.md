
import os
import zipfile

folder = "Banking-Loan-Risk-Analytics"

os.makedirs(folder + "/data", exist_ok=True)
os.makedirs(folder + "/sql", exist_ok=True)

# 1. DATASET
csv_data = """loan_id,customer_age,gender,employment_type,annual_income,loan_amount,interest_rate,credit_score,loan_term,loan_purpose,loan_status
1001,25,Male,Salaried,350000,100000,12.5,650,36,Personal,Fully Paid
1002,32,Female,Salaried,550000,200000,10.5,750,48,Home,Fully Paid
1003,45,Male,Self Employed,400000,300000,15,580,60,Business,Default
1004,29,Female,Salaried,300000,150000,13.5,620,36,Personal,Default
1005,40,Male,Salaried,800000,400000,9.5,780,60,Home,Fully Paid
1006,35,Female,Self Employed,450000,250000,14,600,48,Business,Default
1007,28,Male,Salaried,500000,180000,11,700,36,Education,Fully Paid
1008,50,Male,Self Employed,600000,350000,16,550,60,Business,Default
1009,31,Female,Salaried,650000,220000,10,760,48,Home,Fully Paid
1010,27,Male,Salaried,280000,120000,15.5,590,36,Personal,Default
1011,42,Female,Salaried,750000,300000,9,790,60,Home,Fully Paid
1012,38,Male,Self Employed,350000,200000,14.5,610,48,Business,Default
1013,33,Female,Salaried,480000,180000,11.5,710,36,Education,Fully Paid
1014,55,Male,Self Employed,300000,250000,17,520,60,Personal,Default
1015,30,Female,Salaried,600000,200000,10.5,740,48,Home,Fully Paid
1016,46,Male,Salaried,700000,350000,12,680,60,Business,Fully Paid
1017,26,Female,Salaried,320000,140000,14,630,36,Personal,Default
1018,39,Male,Self Employed,550000,280000,13,690,48,Business,Fully Paid
1019,34,Female,Salaried,450000,160000,11,720,36,Education,Fully Paid
1020,48,Male,Self Employed,380000,300000,16.5,560,60,Business,Default
"""

with open(folder + "/data/loan_data.csv", "w") as f:
    f.write(csv_data)

# 2. SQL QUERIES
sql_data = """
CREATE TABLE loan_data (
    loan_id INT PRIMARY KEY,
    customer_age INT,
    gender VARCHAR(10),
    employment_type VARCHAR(30),
    annual_income DECIMAL(12,2),
    loan_amount DECIMAL(12,2),
    interest_rate DECIMAL(5,2),
    credit_score INT,
    loan_term INT,
    loan_purpose VARCHAR(30),
    loan_status VARCHAR(20)
);

-- Total loans
SELECT COUNT(*) AS total_loans FROM loan_data;

-- Total loan amount
SELECT SUM(loan_amount) AS total_amount FROM loan_data;

-- Average loan amount
SELECT AVG(loan_amount) AS average_amount FROM loan_data;

-- Defaulted loans
SELECT COUNT(*) AS defaulted_loans
FROM loan_data
WHERE loan_status = 'Default';

-- Default rate
SELECT ROUND(
    100.0 * SUM(CASE WHEN loan_status = 'Default'
    THEN 1 ELSE 0 END) / COUNT(*), 2
) AS default_rate
FROM loan_data;

-- Loan status analysis
SELECT loan_status, COUNT(*)
FROM loan_data
GROUP BY loan_status;

-- Default by gender
SELECT gender,
COUNT(*) AS total_loans,
SUM(CASE WHEN loan_status = 'Default'
THEN 1 ELSE 0 END) AS defaults
FROM loan_data
GROUP BY gender;

-- Default by employment type
SELECT employment_type,
COUNT(*) AS total_loans,
SUM(CASE WHEN loan_status = 'Default'
THEN 1 ELSE 0 END) AS defaults
FROM loan_data
GROUP BY employment_type;

-- Loan purpose analysis
SELECT loan_purpose,
COUNT(*) AS total_loans,
SUM(loan_amount) AS total_amount
FROM loan_data
GROUP BY loan_purpose;

-- Low credit score customers
SELECT *
FROM loan_data
WHERE credit_score < 600;

-- High-value loans
SELECT *
FROM loan_data
WHERE loan_amount > 250000;

-- Average interest rate
SELECT loan_status, AVG(interest_rate)
FROM loan_data
GROUP BY loan_status;

-- High-risk customers
SELECT *
FROM loan_data
WHERE credit_score < 600
AND loan_status = 'Default';

-- Average income by loan status
SELECT loan_status, AVG(annual_income)
FROM loan_data
GROUP BY loan_status;

-- Loan purpose default analysis
SELECT loan_purpose,
SUM(CASE WHEN loan_status = 'Default'
THEN 1 ELSE 0 END) AS defaults
FROM loan_data
GROUP BY loan_purpose;
"""

with open(folder + "/sql/loan_analysis.sql", "w") as f:
    f.write(sql_data)

# 3. README
readme = """# Banking Loan Risk Analytics

## Project Overview
This project analyzes banking loan data to identify
risky customers and understand loan default patterns.

## Objectives
- Analyze loan applications
- Calculate default rates
- Identify high-risk borrowers
- Analyze customer credit scores
- Understand loan purpose trends

## Technologies
- Python
- SQL
- Pandas
- Power BI
- Matplotlib
- Seaborn

## Dataset
The project uses 20 synthetic banking loan records.

## SQL Analysis
- Total loan applications
- Total loan amount
- Default rate
- Loan status analysis
- Customer risk analysis
- Loan purpose analysis

## Project Structure
Banking-Loan-Risk-Analytics/
    data/loan_data.csv
    sql/loan_analysis.sql
    README.md
    requirements.txt

## Future Improvements
- Python EDA
- Machine Learning
- Power BI dashboard
- Credit risk prediction

## Disclaimer
Educational project using synthetic data.
Not intended for real lending decisions.
"""

with open(folder + "/README.md", "w") as f:
    f.write(readme)

# 4. REQUIREMENTS
requirements = """pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
"""

with open(folder + "/requirements.txt", "w") as f:
    f.write(requirements)

# 5. CREATE ZIP
with zipfile.ZipFile(
    folder + ".zip", "w", zipfile.ZIP_DEFLATED
) as zip_file:
    for root, dirs, files in os.walk(folder):
        for file in files:
            path = os.path.join(root, file)
            zip_file.write(path, path)

print("All project files created successfully!")
print("ZIP file:", folder + ".zip")

# Download ZIP in Google Colab
from google.colab import files
files.download(folder + ".zip")
