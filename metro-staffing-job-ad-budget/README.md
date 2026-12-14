# Metro Staffing | Job Advertising Budget Analysis

## Business question

How should Metro Staffing allocate next month's recruitment advertising budget across vendors and job categories to attract more applications at a lower cost?

## Data and approach

I used Power BI to analyse January 2019 JobCloud records across three KPI pages: **Advertising Spend**, **Applications**, and **Cost per Application (CPA)**. I compared performance by day, vendor, and job category, using total spend divided by total applications to compare CPA. An executive summary brings together the three KPIs to support budgeting decisions.

## Key findings

- **January spend was $47,543 and generated 16,463 applications**, for an overall CPA of **$2.89**. Spend and applications both peaked on January 31, at **$4,832** and **860 applications**.
- **Awesome Jobs accounted for 87.7% of applications and 65.7% of spend.** Its CPA was **$2.17**, compared with **$8.80** for Job Inc.
- **Sales absorbed more spend than Client Service but generated fewer applications.** Sales spent **$16,707** for **2,149 applications** (**$7.77 CPA**), versus **$13,451** for **4,535 applications** (**$2.97 CPA**) in Client Service.

## Business recommendation

Test a limited budget shift from Job Inc to Awesome Jobs within the spending levels observed in January. Compare application volume and overall CPA against the current allocation, and check applicant quality if downstream hiring data becomes available.

As a next step, fit a Poisson regression to daily applications, spend, and vendor, then compare alternative allocations under a fixed budget. The January data supports an initial scenario comparison. Additional months would help validate the model before using it for budgeting.

## Dashboard previews

### 1. Advertising Spend

<img width="2400" height="1818" alt="01_Advertising_Spend" src="https://github.com/user-attachments/assets/36e78c39-1bcc-4c0f-a0ad-37ef0ef993b4" />


### 2. Applications

<img width="2400" height="1818" alt="02_Applications" src="https://github.com/user-attachments/assets/4b818cd3-8715-4fb9-8c16-d2e347cd5d38" />


### 3. Cost per Application

<img width="2400" height="1818" alt="03_Cost_per_Application" src="https://github.com/user-attachments/assets/a6ab5af7-d092-42b9-bbca-726874982fdc" />


### 4. Executive Summary

<img width="2400" height="1818" alt="04_Executive_Summary" src="https://github.com/user-attachments/assets/13eb51f7-dea1-4e8d-8ffe-e3ea6f5b9d66" />


## Project files

- [Project.pbix](./Project.pbix) — Interactive Power BI report.
- [Source_Data.zip](./Source_Data.zip) — January 2019 JobCloud workbook.

To refresh the report on another computer, extract the workbook and update its source path in Power BI Desktop.

*Udacity portfolio project based on a recruitment advertising case study.*
