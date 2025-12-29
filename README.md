# Loan Analytics – End-to-End Power BI Dataflow Project

---

## Business Problem Statement

Financial institutions need a **reliable, scalable, and validated BI pipeline** to analyze loan performance, applicant demographics, and credit risk while ensuring data consistency during cloud migration.

This project simulates a **real-world enterprise BI scenario** where:

* Source data originates from flat files (Excel)
* Data is migrated to a cloud data warehouse (Google BigQuery)
* Centralized transformations are handled using Power BI Dataflows
* Business KPIs are defined using DAX
* An on‑prem SQL Server source is maintained as a **Disaster Recovery (DR) and validation layer**

The dashboards help stakeholders answer:

* How are loan amounts and defaults trending over time?
* Which customer segments carry higher credit risk?
* How do income, employment, and credit scores influence lending decisions?

---

## Why This Architecture Was Chosen

**Excel → BigQuery → Power BI Dataflow → Power BI Dataset → Dashboards**

* **Excel**: Represents operational loan extracts common in legacy systems
* **BigQuery**: Acts as a scalable cloud-based analytical warehouse and primary source of truth
* **Power BI Dataflows (Gen1)**: Central ETL layer to standardize transformations and support reuse
* **SSMS (SQL Server)**: Maintained as a Disaster Recovery source and for KPI parity validation
* **Power BI + DAX**: Semantic layer to define business KPIs and analytics logic

This architecture mirrors **enterprise cloud migration patterns** while ensuring reporting continuity.

---

## Data Preparation & ETL (Power BI Dataflows)

### Steps Followed

* Created a dedicated Power BI workspace
* Installed and configured **On‑premises Data Gateway (Standard Mode)**
* Loaded Excel data into **Google BigQuery** as `Loan_Table`
* Configured BigQuery authentication using **Service Account JSON key**
* Created **Power BI Dataflow (Gen1)** to connect BigQuery and perform transformations
* Validated data types, column integrity, and schema consistency
* Configured **SSMS as DR source** for emergency fallback and data validation

Using Dataflows ensures:

* Centralized transformations
* Consistent refresh behavior
* Dataset reusability across reports

---

## KPI Design Strategy

KPIs were selected to align with **lending performance, credit risk, and customer profiling**.

They are grouped into three analytical themes:

1. Loan Performance & Defaults
2. Applicant Demographics & Financial Profile
3. Financial Risk & Trend Analysis

---

## Dashboard 1 – Loan Performance & Defaults

This dashboard focuses on **overall lending behavior, income strength, and default risk** across multiple business dimensions.

### KPI 1: Loan Amount by Purpose

**Why this KPI is used:**
To understand how loan exposure is distributed across different loan purposes (e.g., education, personal, home, etc.). This helps business users identify concentration risk and dominant lending categories.

**DAX Used:**

```
Loan Amount by Purpose = SUM('Loan_Table'[LoanAmount])
```
<img width="372" height="252" alt="Image" src="https://github.com/user-attachments/assets/d8978053-fe6a-4d29-855b-725a8d74144c" />

---

### KPI 2: Average Income by Employment Type

**Why this KPI is used:**
Income stability is a key factor in creditworthiness. This KPI helps assess which employment categories generally have higher or lower earning capacity.

**DAX Used:**

```
Avg Income by Employement Type = AVERAGE('Loan_Table'[Income])
```
<img width="372" height="256" alt="Image" src="https://github.com/user-attachments/assets/00d14cc6-a5cb-4685-9344-26b27747aef6" />

---

### KPI 3: Default Rate by Employment

**Why this KPI is used:**
To evaluate credit risk across employment segments and identify categories with higher default tendencies.

**DAX Used:**

```
Default rate by Employment = 
VAR Totalrecords = COUNTROWS(ALL('Loan_Table'))
VAR Defaultcases = COUNTROWS(FILTER('Loan_Table','Loan_Table'[Default]=TRUE()))
RETURN
CALCULATE(
DIVIDE(Defaultcases,Totalrecords),
ALLEXCEPT('Loan_Table','Loan_Table'[EmploymentType])
) * 100
```
<img width="378" height="253" alt="image" src="https://github.com/user-attachments/assets/51432d6d-6d4f-4e1b-841c-ec929b381e86" />

