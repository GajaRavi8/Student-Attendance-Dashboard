# 📊 Student Attendance Dashboard – Power BI Assessment

## Overview

This project is a Power BI dashboard developed as part of a Data Analyst assessment. The dashboard analyzes student registration and attendance data from January to May at both the state and district levels.

The report enables stakeholders to monitor registration trends, compare district-level enrollment and registration, and analyze attendance performance using percentage-based KPIs.

---

## Dashboard Objectives

The dashboard addresses the following business requirements:

1. Trend analysis for Students Registration vs. Marked Attendance (January–May) at the State level.
2. District-wise comparison of Students Enrollment vs. Students Registration for each month.
3. District-wise Students Attendance as a percentage of Students Registration for each month.
4. District-wise Unique Students Attendance as a percentage of Students Registration for each month.

---

## Data Preparation

The source data consisted of separate monthly worksheets (January–May).

The following data preparation steps were performed using **Power Query**:

- Removed unnecessary columns (daily attendance columns, averages, cumulative columns, etc.).
- Standardized column names across all monthly sheets.
- Added a Month column to each dataset.
- Appended all monthly datasets into a single fact table.
- Created a separate Month dimension table to maintain chronological month ordering.

---

## Data Model

### Fact Table

**Attendance Data**

Contains:

- District Name
- Month
- Total Students (Enrollment)
- Students Registered
- Monthly Registration
- Total Students Attendance
- Unique Students Attendance

### Dimension Table

**Month Master**

Contains:

- Month
- Month Number

Used for chronological sorting and filtering.

---

## DAX Measures

### Total Enrollment

```DAX
Total Enrollment =
SUM('Attendance Data'[Total Students])
```

### Total Students Registered

```DAX
Total Students Registered =
SUM('Attendance Data'[Students Registered])
```

### Total Attendance

```DAX
Total Attendance =
SUM('Attendance Data'[Total Students Attendance])
```

### Total Unique Attendance

```DAX
Total Unique Attendance =
SUM('Attendance Data'[Unique Students Attendance])
```

### Attendance %

```DAX
Attendance % =
DIVIDE(
    [Total Attendance],
    [Total Students Registered],
    0
)
```

### Unique Attendance %

```DAX
Unique Attendance % =
DIVIDE(
    [Total Unique Attendance],
    [Total Students Registered],
    0
)
```

---

## Dashboard Pages

### Page 1 – State Overview

### Question 1

**Trend Line**

- X-Axis: Month
- Values:
  - Total Students Registered
  - Total Attendance

Purpose:

- Compare monthly registration against marked attendance across the state.

---

### Question 2

**Clustered Bar Chart**

- Y-Axis:
  - District Name

- Values:
  - Total Enrollment
  - Total Students Registered

Includes a Month slicer to analyze district-wise performance for individual months.

---

### Page 2 – Attendance Analysis

### Question 3

**Clustered Bar Chart**

- District-wise Students Attendance as % of Students Registration

Formula:

```
Attendance % =
Total Students Attendance / Students Registered
```

Supports monthly analysis using a Month slicer.

---

### Question 4

**Clustered Bar Chart**

- District-wise Unique Students Attendance as % of Students Registration

Formula:

```
Unique Attendance % =
Unique Students Attendance / Students Registered
```

Supports monthly analysis using a Month slicer.

---

## Features

- Interactive Month Slicer
- State-level Trend Analysis
- District-wise Comparison
- KPI Percentage Analysis
- Clean Data Model
- Power Query Data Transformation
- DAX Measures
- Interactive Visualizations

---

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

---

## Notes

- The dashboard is designed for monthly attendance analysis from January to May.
- Percentage calculations are based on the provided assessment dataset.
- Interactive filtering is available through Month slicers.

---

## Author

**Palanichamy Gajapathii**

Data Analyst

LinkedIn: *(Add your LinkedIn profile URL here)*

GitHub: *(Add your GitHub profile URL here)*
