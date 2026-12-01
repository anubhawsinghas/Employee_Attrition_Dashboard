# Employee Attrition Analysis Dashboard

## Project Overview

This project analyzes employee attrition data and presents the findings
in an interactive Excel dashboard. It uses Excel Tables, PivotTables,
PivotCharts, KPI cards, and slicers to explore employee attrition across
departments, gender, and age groups.

The goal is to turn raw HR data into a clear summary that can help
identify workforce patterns and support data-driven HR discussions.

## Dashboard Preview

The dashboard includes four KPI cards:

-   **Total Employees**
-   **Attrition Count**
-   **Active Employees**
-   **Attrition Rate**

It also includes three visual analyses:

1.  **Department-wise Employee Attrition** -- compares employees who
    stayed and left across departments.
2.  **Gender-wise Employee Attrition** -- shows attrition counts by
    gender.
3.  **Age-wise Employee Attrition** -- compares attrition across age
    groups.

Slicers have been added for:

-   Department
-   Gender
-   Age

## Key Figures

The current workbook summary shows:

  Metric               Value
  ------------------ -------
  Total employees      1,470
  Attrition count        237
  Active employees     1,232

**Data validation note:** The workbook contains one blank value in the
Attrition field. Therefore, the Attrition and Active counts add up to
1,469 rather than 1,470. The attrition-rate denominator should be
defined consistently when presenting the final KPI.

## Tools & Excel Features

-   Microsoft Excel
-   Excel Tables
-   PivotTables
-   PivotCharts
-   Slicers
-   Basic Excel formulas (`COUNTA`, `COUNTIF`, and division for the
    attrition rate)
-   Dashboard layout and conditional formatting

## Dataset

The workbook contains employee-level HR records. Fields visible in the
source data include:

-   Age
-   Attrition
-   BusinessTravel
-   DailyRate
-   Department
-   DistanceFromHome
-   Education
-   EducationField
-   EmployeeCount
-   EmployeeNumber
-   EnvironmentSatisfaction
-   Gender
-   HourlyRate
-   StandardHours
-   StockOptionLevel
-   TotalWorkingYears
-   TrainingTimesLastYear
-   WorkLifeBalance
-   YearsAtCompany
-   YearsInCurrentRole
-   YearsSinceLastPromotion
-   YearsWithCurrManager
-   Age Group

The analysis uses employee records grouped into departments, genders,
and age bands.

## How to Use

1.  Open the Excel workbook.
2.  Go to the **Dashboard** sheet to view the KPI cards and charts.
3.  Use the slicers to filter the analysis by Department, Gender, or
    Age.
4.  Visit the **Pivot Analysis** sheet to inspect the supporting
    PivotTables.
5.  Visit the **Employee Data** sheet to review the source records.

## Project Structure

Add the workbook and any supporting screenshots to your GitHub
repository. A simple structure is:

``` text
employee-attrition-analysis/
├── README.md
├── Employee_Attrition_Raw.xlsx
└── images/
    └── dashboard-preview.png
```

## Notes & Limitations

-   The dashboard and PivotTables are built in Microsoft Excel.
-   Slicer-to-PivotTable connections depend on the PivotTables sharing a
    compatible Pivot Cache. Verify that each slicer filters all intended
    charts before treating the dashboard as fully interactive.
-   Review and resolve the blank Attrition value before publishing final
    KPI percentages.
-   Do not upload employee information that is confidential or
    personally identifiable. Use an appropriately anonymized dataset
    when sharing the project publicly.

## Future Improvements

-   Complete and test slicer connections across all three PivotCharts.
-   Validate missing values and KPI calculation logic.
-   Add further analysis such as attrition by job role, overtime,
    tenure, and satisfaction.
-   Improve chart formatting and add a concise insights section with
    findings supported by the data.

## Author

**Anubhaw Singh**

This project is part of my Data Analytics portfolio and demonstrates HR
data analysis and dashboard development using Microsoft Excel.