---

### KPI 4: Average Loan Amount by Age Group

**Why this KPI is used:**
Different age groups have different borrowing behaviors. This KPI helps understand how loan sizes vary across life stages.

**Supporting Calculated Column:**

```
Age_Group = 
SWITCH(TRUE(),
'Loan_Table'[Age] <= 19, "Teen",
'Loan_Table'[Age] <= 39, "Adults",
'Loan_Table'[Age] <= 59, "Middle Aged Adults",
"Senior Citizens")
```

**DAX Used:**

```
Average Loan by Age Group = AVERAGE('Loan_Table'[LoanAmount])
```
<img width="567" height="282" alt="image" src="https://github.com/user-attachments/assets/0b42ca78-89ee-477d-9316-565e30caefc5" />


---

### KPI 5: Default Rate by Year

**Why this KPI is used:**
To monitor how default behavior changes year over year and identify periods of increased financial stress.

**DAX Used:**

```
Default Rate by Year = 
DIVIDE(
CALCULATE(COUNTROWS('Loan_Table'), 'Loan_Table'[Default] = TRUE()),
COUNTROWS('Loan_Table')
) * 100
```

---

### KPI: Average Income by Employment Type

**Why:** Evaluate income stability across employment categories.

**DAX Used:**

```
Avg Income by Employement Type = AVERAGE('Loan_Table'[Income])
```

Helps identify higher-risk employment segments.

---

### KPI: Default Rate by Employment

**Why:** Measure default risk by employment category.

**DAX Used:**

```
Default rate by Employment =
VAR Totalrecords = COUNTROWS(ALL('Loan_Table'))
VAR Defaultcases = COUNTROWS(FILTER('Loan_Table','Loan_Table'[Default]=TRUE()))
RETURN
CALCULATE(DIVIDE(Defaultcases,Totalrecords),
ALLEXCEPT('Loan_Table','Loan_Table'[EmploymentType]))*100
```

Matrix visuals were used for **KPI parity validation** against source data.

---

### KPI: Default Rate by Year

**Why:** Track how default behavior changes over time.

**DAX Used:**

```
Default Rate by Year =
VAR totalloans = DIVIDE(
CALCULATE(COUNTROWS('Loan_Table'), 'Loan_Table'[Default] = TRUE()),
COUNTROWS('Loan_Table')) * 100
```
<img width="565" height="280" alt="Image" src="https://github.com/user-attachments/assets/55de3ea1-ee72-40b8-bc09-882c0a375d00" />

---

## Dashboard 2 – Applicant Demographics & Financial Profile

This dashboard focuses on **customer segmentation, credit quality, and demographic-driven lending behavior**.

### KPI 1: Median Loan Amount by Credit Score Category

**Why this KPI is used:**
Median loan amount provides a robust measure that is less affected by extreme values. It helps understand lending behavior across credit score segments.

**Supporting Calculated Column:**

```
Credit_Score_Bins = SWITCH(
TRUE(),
'Loan_Table'[CreditScore] <= 400, "Very Low",
'Loan_Table'[CreditScore] <= 500, "Low",
'Loan_Table'[CreditScore] <= 650, "Medium",
"High")
```

**DAX Used:**

```
Median by Credit Score bins = MEDIANX('Loan_Table','Loan_Table'[LoanAmount])
```
<img width="481" height="271" alt="image" src="https://github.com/user-attachments/assets/6b567bb1-9450-48e6-99f3-4892365f680a" />


---

### KPI 2: Average Loan Amount (High Credit Score Applicants)

**Why this KPI is used:**
High-credit applicants usually receive preferential loan terms. This KPI isolates and analyzes their borrowing behavior.

**DAX Used:**

