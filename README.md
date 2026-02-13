# Module 2 Zindi Challenge - Loan Default Prediction

## Exploratory Data Analysis (EDA)

---

## Project Overview

This project is a comprehensive Exploratory Data Analysis (EDA) of the **Zindi Loan Default Prediction Challenge** dataset. The analysis focuses on understanding loan default patterns by examining three main datasets: client demographics, loan performance, and previous loan history.

---

## Completed Tasks

### 1. Data Loading

- Downloaded and organized datasets (Train datasets in `./Data/TrainData/`)
-  Successfully loaded three CSV files:
  - `traindemographics.csv` - Client demographic information
  - `trainperf.csv` - Loan performance information
  - `trainprevloans.csv` - Historical previous loan data

### 2. Data Exploration with Pandas

- **Loaded traindemographics dataset:**

  - Dataset shape: Explored structure and dimensions
  - Viewed first few rows with `.head()`
  - Inspected data types with `.dtypes`
  - Generated summary statistics with `.describe()`
  - Checked dataset information with `.info()`
- **Loaded trainperf dataset:**

  - Analyzed loan performance records
  - Examined good/bad flag categories with `.value_counts()`
  - Reviewed all statistical measures
-  **Loaded trainprevloans dataset:**

  - Analyzed historical loan data
  - Evaluated data structure and content

### 3.  Missing Data Handling

- **Identified missing values** using `.isnull()` and calculated percentages
- **Dropped problematic columns:**

  - `bank_branch_clients` - Over 50% missing
  - `level_of_education_clients` - Over 50% missing
  - `referredby` (from performance and previous loans data) - Missing values
- **Handled missing values through imputation:**

  - Filled `employment_status_clients` missing values with mode value
  - Justified strategy: Mode filling is appropriate for categorical variables

### 4. Data Wrangling

- **Feature Engineering - Traindemographics:**

  - Created `age` column by calculating days between birthdate and today, converted to years
  - Created `age_employment_status` combination column for cross-tabulation analysis
  - Dropped unnecessary `birthdate` column after age calculation
  - Used `.groupby()` to aggregate age and employment status combinations
- **Feature Engineering - Trainperf:**

  - Created `daily_installment` = totaldue / termdays
  - Created `interest_amount` = totaldue - loanamount (total interest paid)
  - Created `interest_amount_term_days` = interest_amount / termdays
  - Grouped data by `interest_amount_term_days` for analysis
-  **Feature Engineering - Trainprevloans:**

  - Created `interest_amount` = totaldue - loanamount
  - Created `daily_installment` = totaldue / termdays
  - Grouped data by `daily_installment` for pattern analysis

### 5, Data Visualization

-  **Created 6+ Different Plot Types:**

1. **Bar Chart - Age & Employment Status Distribution**

   - Displays count of clients by age-employment combination
   - Saved as: `age_employment_distribution.png`
2. **Histogram - Age Distribution**

   - Shows frequency distribution of client ages
   - 20 bins with edge color for clarity
   - Saved as: `age_distribution.png`
3. **Bar Chart - Good vs Bad Loans**

   - Compare counts of good (green) and bad (red) loans
   - Clear visual distinction between loan statuses
   - Saved as: `good_bad_loans.png`
4. **Scatter Plot - Loan Amount vs Interest Amount**

   - Relationship between loan principal and interest charges
   - Transparency set to 0.5 for overlapping points
   - Saved as: `loan_interest_scatter.png`
5. **Histogram - Loan Amount Distribution**

   - Frequency distribution of loan amounts across all records
   - 20 bins for detailed view
   - Saved as: `loan_amount_distribution.png`
6. **Boxplot - Interest Amount Distribution**

   - Shows spread and outliers in interest amounts
   - Horizontal orientation for readability
   - Saved as: `interest_amount_boxplot.png`

**Plot Features:**

- All plots include descriptive titles
- Axis labels clearly identify variables
- Legends/color codes where applicable
- High resolution (300 DPI) for professional quality
- Saved to `./Outputs/plots/` directory

---

## Key Findings

### Demographics Analysis

- Different age groups exhibit varying employment patterns
- Employment status distribution shows customer diversity
- Age range analysis reveals client demographic composition

### Performance Analysis

- Clear distinction between good and bad performing loans
- Relationship between loan amount and interest demonstrates pricing strategy
- Daily installment rates vary significantly across the portfolio

### Previous Loans Analysis

- Historical loan amounts follow a specific distribution pattern
- Interest amount variations indicate different loan terms and risk profiles
- Daily installment structure shows consistency patterns

---

## Output Files

### Cleaned Datasets (Saved to `./Outputs/data/`)

- `cleaned_traindemographics.csv` - Demographics with derived features
- `cleaned_trainperf.csv` - Performance records with new metrics
- `cleaned_trainprevloans.csv` - Previous loans with calculated fields

### Visualizations (Saved to `./Outputs/plots/`)

- `age_employment_distribution.png`
- `age_distribution.png`
- `good_bad_loans.png`
- `loan_interest_scatter.png`
- `loan_amount_distribution.png`
- `interest_amount_boxplot.png`

---

## Tools & Libraries Used

- **pandas** - Data manipulation and analysis
- **numpy** - Numerical operations
- **matplotlib** - Data visualization

---

## Data Processing Steps Summary

| Dataset           | Records  | Columns Modified | Features Added                                                | Missing Handling |
| ----------------- | -------- | ---------------- | ------------------------------------------------------------- | ---------------- |
| traindemographics | Original | Dropped 2        | age, age_employment_status                                    | Mode imputation  |
| trainperf         | Original | Dropped 1        | daily_installment, interest_amount, interest_amount_term_days | Dropped column   |
| trainprevloans    | Original | Dropped 1        | interest_amount, daily_installment                            | Dropped column   |

---

## Skills Demonstrated

1. Data Loading & Exploration
2. Missing Data Identification & Handling
3. Feature Engineering
4. Data Aggregation with groupby()
5. Statistical Analysis
6. Data Visualization (Multiple plot types)
7. Data Cleaning & Export
8. Professional Documentation

---

## Notes

- All analysis performed in Jupyter Notebook format
- Code is well-commented for reproducibility
- Datasets properly organized in hierarchical folder structure
- Clean, reusable code patterns implemented throughout
- All outputs saved in appropriate formats (CSV, PNG)

---

**Project Status:** **COMPLETE**
**Date Completed:** February 2026
**Team**
