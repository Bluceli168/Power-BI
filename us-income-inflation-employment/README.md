# U.S. Income, Inflation & Employment Analysis

**Power BI · Power Query · DAX · Data Modeling**

## Business question

Did U.S. personal income keep pace with inflation, and which industries were gaining or losing jobs? I built a three-page Power BI report to help business and workforce planners assess purchasing power and hiring trends.

## Analysis approach

I cleaned and combined economic data in Power Query, built a relational data model, and used DAX to calculate year-over-year changes in income, inflation, and payroll jobs. The report tracks national unemployment separately from payroll employment and uses an industry slicer to compare monthly payroll trends.

## Key findings

- **Real income growth returned to positive territory.** Real personal income fell **3.70%** in 2022 as inflation reached **8.00%**. In 2025, real personal income grew **2.26%** and inflation eased to **2.63%**.
- **Payroll employment rose by 885,000 jobs (+0.56%)** from October 2025 to October 2026. Seven of 11 industry groups added jobs.
- **Hiring trends varied by industry.** Private education and health services (**+1.91%**) and construction (**+1.50%**) led year-over-year payroll growth. Information (**−4.17%**) and financial activities (**−1.08%**) recorded the largest percentage declines.

*Data notes: The 2025 annual-average CPI-U uses 11 published months because October 2025 was unavailable. The source workbook flags October 2026 payroll estimates as preliminary.*

## Business recommendations

- **Workforce planning.** Use sector growth rates to identify where to investigate hiring or training demand, then validate the opportunity against local vacancies and wages before allocating resources.
- **Demand planning.** Track inflation-adjusted income alongside nominal income to assess changes in purchasing power. Check whether the national trend holds in the customer segments and markets you serve before adjusting sales forecasts.

## Dashboard previews

### 1. Income Growth vs. Inflation

<img width="2400" height="1818" alt="01_Income_Growth_vs_Inflation" src="https://github.com/user-attachments/assets/7f80b595-4489-4183-b6ae-bcea205c7ebf" />


### 2. Industry Employment Growth

<img width="2400" height="1818" alt="02_Industry_Employment_Growth" src="https://github.com/user-attachments/assets/69807ed5-4657-4e36-a96d-29d0d66ffbc8" />


### 3. Summary

<img width="2400" height="1818" alt="03_Summary" src="https://github.com/user-attachments/assets/2d9c969f-9854-448e-a4b9-755114c01ef5" />


## Project files

- [Project.pbix](Project.pbix) — Open in Power BI Desktop to interact with the report and inspect the model and measures.
- [Source_Data.zip](Source_Data.zip) — Includes the three Excel workbooks supplied with the report.

To refresh the report, extract the source archive and review the file paths, folder parameters, and any external connections in Power BI Desktop.

*Udacity project that passed the project review.*