```
Average Loan Amount(High Credit) = 
CALCULATE(
AVERAGE('Loan_Table'[LoanAmount]),
'Loan_Table'[Credit_Score_Bins] = "High"
)
```
<img width="652" height="271" alt="image" src="https://github.com/user-attachments/assets/6d88a7a6-93f9-43d4-b1bc-63a48d2ce8cd" />


---

### KPI 3: Total Loan Amount by Credit Score (Adults Segment)

**Why this KPI is used:**
This KPI combines age and credit quality to analyze lending exposure within a key working-age population.

**DAX Used:**

```
Total Loan(Credit Bins) = 
CALCULATE(
SUM('Loan_Table'[LoanAmount]),
'Loan_Table'[Age_Group] = "Adults"
)
```
<img width="377" height="268" alt="image" src="https://github.com/user-attachments/assets/35a8e466-3fe7-4ac1-a346-db2001f31c68" />


---

### KPI 4: Total Loan Amount – Middle Aged Adults

**Why this KPI is used:**
Middle-aged applicants often represent long-term borrowers with higher loan values. This KPI isolates that segment.

**DAX Used:**

```
Total Loan (Middle Aged Adults) = 
CALCULATE(
SUM('Loan_Table'[LoanAmount]),
'Loan_Table'[Age_Group] = "Middle Aged Adults"
)
```
<img width="371" height="272" alt="image" src="https://github.com/user-attachments/assets/e72e1692-7455-4a1d-976d-fdd40b27c049" />


---

### KPI 5: Loan Count by Education / Employment Type

**Why this KPI is used:**
Loan volume (count) helps understand demand patterns across applicant background categories.

**DAX Used:**

```
Loans by Education Type = COUNT('Loan_Table'[LoanID])
```
<img width="375" height="266" alt="image" src="https://github.com/user-attachments/assets/be27611e-e673-4749-9209-4713099a8b92" />


---

### KPI: Average Loan Amount by Age Group

**Why:** Understand borrowing behavior across age segments.

**DAX Used:**

```
Average Loan by Age Group = AVERAGE('Loan_Table'[LoanAmount])
```

---

### KPI: Median Loan Amount by Credit Score

**Why:** Median provides a more robust measure than average for skewed loan distributions.

**DAX Used:**

```
Median by Credit Score bins = MEDIANX('Loan_Table','Loan_Table'[LoanAmount])
```

Credit scores were categorized using calculated bins for clarity.

---

## Dashboard 3 – Financial Risk & Trend Analysis

This dashboard focuses on **time-based performance, risk movement, and income-driven exposure analysis**.

### KPI 1: Year-over-Year (YoY) Loan Amount Change

**Why this KPI is used:**
To measure growth or contraction in lending volumes compared to the previous year.

**DAX Used:**

```
YOY Loan Amount Change = 
VAR CurrentYear = YEAR(MAX('Loan_Table'[Loan_Date_DD_MM_YYYY]))
VAR CurrentValue = CALCULATE(SUM('Loan_Table'[LoanAmount]), 'Loan_Table'[Year] = CurrentYear)
VAR PreviousValue = CALCULATE(SUM('Loan_Table'[LoanAmount]), 'Loan_Table'[Year] = CurrentYear - 1)
RETURN
DIVIDE(CurrentValue - PreviousValue, PreviousValue, 0) * 100
```
<img width="567" height="272" alt="image" src="https://github.com/user-attachments/assets/8c360e17-a116-46a7-9b9a-d7e6727dfea1" />


---

### KPI 2: Year-over-Year (YoY) Default Loans Change

**Why this KPI is used:**
Tracks changes in default volumes to identify worsening or improving credit conditions.

**DAX Used:**

```
YOY Default Loans Change = 
VAR CurrentYear = YEAR(MAX('Loan_Table'[Loan_Date_DD_MM_YYYY]))
VAR CurrentDefaults = CALCULATE(COUNTROWS('Loan_Table'),'Loan_Table'[Default] = TRUE(),'Loan_Table'[Year] = CurrentYear)
VAR PreviousDefaults = CALCULATE(COUNTROWS('Loan_Table'),'Loan_Table'[Default] = TRUE(),'Loan_Table'[Year] = CurrentYear - 1)
RETURN
DIVIDE(CurrentDefaults - PreviousDefaults,PreviousDefaults,0) * 100
```
<img width="570" height="272" alt="image" src="https://github.com/user-attachments/assets/5f7c6f05-d2b0-45c9-a2f3-70915a36db40" />


