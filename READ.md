\# Olist E-Commerce Business Performance Analysis Dashboard | Power BI



\## Project Overview



This project focuses on analyzing the business performance of an e-commerce marketplace using the Brazilian Olist E-Commerce dataset.



The objective of this project was to transform raw transactional data into meaningful business insights through data cleaning, data modelling, DAX calculations, and interactive dashboard development using Power BI.



The dashboard helps business stakeholders understand revenue performance, customer behavior, product category trends, payment preferences, customer satisfaction, and delivery efficiency.



\## Business Problem



E-commerce businesses generate large volumes of transactional data, but raw data alone does not provide actionable insights.



This project addresses key business questions:



\- How is revenue performing over time?

\- Which product categories contribute the highest revenue?

\- Which regions have the highest customer concentration?

\- What payment methods are preferred by customers?

\- How satisfied are customers with their purchases?

\- How efficient is the delivery process?



\## Dataset



Dataset:

Brazilian E-Commerce Public Dataset by Olist



The dataset contains real-world e-commerce transactions from a Brazilian marketplace.



The analysis uses the following tables:



\- Customers

\- Orders

\- Order Items

\- Products

\- Sellers

\- Payments

\- Reviews

\- Product Category Translation



The dataset contains information about:



\- Customer locations

\- Order transactions

\- Product details

\- Seller information

\- Payment behaviour

\- Customer reviews

\- Delivery performance



\## Data Analytics Workflow



The project workflow followed an end-to-end analytics process:



Raw CSV Data



↓



Data Cleaning and Transformation using Power Query



↓



Data Modelling and Relationship Creation



↓



DAX Measures Development



↓



Interactive Power BI Dashboard



↓



Business Insights and Recommendations



\## Data Modelling



A relational data model was created using a star-schema approach to enable efficient analysis and interactive filtering.



\### Dimension Tables



\- Customers

\- Products

\- Sellers

\- Category



\### Fact Tables



\- Orders

\- Order Items

\- Payments

\- Reviews



Relationships were created using primary and foreign keys to connect customers, orders, products, sellers, payments, and reviews.



\## Dashboard Pages



\## 1. Executive Overview Dashboard



Purpose:

Provides a high-level overview of overall marketplace performance.



Key KPIs:



\- Total Revenue

\- Total Orders

\- Total Customers

\- Average Order Value

\- Average Customer Review Score



Visual Analysis:



\- Monthly revenue trends

\- Revenue contribution by product category

\- Geographic customer analysis

\- Interactive year, category, and state filters



\## 2. Product \& Customer Insights Dashboard



Purpose:

Provides deeper analysis of product performance and customer behavior.



Analysis Included:



\- Top revenue-generating product categories

\- Customer distribution by Brazilian states

\- Payment method analysis

\- Customer satisfaction distribution

\- Product portfolio analysis

\- Seller performance overview

\- Delivery performance analysis



\## 3. User Guide \& Business Insights



Purpose:

Helps users understand and interact with the dashboard.



Includes:



\- Dashboard navigation instructions

\- Filter usage guidance

\- KPI explanations

\- Business insights summary



\## Key Performance Indicators (DAX)



\### Total Revenue



```DAX

Total Revenue =

SUM('Order Items'\[price]) +

SUM('Order Items'\[freight\_value])



Total Orders

Total Orders =

DISTINCTCOUNT(Orders\[order\_id])

Total Customers

Total Customers =

DISTINCTCOUNT(Customers\[customer\_unique\_id])

Average Order Value

Average Order Value =

DIVIDE(

&#x20;   \[Total Revenue],

&#x20;   \[Total Orders],

&#x20;   0

)

Average Review Score

Average Review Score =

AVERAGE(Reviews\[review\_score])

Dashboard Features



The dashboard includes:



Interactive slicers

Cross-filtering between visuals

KPI cards

Time-series analysis

Product category analysis

Customer geographic analysis

Payment behaviour analysis

Customer satisfaction analysis

Page navigation

Business insights section

Key Business Insights

The marketplace processed nearly 99K orders, providing a strong foundation for performance analysis.

Revenue performance varies significantly across product categories.

Customer distribution shows strong concentration in specific Brazilian states.

Customer satisfaction remains high with an average review score above 4.

Credit card payments represent the dominant payment method.

Delivery performance analysis highlights opportunities for logistics improvement.

Power BI Dashboard File



The complete Power BI dashboard file (.pbix) is available here:(https://drive.google.com/file/d/1y142O\_vX5V3r8Owwaep91stkEO\_NdTEq/view?usp=sharing)





Dashboard Preview



Add dashboard screenshots:



Executive Overview Dashboard

Product \& Customer Insights Dashboard

User Guide \& Insights Dashboard

Project Structure

Olist-Ecommerce-PowerBI-Dashboard





Dataset

&#x20;   Customer data

&#x20;   Order data

&#x20;   Product data

&#x20;   Seller data

&#x20;   Payment data

&#x20;   Review data





PowerBI

&#x20;   Olist\_Ecommerce\_Performance\_Dashboard.pbix





Screenshots

&#x20;   Executive\_Overview.png

&#x20;   Product\_Customer\_Insights.png

&#x20;   User\_Guide.png





README.md

Skills Demonstrated

Power BI Dashboard Development

Power Query ETL

Data Cleaning

Data Modelling

DAX Calculations

KPI Development

Interactive Data Visualization

Business Intelligence Reporting

Data Storytelling

Tools Used

Power BI Desktop

Power Query

DAX

Excel

GitHub

Author



Srija Chintam



Data Analyst | Business Intelligence | Data Visualization



Technical Skills:



Power BI | Tableau | SQL | Python | Excel | Pandas

