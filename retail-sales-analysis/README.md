# Retail Sales and Customer Analysis | Power BI

**Power BI · DAX · Drill-through · Bookmarks · Key Influencers · Decomposition Tree**

## Project overview

A retail team needs to understand what drives sales, which customers account for the most revenue, and where order cancellations warrant investigation. I built a six-page Power BI report using **11,340 order records** and **1,000 customer profiles** covering orders from April 2023 to April 2025.

- **Sales performance** — Track monthly revenue, compare product categories and review the mix of order statuses.
- **Order investigation** — Move from a product category on the Sales page to its transaction details on the Orders page.
- **Customer and product drivers** — Compare the customer and revenue shares of age groups, explore geographic sales patterns and investigate cancellation associations.

## Analysis approach

The report combines transaction, product and customer data. A date table supports monthly trends, year-to-date revenue and year-over-year comparisons. Order-status filters distinguish completed revenue from the value recorded across all orders. A product-category drill-through and a reset bookmark support order-level exploration. The Decomposition Tree breaks down revenue by category, product and age group, while Key Influencers explores associations with order status.

## Transferable applications

- **Retail and e-commerce** — Identify which categories contribute most to revenue and follow up on cancellation patterns at product level.
- **Commercial reporting** — Reconcile sales metrics across order statuses before comparing periods or discussing performance.

## Dashboard

<!-- Optionally attach an overview image below after exporting the public-safe report. -->

### 1. Landing page

<!-- Attach 01_Landing_Page.png here. -->

### 2. Sales

<!-- Attach 02_Sales.png here. -->

### 3. Orders

<!-- Attach 03_Orders.png here. -->

### 4. Customer analysis

<!-- Attach 04_Customer_Analysis.png here. -->

### 5. Key Influencer

<!-- Attach 05_Key_Influencer.png here. -->

### 6. AI analysis

<!-- Attach 06_AI_Analysis.png here. -->

**Try it.** Open the PBIX in Power BI Desktop. On **Sales**, right-click a product category and drill through to **Orders**. Review the transactions, then use **Clear All** on the Orders page to reset the view.

## Key findings

| Finding | Result |
| --- | ---: |
| Peak month for completed-order revenue | December 2024 · $185,241 |
| Electronics share of completed-order revenue | 68.6% |
| Completed-order revenue from Apple iPad 10th Generation | $756,116 |
| 2025 order value across all statuses through 12 April | $596,252 |
| 2025 completed-order revenue through 12 April | $453,806 |

- **Customer mix.** In the report, customers aged 35–44 accounted for **10.4%** of profiles and **41.6%** of revenue. Customers aged 18–24 accounted for **45.5%** of profiles and **7.8%** of revenue.
- **Cancellation signal.** In the Key Influencers analysis, orders for Crocs Kids’ Classic Clogs were **1.72×** as likely to be cancelled as orders for other products in the comparison.

## Business recommendations

Review inventory and fulfilment plans for Electronics before peak periods. Investigate stock availability, variant selection and fulfilment issues for products flagged by the cancellation analysis. Test a first-purchase offer for customers aged 18–24 against a control group, tracking conversion and margin after discounts.

## Design and limitations

- **Status definitions.** The 2025 all-status figure includes completed, shipped, cancelled and pending orders. Use the completed-order figure when discussing completed revenue.
- **Time coverage.** April 2025 ends on the 12th. Compare like-for-like dates before interpreting the monthly trend or year-over-year changes.
- **Interpretation.** Key Influencers identifies associations within the selected data. Check operational records before attributing cancellations to a specific cause.

## Files and sources

- [Project.pbix](Project.pbix) — Interactive Power BI report.
- [Source_Data.zip](Source_Data.zip) — Source tables accompanying the public version of the report.

Analysis and dashboard by Bluce Li.
