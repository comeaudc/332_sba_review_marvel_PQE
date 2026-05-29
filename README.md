# Marvel SBA Review – Power Query & Excel Data Analysis

## Objective

In this review activity, you will work with three Marvel-themed CSV datasets using Power Query Editor (PQE) in Excel.

You will:

* Clean and transform messy datasets
* Handle missing values
* Standardize formatting
* Merge datasets
* Create calculated columns
* Perform data analysis using PivotTables, formulas, and PivotCharts

---

# Files Included

1. `heroes.csv`
2. `missions.csv`
3. `payments.csv`

---

# Part 1 — Import the Data

Import all three CSV files into Power Query Editor.

Suggested workflow:

1. Open Excel
2. Go to:

   * Data → Get Data → From Text/CSV
3. Import each CSV file separately
4. Open each table inside Power Query Editor

---

# Part 2 — Data Cleaning Tasks

## Missing Values

### heroes.csv

Replace missing values:

* `Gender` → `"Unknown"`
* `City` → `"Not Specified"`
* `Team` → `"Unknown"`

### missions.csv

Replace missing values:

* `Doctor` → `"Not Specified"`
* `Department` → `"Not Specified"`
* `Illness` → `"Result Pending"`

### payments.csv

Replace missing values:

* `Medication` → `"No Need"`
* `Dosage` → `"No Need"`
* `Refill` → `"No"`
* `Payment_Status` → `"Partial payment paid"`

---

# Part 3 — Remove Invalid Records

Delete rows where critical columns are missing.

Remove records with null values in:

* `Hero_ID`
* `Appointment_ID`
* `Bill_ID`

---

# Part 4 — Data Type Management

Ensure the following data types are correct:

## Integer Columns

Convert to whole numbers:

* `Hero_ID`
* `Appointment_ID`
* `Bill_ID`

## Decimal / Currency Columns

Convert to numeric:

* `Amount`
* `Tax`

## Date Columns

Convert to date format:

* `Date`
* `Payment_Date`

---

# Part 5 — Consistency & Formatting

## Remove Duplicates

Remove duplicate records from all datasets.

## Standardize Text Formatting

Ensure consistent capitalization:

* `City`
* `Gender`
* `Department`
* `Team`

Examples:

* `"new york"` → `"New York"`
* `"LOS ANGELES"` → `"Los Angeles"`

---

# Part 6 — Create New Columns

## Final Amount

Create a new column:

```text
Final_Amount = Amount + Tax
```

---

## Mission Duration Category

Create a custom column named `Duration_Category`.

Rules:

* Less than 30 minutes → `"Short"`
* Between 30 and 60 minutes → `"Medium"`
* Greater than 60 minutes → `"Long"`

---

# Part 7 — Merge the Datasets

## Merge #1

Merge:

* `heroes.csv`
  with
* `missions.csv`

Join on:

* `Hero_ID`

---

## Merge #2

Merge the new merged table with:

* `payments.csv`

Join on:

* `Appointment_ID`

---

# Part 8 — Final Cleanup

After merging:

* Remove unnecessary columns if needed
* Remove remaining null rows
* Ensure column names follow consistent naming conventions

Example naming:

* `Hero_Name`
* `Payment_Status`
* `Final_Amount`

---

# Final Result

You should end with ONE fully merged dataset containing:

* Hero demographics
* Mission details
* Billing/payment information

---

# Part 9 — Data Analysis

Use:

* PivotTables
* PivotCharts
* COUNTIF
* AVERAGEIF
* SUMIF
* Other Excel formulas

to answer the following questions.

---

# Analysis Tasks

## 1. Revenue by Department

Calculate:

* Total revenue for each department

Then create:

* An appropriate chart or graph

Suggested chart:

* Bar chart or column chart

---

## 2. Average Visit Duration by Doctor

Calculate:

* Average mission/visit duration for each doctor

Then create:

* An appropriate chart or graph

Suggested chart:

* Bar chart

---

## 3. Unpaid Bills per City

Calculate:

* Number of unpaid bills grouped by city

Then create:

* An appropriate chart or graph

Suggested chart:

* Column chart

---

## 4. Most Common Illness

Analyze:

* Frequency of each illness

Identify:

* The illness with the highest occurrence

Then create:

* An appropriate chart or graph

Suggested chart:

* Bar chart or pie chart

---

# Bonus Challenges (Optional)

## Bonus 1

Find:

* Total revenue by Team

---

## Bonus 2

Find:

* Average Final_Amount by Hero

---

## Bonus 3

Create a slicer for:

* Team
* City
* Payment_Status

---

# Deliverables

Submit:

1. Cleaned datasets
2. Final merged dataset
3. PivotTables
4. PivotCharts
5. Completed Excel workbook

---

# Skills Practiced

* Power Query Editor
* Data cleaning
* Handling missing data
* Data transformation
* Merging queries
* Data analysis
* PivotTables
* PivotCharts
* Excel formulas
* Data visualization
