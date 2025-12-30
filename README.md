# E-Commerce Customer Churn Analysis

**Domain:** E-Commerce / Customer Analytics  
**Tools Used:** SQL  

---

## Project Overview
This project focuses on **data preparation and SQL-based operations** for an e-commerce customer dataset.  
The goal was to practice **SQL skills** including data cleaning, transformation, and querying, using real-world customer churn data.

---

## Dataset Information
- **Download Link:** [Customer Churn Dataset](https://drive.google.com/uc?export=download&id=1iKKCze_Fpk2n_g3BIZBiSjcDFdFcEn3D)  
- **Description:** Customer transactional data including:
  - Customer demographics and tenure  
  - Purchase behavior and order counts  
  - Preferred payment mode and login device  
  - Complaint records and churn status  

---

## Project Steps

### 1. Data Cleaning
- Handled missing values using **mean** or **mode** for selected columns  
- Removed outliers from `WarehouseToHome` column  
- Standardized values in columns like `PreferredLoginDevice`, `PreferredOrderCat`, and `PreferredPaymentMode`  

### 2. Data Transformation
- Renamed columns for clarity (e.g., `HourSpendOnApp` → `HoursSpentOnApp`)  
- Created new columns:
  - `ComplaintReceived` → "Yes" or "No"  
  - `ChurnStatus` → "Churned" or "Active"  
- Dropped unnecessary columns (`Churn`, `Complain`)  

### 3. SQL Queries / Tasks Covered
- Selected, aggregated, and filtered data using **SQL queries**  
- Performed joins and created new tables (e.g., `customer_returns`)  
- Retrieved counts, averages, sums, and other metrics from the dataset  
- Practiced conditional logic using `CASE` statements for customer categorization  

---

## Skills Demonstrated
- SQL data cleaning and transformation  
- Creating new columns and tables  
- Aggregation and filtering using SQL queries  
- Conditional statements (`CASE`) and joins  
- Working with real-world customer datasets  

---

## Files Included
- [customer_churn.sql](https://drive.google.com/file/d/1ue6EvnJfOp2QgvrPCYjGeCBUlM591B73/view?usp=drive_link) → SQL scripts for all tasks  
- [dataset.csv](https://drive.google.com/uc?export=download&id=1iKKCze_Fpk2n_g3BIZBiSjcDFdFcEn3D) → Customer churn dataset  

---

