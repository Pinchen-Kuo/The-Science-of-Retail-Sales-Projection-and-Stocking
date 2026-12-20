# The Science of Retail Sales Projection and Stocking

### E-commerce Sales Analytics & Inventory Optimization

![SQL](https://img.shields.io/badge/SQL-Data_Analytics-4479A1)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![BigQuery](https://img.shields.io/badge/Google_BigQuery-4285F4?logo=googlebigquery&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Business_Intelligence-E97627)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)

## 1. Project Team

**Boston University | Questrom School of Business**

**BA775 － Business Analytics Toolbox | Fall 2025**

Contributors: Parisha Patel, Ansh Gupta, Danish Azmi, Jingyao Wang, Pin-Chen Kuo, Keane Albright

This project was completed collaboratively as part of the Master of Science in Business Analytics (MSBA) program.

## 2. Presentation Slide

[The Science of Retail Sales Projection and Stocking - slides]([https://docs.google.com/presentation/d/1LD90JZ2unVl52zg-YjtDRSX9swV7mlM_/edit?usp=sharing&ouid=108257931665332885048&rtpof=true&sd=true](https://drive.google.com/file/d/1RJ1tdbS2Bsr5bvpN3C3lqGKtiAT1aw0d/view?usp=drive_link))

## 3. Project Overview

This project explores Amazon e-commerce sales data to identify key drivers of retail performance, customer purchasing behavior, and fulfillment efficiency.

By integrating transactional sales data with SKU-level product information, we conducted SQL-based exploratory data analysis (EDA) using Google BigQuery and developed interactive Tableau dashboards to translate complex datasets into actionable business insights.

The project aims to support data-driven decision-making in inventory planning, product assortment, promotional strategies, and fulfillment optimization, while establishing a foundation for future demand forecasting.

## 4. Business Problem

E-commerce retailers face significant challenges in managing fluctuating customer demand, maintaining optimal inventory levels, and ensuring reliable order fulfillment.

Without a clear understanding of demand patterns and operational performance, retailers may experience stockouts, excess inventory, order cancellations, and missed revenue opportunities.

This project addresses the following business objectives:

- Identify high-performing product categories, SKUs, and sizes.
- Understand geographic demand patterns and customer purchasing behavior.
- Evaluate the relationship between promotional activities and sales performance.
- Compare B2B and non-B2B purchasing patterns.
- Assess fulfillment efficiency and order cancellation patterns.
- Generate actionable recommendations for inventory allocation and operational improvement.

## 5. Data Sources

The project utilizes two publicly available datasets from data.world.

**Data Source:** [Sales Data – data.world](https://data.world/anilsharma87/sales)

| Dataset | Description |
|---|---|
| Amazon Sale Report | Transaction-level data containing order IDs, product categories, SKUs, quantities, sales amounts, promotions, shipping details, and fulfillment status. |
| Sale Report | SKU-level product metadata containing product styles, categories, sizes, colors, and stock information. |

### Key Variables

- Order ID and Order Date
- SKU and Product Category
- Product Size and Style
- Quantity and Sales Amount
- Shipping City and State
- Promotion Status
- B2B Indicator
- Fulfillment Type
- Shipping Service Level
- Order Status and Courier Status
- Stock Quantity

The datasets were standardized and linked through SKU identifiers to connect transactional behavior with product-level attributes.

## 6. Tools & Technologies

| Tool | Application |
|---|---|
| SQL | Data cleaning, transformation, aggregation, joins, and exploratory analysis |
| Google BigQuery | Cloud-based data storage, processing, and SQL execution |
| Python | BigQuery API integration and query result processing |
| Google Colab | Interactive analytical environment and project documentation |
| Tableau | Interactive dashboards and business intelligence visualization |
| ERD | Relational data modeling and dataset integration |

### SQL Techniques

- Common Table Expressions (CTEs)
- JOIN operations
- Window functions
- Conditional aggregation
- CASE WHEN statements
- String manipulation
- Data type conversion
- GROUP BY and ORDER BY
- COUNT DISTINCT and COUNTIF

## 7. Analytical Workflow

1. **Data Collection**
   - Acquired transactional sales data and product metadata.

2. **Data Cleaning and Transformation**
   - Removed redundant and undocumented fields.
   - Standardized city and state names using postal codes.
   - Unified inconsistent SKU formats.
   - Corrected date formats and courier status inconsistencies.
   - Addressed missing values and data type issues.

3. **Data Integration**
   - Designed an Entity Relationship Diagram (ERD).
   - Created cleaned tables in Google BigQuery.
   - Connected sales transactions with product metadata using SKU identifiers.

4. **Exploratory Data Analysis**
   - Conducted SQL-based descriptive and comparative analysis across four business themes.

5. **Data Visualization**
   - Developed interactive Tableau dashboards to communicate key business metrics and analytical findings.

6. **Business Recommendations**
   - Translated analytical findings into inventory, marketing, and operational recommendations.

## 8. Exploratory Data Analysis

The analysis was structured around four interconnected themes to understand what sells, who buys, how orders are fulfilled, and which products demonstrate recurring demand.

### Theme 1: Sales Performance & Product Insights

**Objective:** Identify major revenue drivers and product demand patterns to support assortment and inventory planning.

Key findings:

- Sets, Kurtas, and Western Dresses account for approximately 90% of total category revenue.
- Medium (M) and Large (L) are the most demanded sizes.
- Sales performance is highly concentrated within a limited number of product categories.
- Exploratory SKU-level comparisons did not reveal a clear relationship between higher prices and cancellation rates.

**Business implication:** Prioritize inventory allocation toward high-performing categories and high-demand sizes while monitoring category concentration risk.

### Theme 2: Customer Behavior & Segmentation

**Objective:** Understand purchasing patterns across geographic markets, promotional groups, and customer segments.

Key findings:

- Sales demand is concentrated in major metropolitan cities, including Bengaluru, Hyderabad, Mumbai, Chennai, and New Delhi.
- Average transaction amounts remain relatively consistent across major urban markets.
- Promotional transactions have approximately 12.5% higher average recorded amounts than non-promotional transactions.
- B2B transactions show approximately 8.2% higher average recorded amounts than non-B2B transactions.
- Bulk purchasing remains uncommon, even among B2B buyers.

**Business implication:** Develop geographically targeted marketing strategies, evaluate promotional effectiveness, and explore tailored B2B incentives.

### Theme 3: Operational Efficiency & Fulfillment Performance

**Objective:** Evaluate order completion, cancellation patterns, and fulfillment performance.

Key findings:

- Approximately 14.2% of transaction records are classified as canceled.
- Fulfillment by Amazon (FBA) generates more than twice the revenue of Fulfillment by Merchant (FBM).
- FBA demonstrates stronger observed shipping outcomes and higher sales volume.
- Average transaction amounts are relatively similar across fulfillment methods, suggesting that FBA's revenue advantage is primarily volume-driven.
- Expedited shipping contributes a larger share of overall cancellations, although within-service cancellation rates require separate evaluation.

**Business implication:** Evaluate opportunities to expand FBA adoption for high-demand SKUs and improve shipping service reliability.

### Theme 4: Time Trends & Seasonality

**Objective:** Explore recurring SKU-level demand to inform replenishment and future demand forecasting.

Key findings:

- Sales activity is concentrated among a small subset of high-performing SKUs.
- Western Dresses, Kurtas, and Sets contain several of the most frequently purchased products.
- Multi-unit purchases are relatively uncommon across the product assortment.
- Recurring SKU sales provide a starting point for identifying high-velocity products.

**Business implication:** Strengthen SKU-level demand monitoring and develop dynamic replenishment strategies for consistently high-performing products.

## 9. Key Findings at a Glance

| Metric | Finding |
|---|---|
| Revenue concentration | Approximately 90% from the top three product categories |
| Highest-demand sizes | M and L |
| Promotional transaction amount | Approximately ₹674 vs. ₹599 without promotions |
| B2B transaction amount | Approximately ₹701 vs. ₹648 for non-B2B |
| Cancellation rate | Approximately 14.2% of transaction records |
| FBA revenue | Approximately 2.2 times FBM revenue |
| Maximum recorded quantity | 15 units |

These findings highlight the importance of product-level inventory planning, customer segmentation, and fulfillment performance monitoring.

## 10. Interactive Tableau Dashboards

Two interactive Tableau dashboards were developed to communicate analytical findings and support business decision-making.

### Dashboard 1: Product Performance & Market Intelligence

Focus areas:

- Product and category performance
- Geographic demand distribution
- Sales and revenue patterns
- Market segmentation

[View Interactive Dashboard 1](https://public.tableau.com/app/profile/parisha.patel1541/viz/ProductPerformanceandMarketIntelligence/ProductPerformanceMarketIntelligence?publish=yes)

### Dashboard 2: Operations & Customer Journey Analytics

Focus areas:

- Fulfillment performance
- Order and shipping outcomes
- Customer purchasing behavior
- Operational performance indicators

[View Interactive Dashboard 2](https://public.tableau.com/app/profile/parisha.patel1541/viz/OperationsandCustomerJourneyAnalysis/OperationsCustomerJourneyAnalytics?publish=yes)

## 11. Business Recommendations

### Prioritize Inventory Allocation

Allocate inventory toward high-performing product categories and high-demand sizes to reduce stockout risk and improve warehouse utilization.

### Strengthen SKU-Level Replenishment

Develop SKU-level demand monitoring and dynamic replenishment strategies to better anticipate demand fluctuations and minimize missed sales opportunities.

### Optimize Fulfillment Strategy

Evaluate the feasibility and cost-effectiveness of shifting selected high-demand SKUs toward Amazon-managed fulfillment.

### Reevaluate Expedited Shipping Policies

Investigate cancellation drivers and improve delivery accuracy, service-level forecasting, and expedited shipping eligibility.

### Enhance Customer Segmentation

Collect anonymized customer identifiers to enable retention analysis, customer lifetime value modeling, and more personalized marketing strategies.

## 12. Challenges & Limitations

- **Data Quality:** Inconsistent SKU formats, missing values, undocumented fields, and mixed data types required extensive preprocessing.
- **Data Integration:** Differences in product identifiers and category definitions created challenges when linking the datasets.
- **Customer Identification:** The absence of unique customer identifiers prevents reliable customer-level repeat purchase, retention, and lifetime value analysis.
- **Promotion Selection Bias:** Higher spending among promotional transactions does not necessarily establish a causal promotional effect.
- **Limited B2B Sample:** The relatively small B2B segment limits the generalizability of customer segmentation findings.
- **Fulfillment Confounding:** Differences in product mix, seller characteristics, and shipping requirements may influence fulfillment outcomes.
- **Metric Granularity:** Some average order value calculations use transaction-row averages rather than aggregated order-level totals.
- **Seasonality:** Recurring SKU sales were explored, but formal time-series seasonality and forecasting models were not implemented.

## 13. Future Improvements

Potential extensions of this project include:

- Develop SKU-level time-series demand forecasting models.
- Implement ABC analysis for inventory prioritization.
- Estimate safety stock and optimal reorder points.
- Conduct controlled experiments to evaluate promotional effectiveness.
- Develop predictive models for order cancellation risk.
- Perform customer retention and lifetime value analysis when customer identifiers become available.
- Evaluate fulfillment profitability using shipping, storage, and operational cost data.

## 14. Skills Demonstrated

- SQL and Cloud-based Data Analytics
- Data Cleaning and Transformation
- Relational Data Modeling
- Exploratory Data Analysis
- Customer Segmentation
- Retail and E-commerce Analytics
- Inventory Planning
- Operational Performance Analysis
- Tableau Dashboard Development
- Business Intelligence and Data Storytelling
- Data-driven Business Recommendations

## 15. Conclusion

This project demonstrates how SQL-based analytics and business intelligence can transform raw e-commerce transaction data into actionable retail insights.

By connecting product performance, customer behavior, and fulfillment outcomes, the analysis identifies opportunities to improve inventory allocation, promotional strategies, and operational efficiency.

The findings provide an analytical foundation for future demand forecasting and more effective retail decision-making.

## Acknowledgments

This project was developed for academic and educational purposes using publicly available datasets.

Generative AI tools were used to support conceptual understanding, SQL query refinement, and documentation. Analytical outputs and interpretations were reviewed by the project team.
