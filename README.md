**Bancassurance Leads Performance**

A Business Intelligence dashboard for Executive Management (C-Level) to track, analyze, and optimize Bancassurance lead generation, conversion efficiency, and distribution-channel performance.

1. Background

In the Bancassurance sector, cross-selling insurance products through banking partners requires granular tracking of the sales funnel from raw lead generation to policy issuance. Management often faces challenges in tracking real-time conversion bottlenecks, evaluating agent productivity without performance skew, and monitoring regional revenue distribution.

2. Objectives  
- Funnel Optimization: Monitor transition rates across application stages (Submitted, In Review, Approved, Rejected, Cancelled).  
- Agent Performance Tracking: Rank top-performing agents dynamically while maintaining accurate global portfolio aggregation.  
- Product & Channel Insights: Identify revenue-driving product categories and branch performance across regions.  

3. Dashboard Previews

Page 1: Executive Summary

Provides a high-level overview of portfolio health, total leads, conversion rates, and monthly premium trends. Key metrics & business calculations:

| Metrics Name | Definition |
| :---- | :---- |
| Total Leads | Count of distinct leads created in the period |
| \--- | \--- |
| Conversion Rate (%) | Ratio of approved policies to total leads |
| \--- | \--- |
| Total Customers | Count of distinct customer id in the period. |
| \--- | \--- |
| Premium Amount (IDR) | Total premium value across leads, dynamically filtered by application status. |
| \--- | \--- |
| Avg Premium per Lead | Average premium generated per prospective lead. |
| \--- | \--- |

Page 2 : Product & Premium Performance

Focuses on product breakdown, category contributions, and average premium per policy.

| Metrics Name | Definition |
| :---- | :---- |
| Top Category Based on Premium (Treemap) | Breakdown of total premium volume aggregated by insurance product category |
| \--- | \--- |
| Top Product Based on Premium (Bar Charts) | Ranking of individual insurance products by total premium volume and average premium per policy. |
| \--- | \--- |
| Cumulative Loading Amount by Product (Waterfall Chart) | Cumulative running sum of additional premium loading or discounts across all insurance products leading to the grand total. |
| \--- | \--- |

Page 3 : Customer Profile & Distribution Channel

Focuses on customer demographics, income-age distributions, occupation mix, and sales performance across agents and bank branches.

| Metrics Name | Definition |
| :---- | :---- |
| Income vs Age Group Distribution (Heatmap / Matrix) | Premium contribution matrix segmenting customers by income levels and age brackets. |
| \--- | \--- |
| Customer Distribution by Occupation (Bar Chart) | Total count of distinct customers categorized by their primary occupation. |
| \--- | \--- |
| Agent Performance (Stacked Bar Chart) | Ranking of top-performing sales agents based on total distinct leads processed, broken down by application status stages. |
| \--- | \--- |
| Branch Performance (Bar Chart by Region) | Total premium amount generated across different bank branches, grouped by geographic regions. |
| \--- | \--- |

4. Repository Structure

leads-bancassurance-performance/

├── Assets/ \# Dashboard screenshots and preview images
│   ├── 01_executive_summary.png
│   ├── 02_product_and_premium_performance.png
│   └── 03_customer_profile_and_distribution_channel.png

├── data\_dictionary.md/ \# Schema and column definitions

├── README.md \# Project documentation

5. How to Access & Explore

   Interactive Online Access:

Click the link below to open the dashboard directly in your web browser via Tableau Public:

🔗 [Access Live Tableau Public Dashboard](https://public.tableau.com/app/profile/dinar.rahayu/viz/leads_dashboard_postgres_live/ExecutiveSummary)

&nbsp;

6. Author & Contact

Data Analyst / BI Specialist

LinkedIn: [linkedin.com/in/drahayu25](http://linkedin.com/in/drahayu25)


Portfolio: github.com/rhydinar
