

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
<br>

The interactive Power BI dashboard and supporting visualizations used for the analysis can be downloaded [here](https://github.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/blob/main/reports/Sales_Project.pbix).
<br>

The Python code used to clean and prepare the data for the dashboard can be found [here](https://github.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/blob/main/notebooks/Data_Cleaning_in_Pandas.ipynb).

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
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/MOM.png" width="650">
</h1>

<p>
In January, the company's revenue recorded a sharp 43% decline compared to the previous month. Potential contributing factors may include a seasonal decline in consumer demand following the holiday period, as well as increased competition from companies launching post-holiday promotional campaigns.
</p>
<h2 align="center">Product performance</h2>
<h4 align="center">88% of the company's orders are from just three products</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Product_Perfomance.png" width="750">
</h1>

<table>
<tr>
<td width="33%" valign="top">
<h3 align="center">Best-Selling Products</h3>
<p>&bull;&nbsp; Three products account for 88% of the company's orders: the Nintendo Switch (49%), 27in 4K Gaming Monitor (21%), and JBL Quantum 100 Gaming Headset (18%).</p>
<p>&bull;&nbsp; However, their contributions to total revenue differ considerably. The 27in 4K Gaming Monitor generates the largest share of revenue, while the JBL Quantum 100 Gaming Headset contributes less than 2%.</p>
<p>&bull;&nbsp; The remaining four products collectively account for less than 12% of all orders.</p>
</td>
<td width="34%" valign="top">
<h3 align="center">Revenue Performance by Product</h3>
<p>&bull;&nbsp; The 27in 4K Gaming Monitor has demonstrated consistently strong sales performance, generating $2,473,669 in revenue (32% of total revenue). It is the company's highest revenue-generating product overall.</p>
<p>&bull;&nbsp; The second- and third-highest revenue contributors are the Nintendo Switch, generating $2,117,966 (28%), and the Sony PlayStation 5 Bundle, generating $2,009,548 (27%).</p>
<p>&bull;&nbsp; Notably, the Sony PlayStation 5 Bundle is also the most expensive product, with an average selling price of $1,653. As a result, even relatively small fluctuations in its sales or return volume can have a significant impact on the company's overall revenue.</p>
<p>&bull;&nbsp; These three products generate the largest share of total revenue and will therefore be selected for further in-depth analysis.</p>
</td>
<td width="33%" valign="top">
<h3 align="center">Underperforming Products</h3>
<p>&bull;&nbsp; The Razer Pro Gaming Headset and Dell Gaming Mouse are the weakest-performing products, each contributing less than 1% of total revenue and orders.</p>
<p>&bull;&nbsp; Both products are relatively new, having been introduced in early 2025. Their limited sales performance suggests that additional measures may be needed to stimulate demand and strengthen their market position.</p>
<p>&bull;&nbsp; The Razer Pro Gaming Headset generated only $1,970 in revenue from 15 units sold, showing extremely low demand compared to other products. Furthermore, no sales were recorded in several months.</p>
<p>&bull;&nbsp; The Dell Gaming Mouse generated $45,584 in revenue. However, this result was largely driven by a temporary sales peak between September 2025 and February 2026, while sales outside this period were considerably lower.</p>
</td>
</tr>
</table>
<h4 align="center">Product Sales Surget in 2025 but where not Sustained at the Higher Levels</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Product_Sales.png" width="700">
</h1>
<h2 align="center">Refund Rates</h2>
<h4 align="center">27in 4K Gaming Monitor – Highest Refund Amount and Refund Rate by Units.</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Refunds.png" width="700">
</h1>
<p>
  
-	The 27in 4K Gaming Monitor and Nintendo Switch have consistently recorded the highest refund rates over the three-year period. Combined, refunds for these two products reduced the company's revenue by $786,637 over the reporting period.
  
-	In 2024–2025, the Sony PlayStation 5 Bundle and Lenovo IdeaPad Gaming 3 also recorded high refund amounts, resulting in a combined revenue reduction of $394,853. However, the situation improved considerably in 2026, with the combined refund amount falling to just $54,416.

-	In contrast, the JBL Quantum 100 Gaming Headset has the lowest refund rate among all products, at just 3%. It is also the company's cheapest product and one of its best-selling items, with 5,386 units sold and only 172 returned. This low refund rate may indicate a high level of customer satisfaction and positive product performance. However, its relatively low price could also play a role, as customers may be less likely to initiate returns for lower-value purchases.

</p>
<h2 align="center">Marketing Channel Effectiveness</h2>
<h4 align="center">Direct Remains the Dominant Source of Revenue, although its Share of Total Revenue has Declined from 86% to 76%.</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Marketing_Channels.png" width="750">
</h1>
<p>
  
**Revenue Distribution by Marketing Channel**
  
-	Direct remains the dominant sales channel, generating $6.39 million in total revenue.
  
- In contrast, Social Media contributed the smallest amount, generating only $154K, or approximately 2% of total revenue.

- Despite some positive revenue trends, Affiliate and Paid Search remain relatively small contributors to overall sales, with their revenue shares 7% in 2026. This highlights potential opportunities to expand customer acquisition through these channels and strengthen partnerships with affiliate publishers.
  
**Revenue Decline in 2026**

-	The decline in revenue in 2026 was driven by two channels: direct and email.
  
-	Revenue generated through direct reached $1,620,863. This decline was observed across all highest revenue-generating products, which recorded revenue decreases ranging from 24% to 52%.
   
- Email revenue also dropped sharply, generating only $124,813 in 2026. Similar to direct, all highest revenue-generating products experienced a decline in revenue through this channel, ranging from 37% to 70%.
  
**Average Order Value by Marketing Channel**

- AOV across most marketing channels remains relatively close to the overall average of $284, with some differences between channels.
  
- Direct generates the highest average order value, at $308 per order.
  
-	In contrast, email and paid search record the lowest AOVs, at $217 and $220, respectively. This creates an opportunity to review the strategies used in these channels and explore ways to increase their average order value.

</p>
<h4 align="center">Revenue Decline Across Top-Selling Products in Direct and Email Channels 
(Q1–Q3 2025 vs. Q1–Q3 2026)
</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Decline_in_Direct_and_Email_Channels.png" width="750">
</h1>
<p>
<h2 align="center">Regional Results</h2>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Regional_Results.png" width="750">
</h1>
<p>

<table>
<tr>
<td width="40%" valign="top">
<img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Product_By_Regions.png" width="400">
</td>
<td width="60%" valign="top">
<p><strong>North America is the largest revenue contributor across all Tech Hub products.</strong></p>
<p>&bull;&nbsp; Accounts for an average of 53% of total revenue per product.</p>
<p>&bull;&nbsp; Generated $1.2 million in revenue in the first three quarters of 2026.</p>
<hr>
<p><strong>In contrast, Latin America is the weakest-performing region.</strong></p>
<p>&bull;&nbsp; Each product contributes only around 5% of its total revenue on average.</p>
<p>&bull;&nbsp; Generated approximately $100K in revenue in the first three quarters of 2026.</p>
<hr>
<p><strong>North America accounted for the largest share of the company's revenue decline in 2026.</strong></p>
<p>&bull;&nbsp; Lower sales volumes of the <strong>27-inch 4K Gaming Monitor</strong> and <strong>Nintendo Switch</strong> resulted in revenue declines of 29% and 20%, respectively.</p>
<p>&bull;&nbsp; <strong>Sony PlayStation</strong> was the only product in North America to recover to its 2025 revenue level, generating $440K in the first three quarters of 2026, while revenue in other regions fell by 60% to 72%.</p>
<hr>
<p><strong>Sony PlayStation sales in EMEA have reached a critical low.</strong></p>
<p>&bull;&nbsp; Generated only <strong>$30K in revenue in Q2–Q3 2026</strong>, compared with <strong>$50K in Q1 2026</strong>, with no sales recorded in March or April 2026.</p>
</td>
</tr>
</table>
</p>
<h4 align="center">Product Revenue Performance by Region
</h4>
<h1 align="center">
  <img src="https://raw.githubusercontent.com/SemdiankinaHalyna/Tech-Hub-Ecommerce-Analysis/main/Screenshots/Regional_Results_USD.png" width="750">
</h1>
<p>
<h2 align="center">Recommendations</h2>
<table>
<tr>
<th width="6%">Priority</th>
<th width="34%">Action</th>
<th width="14%">Owner</th>
<th width="26%">Expected Impact</th>
<th width="20%">Metric to Track</th>
</tr>
<tr>
<td align="center"><strong>P0</strong></td>
<td>Implement regular plan-vs-actual analysis of revenue and key business metrics, broken down by working days, and monitor the results weekly.</td>
<td>Finance / FP&A</strong></td>
<td>This will help identify underperforming metrics, determine the causes of deviations, and set specific operational actions <strong>to ensure revenue targets are met</strong>.</td>
<td>Number of orders, AOV, number of leads, CPL, CAC, conversion rate</td>
</tr>
<tr>
<td align="center"><strong>P0</strong></td>
<td>Build repeat-purchase email sequences, replenishment reminders, and “next product” recommendations.</td>
<td>Marketing/CX</td>
<td>Convert 10% of one-time buyers to repeat buyers <strong>→ ~ $394K incremental revenue</strong></td>
<td>Repeat Purchase Rate (RPR), Customer Lifetime Value (LTV)</td>
</tr>
<tr>
<td align="center"><strong>P0</strong></td>
<td>Root-cause analysis on the 27in 4K Gaming Monitor and Nintendo Switch refunds: customer surveys, return reason categorization, Listing Accuracy Audit.</td>
<td>Product / Ops</td>
<td>Reduce the 27in 4K Gaming Monitor and Nintendo Switch refunds by 30% <strong>→ ~ $62K annual savings</strong></td>
<td>Refund rate (Target: < 8%)</td>
</tr>
<tr>
<td align="center"><strong>P0</strong></td>
<td>Recover Sony PlayStation sales in EMEA: leverage remarketing and targeted advertising.</td>
<td>Marketing</td>
<td>Close 50% of the 2025–2026 sales volume gap <strong>→ ~ $63K incremental revenue</strong></td>
<td>Units sold (Target: 37 units), revenue</td>
</tr>
<tr>
<td align="center"><strong>P1</strong></td>
<td>Increase average order value (AOV) through expanding the product range, promotional offers, product bundles, cross-selling complementary products, and upselling higher-priced alternatives during the sales process.</td>
<td>Marketing / Sales</strong></td>
<td>Increase AOV by 15% <strong>→ ~ $432K annual incremental revenue</strong></td>
<td>AOV, Items per Order (IPO), Gross Profit per Order</td>
</tr>
<tr>
<td align="center"><strong>P1</strong></td>
<td>Adjust sales, inventory, and marketing plans to account for seasonal demand fluctuations.</td>
<td>Finance / Marketing / Operations</td>
<td>This will <strong>improve operational efficiency and more effective resource allocation</strong> throughout the year.</td>
<td>Revenue, Units Sold, Forecast Accuracy, Stockout Rate</td>
</tr>
<tr>
<td align="center"><strong>P2</strong></td>
<td>Improve the sales performance of the Razer Pro Gaming Headset: increase product visibility, introduce cross-selling and product bundles, optimise the product page to increase conversion, develop targeted marketing campaigns.</td>
<td>Marketing / Sales</strong></td>
<td>Increase units sold to 500 units <strong>→ ~ $66K incremental revenue</strong></td>
<td>Units Sold, revenue, Gross Profit Margin</td>
</tr>
<tr>
<td align="center"><strong>P2</strong></td>
<td>A/B test email campaigns and introduce segmented email marketing to increase both order volume and email channel AOV.</td>
<td>Marketing</td>
<td>Close 50% of email-to-direct AOV gap <strong>→ ~ $27K incremental revenue</strong></td>
<td>Email channel AOV (Target: $262), Revenue by email channel</td>
</tr>
<tr>
<td align="center"><strong>P2</strong></td>
<td>Review Social Media advertising spend: reallocate the budget towards the most effective marketing channels based on return on investment.</td>
<td>Marketing</td>
<td><strong>Improve advertising efficiency</strong></td>
<td>CAC, Revenue by Channel, ROMI, LTV</td>
</tr>
</table>