---

### KPI 3: Year-to-Date (YTD) Loan Amount

**Why this KPI is used:**
Provides a running total of lending performance within the current year.

**DAX Used:**

```
YTD Loan Amount = 
CALCULATE(
SUM('Loan_Table'[LoanAmount]),
DATESYTD('Loan_Table'[Loan_Date_DD_MM_YYYY])
)
```
<img width="567" height="272" alt="image" src="https://github.com/user-attachments/assets/0ce05055-d679-409d-b423-164287601962" />


---

### KPI 4: Loan Amount by Income Bracket and Employment Type

**Why this KPI is used:**
To analyze how income levels combined with employment categories influence loan exposure.

**Supporting Calculated Column:**

```
Income Bracket = SWITCH(TRUE(),
'Loan_Table'[Income] <= 30000, "Low Income",
'Loan_Table'[Income] <= 60000, "Medium Income",
'Loan_Table'[Income] <= 100000, "High Income",
"Very High Income")
```

**DAX Used:**

```
SUM('Loan_Table'[LoanAmount])
```
<img width="565" height="270" alt="image" src="https://github.com/user-attachments/assets/21878e30-9cbc-4278-96e1-760a498fe26c" />

---

### KPI: YoY Default Loans Change

**Why:** Identify worsening or improving credit risk trends.

**DAX Used:**

```
YOY Default Loans Change =
VAR CurrentYear = YEAR(MAX('Loan_Table'[Loan_Date_DD_MM_YYYY]))
VAR CurrentDefaults = CALCULATE(COUNTROWS('Loan_Table'),'Loan_Table'[Default] = TRUE(),'Loan_Table'[Year] = CurrentYear)
VAR PreviousDefaults = CALCULATE(COUNTROWS('Loan_Table'),'Loan_Table'[Default] = TRUE(),'Loan_Table'[Year] = CurrentYear - 1)
RETURN
DIVIDE(CurrentDefaults - PreviousDefaults,PreviousDefaults,0) * 100
```

---

### KPI: Year-to-Date (YTD) Loan Amount

**Why:** Monitor current-year lending performance.

**DAX Used:**

```
YTD Loan Amount = CALCULATE(
SUM('Loan_Table'[LoanAmount]),
DATESYTD('Loan_Table'[Loan_Date_DD_MM_YYYY]))
```

---

## Scheduling & Refresh

* Configured **daily scheduled refresh at 01:00 PM IST** in Power BI Service
* Gateway-based refresh ensures reliability
* Dataflows enable single-refresh logic for all dependent reports

---

## Key Takeaways

* Demonstrates **enterprise-grade BI architecture**
* Shows understanding of **cloud migration, DR planning, and KPI validation**
* Strong separation of ETL, semantic modeling, and visualization layers
* Designed as a **learning project with real-world applicability**

---

## Snapshot of Dashboard

**Dashboard 1: Loan Default and Overview**

<img width="1166" height="655" alt="Image" src="https://github.com/user-attachments/assets/877a74c2-1e3e-4c92-99e1-3263250b34a4" />

**Dashboard 2: Applicant Demographics and Financial Profile**

<img width="1161" height="656" alt="Image" src="https://github.com/user-attachments/assets/9f8b558b-a2e6-43ae-977a-cc691b1a6aed" />

**Dashboard 3: Financial Risk Matrix**

<img width="1167" height="658" alt="Image" src="https://github.com/user-attachments/assets/717794ed-3d8d-4b12-8282-a8e85e82783a" />

---

## Disclaimer

This project is a **learning-focused enterprise simulation** built to understand data pipelines, KPI design, validation techniques, and BI best practices.
