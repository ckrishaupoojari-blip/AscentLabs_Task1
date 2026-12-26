# AscentLabs_Task1
Ascent Labs Data Analytics Internship – Task 1
# Task 1 – Split the Chaos: Messy Expense Data Cleaning & Analysis

## 1. Project Overview

**Project Title:** Split the Chaos – Expense Data Cleaning and Analysis

**Objective:**  
The objective of this project was to transform a messy roommate expense dataset into a clean, structured, and reliable dataset using Google Sheets.

The project involved identifying and correcting inconsistent data, standardizing transaction details, handling missing values, removing duplicate records, and analyzing spending patterns to understand how expenses were distributed among four roommates.

The goal was to make the data accurate, consistent, and ready for meaningful analysis without modifying the original dataset.

## 2. Dataset Description

The project used a sample roommate expense dataset containing transactions recorded between **January 1, 2026, and March 31, 2026**.

The dataset included the following fields:

| Column | Description |
|---|---|
| Date | Transaction date |
| Paid By | Roommate who made the payment |
| Item | Description of the purchased item |
| Category | Expense category |
| Amount | Transaction amount in INR |
| UPI Reference | Transaction reference |
| Notes | Additional transaction information |

### Data Quality Issues Identified

The original dataset contained several inconsistencies:

- Roommate names entered with different spellings and formats.
- Inconsistent capitalization and extra spaces.
- Categories written using different names and variations.
- Dates recorded in different formats, including English, numeric, and Hindi month formats.
- Amounts containing currency symbols, text, and inconsistent formatting.
- Missing category and amount values.
- Duplicate transactions.

## 3. Tools and Technologies Used

- **Google Sheets** – Data cleaning, transformation, validation, and analysis.
- **Google Sheets Formulas** – Data standardization and calculations.
- **Pivot Tables** – Independent verification of analytical results.
- **Data Validation** – Dropdown lists for approved expense categories.

### Formulas and Features Used

- `TRIM()` – Removed unnecessary spaces.
- `PROPER()` and `UPPER()` – Standardized text capitalization.
- `SWITCH()` – Mapped inconsistent roommate names to approved names.
- `VLOOKUP()` – Standardized expense categories using a mapping table.
- `REGEXMATCH()` and `REGEXREPLACE()` – Identified and cleaned inconsistent date and amount formats.
- `DATE()` – Converted date entries into valid date values.
- `VALUE()` – Converted text-based amounts into numeric values.
- `SUM()` – Calculated total spending.
- `SUMIF()` – Calculated spending by roommate and category.
- `COUNT()` and `COUNTBLANK()` – Checked numeric and missing values.
- Pivot Tables – Verified spending totals independently.

## 4. Project Workflow

### Step 1: Data Inspection
- Reviewed the original expense dataset.
- Identified inconsistent entries, missing values, and duplicate transactions.
- Preserved the original `Expense_Log` sheet.

### Step 2: Data Cleaning
Created a separate `Clean_Log` sheet to perform all cleaning operations.

The cleaning process included:

1. Removing unnecessary spaces.
2. Standardizing roommate names into four approved names: Rahul, Aman, Sid, and Imran.
3. Standardizing expense categories into five approved categories:
   - Groceries
   - Food delivery
   - Utilities
   - Household
   - Fun
4. Converting inconsistent date formats into valid dates.
5. Converting text-based amounts into numeric values.
6. Correcting three amounts using the transaction notes.
7. Filling eight missing categories based on transaction descriptions.
8. Identifying and removing duplicate transactions after comparing their details.
9. Preserving five missing amounts as blank because their actual values were unavailable.

### Step 3: Data Validation
- Added a category dropdown using the approved category list.
- Checked that roommate names and categories matched the approved values.
- Verified that dates fell within the required period.
- Confirmed that amounts were numeric or blank.
- Checked transaction counts and missing values.

### Step 4: Data Analysis
Performed three main analyses using formulas and independently verified the results with Pivot Tables:

1. Total recorded spending.
2. Total amount paid by each roommate.
3. Total spending across expense categories.

### Step 5: Fair Share Calculation
Calculated the equal expense contribution for each roommate by dividing the total recorded spending by four.

Also calculated individual net balances and identified a three-payment settlement arrangement.

## 5. Final Results

### Dataset Summary

| Metric | Result |
|---|---:|
| Total cleaned transactions | 121 |
| Numeric amount entries | 116 |
| Missing amount entries | 5 |
| Blank category entries | 0 |
| Blank date entries | 0 |

### Total Recorded Spending

**₹42,767**

The total excludes the five transactions whose amounts were not recorded.

### Roommate-wise Spending

| Roommate | Amount Paid |
|---|---:|
| Rahul | ₹15,559 |
| Aman | ₹8,449 |
| Sid | ₹7,859 |
| Imran | ₹10,900 |

**Highest-paying roommate:** Rahul – ₹15,559.

### Category-wise Spending

| Category | Total Amount |
|---|---:|
| Groceries | ₹9,040 |
| Food delivery | ₹14,340 |
| Utilities | ₹8,747 |
| Household | ₹5,220 |
| Fun | ₹5,420 |

**Highest spending category:** Food delivery – ₹14,340.

### Fair Share Calculation

Equal contribution per roommate:

**₹42,767 ÷ 4 = ₹10,691.75**

| Roommate | Amount Paid | Net Balance |
|---|---:|---:|
| Rahul | ₹15,559 | +₹4,867.25 |
| Aman | ₹8,449 | -₹2,242.75 |
| Sid | ₹7,859 | -₹2,832.75 |
| Imran | ₹10,900 | +₹208.25 |

A positive balance indicates that the roommate paid more than their equal share, while a negative balance indicates that they paid less.

The expenses can be settled using **three payments**.

## 6. Key Learnings

Through this project, I gained practical experience in:

- Identifying and handling real-world data quality issues.
- Cleaning inconsistent text, dates, and numerical values.
- Standardizing categorical data using mapping tables and formulas.
- Handling missing values without making unsupported assumptions.
- Identifying and removing duplicate records.
- Using Google Sheets formulas for data transformation.
- Creating Pivot Tables to verify analytical results.
- Applying data validation to maintain consistency.
- Analyzing spending patterns and calculating equal expense contributions.
- Maintaining an audit trail through a separate cleaning log.

## 7. Conclusion

This project demonstrated how raw and inconsistent data can be transformed into a structured and analysis-ready dataset.

By using Google Sheets formulas, data validation, and Pivot Tables, I cleaned the expense records, preserved the original dataset, identified spending patterns, and calculated fair expense contributions among roommates.

The project strengthened my understanding of practical data cleaning, data validation, spreadsheet-based analysis, and data quality management.

---

**Project Type:** Data Cleaning and Exploratory Data Analysis  
**Tool Used:** Google Sheets  
**Currency:** Indian Rupee (INR)  
**Dataset Period:** January–March 2026
