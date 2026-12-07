

<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Tech_Hub_.png" width="300">
  <br>
  Ecommerce Performance Report
</h1>

<h2 align="center">Client Background</h2>

**Tech Hub**, established in 2023, is a US-based e-commerce company specializing in consumer electronics and accessories, serving customers worldwide through its website and mobile app.

The company has built a customer base of nearly **20,000** and processed over **27,600** transactions, generating more than **$7 million** in revenue.

The available e-commerce dataset covers multiple business areas, including sales performance, product performance, regional sales, marketing channels, and operational efficiency. Despite the breadth of available data, these insights had not previously been fully explored.

Reporting to the Head of Operations, an in-depth analysis was conducted to evaluate Tech Hub's business performance over the past seversal years (2024–2026), with 2026 representing a partial reporting period. This comprehensive review provides valuable insights that internal cross-functional teams will utilise to streamline processes and enhance Tech Hub commercial performance. The key findings and recommendations focus on the following areas:

#### **Northstar Metrics**
-	**Sales Trends – Evaluating historical sales patterns using key metrics such as sales revenue, number of units sold, and average order value (AOV) to assess year-over-year growth and identify seasonal patterns.**
-	**Product Performance – Analysing product performance to identify top-selling products and those contributing the largest share of revenue, and use these insights to support product-specific business decisions.**
-	**Marketing Channel Effectiveness – Analysing customer acquisition channels to evaluate their effectiveness, identify potential growth opportunities, and optimize marketing budget allocation.**
-	**Refund Rate Analysis – Analysing individual products by refund frequency and revenue impact to inform strategic product decisions.**
-	**Regional results – Evaluating regional demand and product performance within the regions to identify areas for improvement.**

<h2 align="center">Data Structure Overview</h2>
The database structure as seen below consists of four tables:

orders, customers, geo_lookup, and order_status, with a total row count of 27,620 records.
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/ERD.png" width="600">
  <br>
  <h1 align="center">Executive summary</h1>

 <h2 align="center">Overview of Findings</h2>

Throughout 2024 and 2025, the company demonstrated a consistent upward trend in monthly revenue, increasing from approximately $100K in January 2024 to $5.5M in December 2025. Following this peak, revenue declined sharply, reaching approximately $235K in August 2026, which was close to the average monthly revenue over the entire reporting period.

In September 2026, revenue increased by approximately 40%. This growth may be associated with seasonal demand, as a similar pattern was observed in previous years.
Overall, from January to September 2026, the company's revenue decreased by nearly 24% compared to the same period in 2025. During the same period, the number of orders declined by 20%, while Average Order Value (AOV) decreased by 5%.

The significant revenue spike in 2025 may have been influenced by macroeconomic factors. Consequently, the subsequent decline in 2026 could partly reflect a return to previous market conditions. However, to gain a more comprehensive understanding of the factors behind this decline, the following sections examine other potential contributors to the company's performance and highlight key opportunities for improvement.

<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Dashboard.png" width="780">
  <br>
<h2 align="center">YoY Sales Trends</h2>

Starting in March 2026, the company experienced a sustained year-over-year revenue decline, with an average monthly decrease of approximately 37% across seven consecutive months.

The number of orders followed a similar downward trend, with an average monthly year-over-year decline of approximately 32%. This suggests customer retention, pricing, or product market fit issues. Tech Hub may need re-strategize through marketing promotions or change in pricing.

Meanwhile, AOV showed relatively minor negative fluctuations, suggesting that the decline in revenue was primarily driven by a reduction in order volume rather than a substantial decrease in average order value.

Despite this downward trend, performance across all three key metrics during the first three quarters of 2026 remained above the 2024 baseline. Revenue and order count were 99% and 64% higher, respectively, compared to the same period in 2024.
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/YOY.png" width="800">
  <br>
<h2 align="center">MoM Sales Trends</h2>
<h4 align="center">Sales performance exhibits seasonal fluctuations, while Average Order Value (AOV) remains relatively stable</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/MOM.png" width="680">
</h1>

<p>
In January, the company's revenue recorded a sharp 43% decline compared to the previous month. Potential contributing factors may include a seasonal decline in consumer demand following the holiday period, as well as increased competition from companies launching post-holiday promotional campaigns.
</p>
