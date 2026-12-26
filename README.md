# E-Commerce Data Cleaning and Sales Analysis

**WeIntern Data Science Internship – Week 1**

## Project Overview
This project focuses on cleaning and analyzing an e-commerce transaction dataset using Python. The objective is to understand sales performance, identify customer purchasing patterns, and create visualizations to present meaningful business insights.

## Dataset
- **Dataset:** UCI Online Retail Dataset
- **Period:** December 2010 – December 2011
- **Original records:** 541,909
- **Records after cleaning:** 536,641

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Project Workflow
1. Loaded and inspected the retail dataset.
2. Identified missing values and duplicate records.
3. Handled missing product descriptions.
4. Removed exact duplicate records.
5. Standardized product descriptions and country names.
6. Calculated transaction amounts.
7. Analyzed sales, products, countries, and customers.
8. Created charts and a dashboard.
9. Prepared the final project report.

## Key Findings
- 5,268 duplicate records were removed.
- 536,641 records remained after cleaning.
- 25,900 distinct invoice numbers were identified.
- DOTCOM POSTAGE was the top revenue-generating product among positive-quantity records.
- PAPER CRAFT, LITTLE BIRDIE had the highest purchased quantity.
- November 2011 recorded the highest monthly net transaction value.
- The United Kingdom had the highest country-level net transaction value.

*Note: Revenue and order KPIs are preliminary net transaction measures and include retained negative transactions. They should not be interpreted as completed-sales-only figures.*

## Repository Structure
```text
week-1/
├── notebooks/
│   └── week1_analysis.ipynb
├── outputs/
│   ├── charts/
│   ├── dashboard/
│   ├── missing_values_report.csv
│   └── sales_kpi_summary.csv
├── reports/
│   └── WeIntern_Week1_Report.pdf
├── README.md
└── requirements.txt
```

## How to Run the Project
1. Clone or download this repository.
2. Install the required Python libraries:
   `pip install -r requirements.txt`
3. Open the notebook using Jupyter Notebook or Visual Studio Code.
4. Update the dataset path to point to your local copy of the UCI Online Retail dataset.
5. Run the notebook cells from top to bottom.

## Author
**Janhavi Patil**

Data Science Intern – WeIntern
