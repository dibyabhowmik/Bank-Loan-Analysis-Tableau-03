# Bank Loan Analysis

## Project Overview

**Bank Loan Analysis** is a Tableau-based financial and lending portfolio analysis project using a bank loan dataset. The project examines loan distribution, funding performance, repayment status, borrower characteristics, loan grades, verification status, and geographical lending patterns.

The dataset contains **39,717 loan records and 20 columns**, covering loan amounts, funded amounts, interest rates, annual income, debt-to-income ratios, employment length, loan purposes, borrower homeownership, and loan status.

The project uses **17 individual worksheets and 6 dashboards** to analyze loan portfolio performance, including a Main Dashboard and five KPI Detail Analysis dashboards.

## Objectives

1. Analyze the overall loan amount and funding performance.
2. Examine loan distribution across different grades and sub-grades.
3. Analyze revolving balances across loan grades.
4. Compare loan amounts across different homeownership categories.
5. Identify the most common purposes for taking loans.
6. Examine loan distribution across different geographical locations.
7. Analyze loan status and repayment patterns.
8. Compare verified, source-verified, and non-verified loan payments.
9. Examine quarterly and yearly loan amount trends.
10. Analyze the relationship between borrower characteristics and lending patterns.
11. Develop interactive dashboards to monitor key loan portfolio metrics.

## Tools & Techniques Used

- Tableau Public
- Bank Loan Dataset (CSV)
- Data exploration and analysis
- Data aggregation and grouping
- Calculated fields
- KPI development
- Sorting and filtering
- Geographic visualization
- Date-based analysis
- Bar charts
- Area charts
- Geographic maps
- Comparative visualizations
- Dashboard design
- Interactive business analysis

## Data Preparation & Process

The original dataset contains 39,717 loan records and 20 columns. It includes borrower information, loan characteristics, funding details, and repayment status.

The analysis primarily uses the following fields:

- **Addr State:** Borrower's geographical location.
- **Emp Length:** Borrower's employment experience.
- **Grade:** Loan credit grade.
- **Home Ownership:** Borrower's homeownership status.
- **Id:** Unique loan identifier.
- **Issue D:** Loan issue date.
- **Loan Status:** Current repayment or loan status.
- **Member Id:** Borrower identification number.
- **Purpose:** Purpose for which the loan was taken.
- **Sub Grade:** Detailed loan classification.
- **Term:** Loan repayment period.
- **Verification Status:** Borrower income verification category.
- **Zip Code:** Borrower's postal code.
- **Annual Inc:** Borrower's annual income.
- **Dti:** Debt-to-income ratio.
- **Funded Amnt:** Amount funded by the lending institution.
- **Funded Amnt Inv:** Amount funded by investors.
- **Installment:** Monthly loan installment.
- **Int Rate:** Loan interest rate.
- **Loan Amnt:** Original loan amount.

The dataset was explored using different dimensions and measures to understand lending patterns and portfolio distribution.

The project was organized into individual worksheets covering loan amounts, revolving balances, verification status, loan purposes, geographical distribution, homeownership, and yearly and quarterly trends.

## Dashboard Development

Six dashboards were developed by combining individual worksheets and KPI visualizations.

### Dashboard 1 — Main Dashboard

**The dashboard combines:**

- Total Loan Amount
- Total Funded Amount
- Total Investment Amount
- Total State Count
- Loan Amount Analysis
- Revolving Balance Analysis
- Total Payment Analysis
- Loan Purpose Analysis
- State-wise Loan Analysis
- Homeownership Analysis

### Dashboard 2 — KPI 1 Detail Analysis

**The dashboard combines:**

- Year-wise Loan Amount
- Quarter-wise Loan Amount
- Loan Status Comparison
- Yearly and Quarterly Lending Trends

### Dashboard 3 — KPI 2 Detail Analysis

**The dashboard combines:**

- Grade-wise Revolving Balance
- Sub-grade-wise Revolving Balance
- Average Revolving Balance by Grade and Sub-grade

### Dashboard 4 — KPI 3 Detail Analysis

**The dashboard combines:**

- Total Payment by Verification Status
- Verified vs Non-Verified Payment Analysis
- Payment Distribution by Verification Category

### Dashboard 5 — KPI 4 & 5 Detail Analysis

**The dashboard combines:**

- Purpose of Loan
- State-wise Total Loan Amount Count
- State-wise Loan Status Distribution

### Dashboard 6 — KPI 6 Detail Analysis

**The dashboard combines:**

- Homeownership-wise Loan Amount
- Year-wise Homeownership vs Last Payment Date Analysis

## Key Insights

1. **Total Loan Amount:** The dataset contains approximately **$445.60 million** in total loan amounts across 39,717 records.

2. **Total Funded Amount:** The lending institution funded approximately **$434.81 million**, while the total amount funded by investors was approximately **$412.96 million**.

3. **Loan Status:** Fully Paid loans account for approximately **82.96%** of all records, while Charged Off loans account for 14.17% and Current loans account for 2.87%.

4. **Loan Grades:** Grade B represents the largest share of loans, with 12,020 records, followed by Grade A with 10,085 records and Grade C with 8,098 records.

5. **Loan Purpose:** Debt Consolidation is the most common loan purpose, accounting for 18,641 records and approximately **$236.65 million** in loan amounts.

6. **Geographical Distribution:** California has the highest number of loan records, with 7,099 loans and approximately **$80.36 million** in total loan amounts, followed by New York and Florida.

7. **Homeownership:** Borrowers with RENT status account for 18,899 loans, while MORTGAGE holders account for 17,659 loans. Mortgage holders represent the highest total loan amount among the homeownership categories.

8. **Loan Term:** Approximately 73.26% of loans have a 36-month repayment term, while 26.74% have a 60-month repayment term.

9. **Loan Issuance Trends:** Loan issuance increased substantially over the analyzed period. The dataset records 21,656 loans in 2011, compared with 11,532 in 2010.

10. **Interest Rates by Grade:** Average interest rates increase progressively across loan grades, from approximately 7.34% for Grade A to 21.40% for Grade G.

11. **Borrower Financial Profile:** The average annual income of borrowers is approximately **$68,969**, while the average debt-to-income ratio is approximately 13.32%.

Overall, the project demonstrates how Tableau can be used to analyze lending operations, monitor loan portfolio performance, understand borrower characteristics, and identify patterns in loan distribution and repayment status.

The dashboards provide a structured view of financial and geographical lending metrics, supporting data-driven analysis of loan portfolios.
