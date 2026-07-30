# Business Insight Report

## 1. Executive Summary

### 1.1 Project Overview

This project analyzes the Sample Superstore dataset to evaluate sales performance, customer behavior, regional performance, and profitability. The objective is to identify business opportunities, uncover performance trends, and provide actionable insights and strategic recommendations to support data-driven business decision-making.

### 1.2 Dataset Overview

This project uses the Sample Superstore dataset, a publicly available retail dataset containing transactional records from a fictional office supplies company. The dataset includes sales transactions, customer information, product details, geographical data, and financial metrics such as Sales, Profit, Quantity, and Discount.

The dataset supports multi-dimensional business analysis by enabling the evaluation of performance across customers, products, categories, regions, and time periods. These characteristics make the dataset well suited for identifying business trends and generating actionable insights through exploratory data analysis and interactive dashboards.

Before the analysis, several preprocessing steps were performed to improve data quality. The cleaning process included removing the unnecessary `csvbase_row_id` column, standardizing column names, converting date columns into datetime format, and saving the cleaned dataset for subsequent analysis and dashboard development.

### 1.3 Analysis Overview

The analysis was conducted through a structured workflow consisting of four main stages. First, the dataset was cleaned and prepared using Python to ensure data quality and consistency. Next, exploratory data analysis (EDA) was performed to understand the distribution of sales, profit, customers, products, and regional performance while identifying key patterns and trends.

The cleaned dataset was then imported into Power BI to develop an interactive dashboard featuring key performance indicators (KPIs), customer analysis, regional sales trends, and profitability analysis. Finally, insights from both the exploratory analysis and dashboard were synthesized into business recommendations aimed at supporting data-driven decision-making.

### 1.4 Key Findings

#### 1.4.1 Overall Business Performance

The company generated over **$2.30 million** in total sales from approximately **5,000 completed orders** placed by **793 unique customers**. These transactions produced **$286.4 thousand** in total profit, resulting in an overall **profit margin of 12.5%**. These results indicate that the business maintained healthy profitability while achieving strong sales performance, providing a solid foundation for sustainable business growth.

#### 1.4.2 Customer Insight

The Consumer segment generated the highest sales, contributing more than **$1.16 million** in revenue and serving as the company's primary source of sales. Corporate and Home Office segments contributed **$0.71 million** and **$0.43 million**, respectively, suggesting opportunities to further expand revenue within business-oriented customer segments.

On average, each customer generated approximately **$2.90 thousand** in sales, with an average order value of **$458.61** and an average of **6.3 orders** per customer. These metrics indicate consistent customer purchasing activity throughout the analyzed period.

Furthermore, the Top 10 customers contributed sales ranging from **$12K to $25K**, suggesting that revenue is relatively distributed among several high-value customers rather than being heavily concentrated on a single account.

#### 1.4.3 Regional Performance

Regional analysis shows that **California** remained the company's strongest market, generating approximately **$457.7 thousand** in sales, significantly outperforming **New York ($310.9 thousand)** and **Texas ($170.2 thousand)**. This indicates that California is the company's strongest regional market and remains an important contributor to overall sales performance.

Sales performance also demonstrated an overall upward trend throughout the analysis period despite noticeable month-to-month fluctuations. The company achieved its **highest monthly sales of approximately $118.4 thousand in November 2017**, while average monthly sales reached **$47.9 thousand**, reflecting consistent business activity across multiple years.

The Monthly Sales Heatmap further reveals a clear seasonal purchasing pattern, with sales consistently increasing during the final quarter of the year, particularly in **November** and **December**. This suggests that year-end periods contribute significantly to annual revenue and should be considered during inventory planning and marketing campaigns.

Finally, the latest available year recorded a **20.4% year-over-year sales growth**, indicating that the business continued to expand compared with the previous year while maintaining positive sales momentum.

#### 1.4.4 Product Profitability

Profitability analysis reveals that **20.4% of all completed orders generated negative profit**, indicating that a considerable proportion of transactions were completed at a loss despite positive total sales performance.

At the category level, **Technology** emerged as the most profitable category, while the **Tables** sub-category consistently recorded the weakest profitability. This suggests that product profitability varies substantially across different product groups and should be considered when making inventory and pricing decisions.

Discount analysis shows a strong negative relationship between discount levels and profitability. Orders without discounts generated the highest total profit and profit margin, whereas discount levels above **20%** began producing negative profits. The **40%+ discount band** recorded the largest loss and an average profit margin of approximately **−77%**, indicating that excessive discounting significantly erodes profitability.

Product-level analysis further supports these findings. While products such as the **Canon imageCLASS series** generated the highest profits, several products—including the **Cubify CubeX series**—consistently recorded substantial losses. These results highlight the importance of optimizing product portfolios and discount strategies to maximize long-term profitability.

### 1.5 Business Recommendations

Based on the analysis, several strategic actions are recommended to improve business performance:

1. **Review Discount Policies**  
   High discount levels consistently resulted in declining profitability, with discounts above 20% generating negative profit margins. The company should evaluate promotional strategies and apply discounts more selectively to protect overall profitability.

2. **Optimize the Product Portfolio**  
   Profitable categories such as Technology should receive greater strategic focus, while consistently underperforming sub-categories and products—particularly Tables and several low-performing products—should be reviewed for pricing adjustments, supplier negotiations, or product rationalization.

3. **Leverage California While Expanding Other Markets**  
   California remains the strongest regional market and should continue to be maintained as a key revenue driver. At the same time, opportunities to expand sales performance in other high-potential regions should be explored to diversify revenue sources.

4. **Prepare for Seasonal Demand**  
   Sales consistently peak during the final quarter of the year, particularly in November. Inventory planning, marketing campaigns, and operational resources should therefore be aligned with these seasonal demand patterns to maximize revenue opportunities.

### 1.6 Executive Summary Conclusion

Overall, the analysis shows that the company maintained strong sales performance and positive profitability throughout the analyzed period. However, several improvement opportunities were identified, particularly in discount management, product profitability optimization, regional expansion, and seasonal business planning. By implementing the recommended strategies, the company can strengthen long-term profitability while sustaining future sales growth.

## 2. Sales Performance Analysis

### 2.1 Overall Sales Performance

#### 2.1.1 Sales Performance Overview

The dashboard indicates that the company generated **$2.30 million** in total sales from approximately **5,000 completed orders**, serving **793 unique customers** during the analysis period. These transactions produced **$286.4 thousand** in total profit, resulting in an overall **profit margin of 12.5%**.

In addition, the company maintained an average discount of **15.6%**, In addition, the company maintained an average discount of **15.6%**, indicating that promotional pricing was widely applied across transactions. Despite offering discounts, the business successfully maintained positive profitability, demonstrating a balanced relationship between revenue generation and profit.

#### 2.1.2 Sales Trend Analysis

The Annual Sales Trend indicates that sales performance generally improved over the analysis period, although a slight decline occurred between **2014 ($0.48 million)** and **2015 ($0.47 million)**. Following this temporary decrease, annual sales increased substantially to **$0.61 million** in **2016** and reached **$0.73 million** in **2017**, representing the highest sales performance during the four-year period.

The strong recovery after 2015 suggests that the company successfully regained sales momentum and sustained business growth in the following years. The continuous increase observed in 2016 and 2017 indicates The continuous increase observed in 2016 and 2017 indicates improving sales performance, which is further supported by the positive year-over-year growth recorded in the final year.

#### 2.1.3 Sales Performance by Category

Category-level analysis shows that all three product categories contributed relatively similar sales volumes, with **Technology** generating the highest sales of approximately **$0.84 million**, followed by **Furniture ($0.74 million)** and **Office Supplies ($0.72 million)**. This indicates that revenue generation was relatively balanced across the company's product portfolio.

However, profitability varied considerably between categories. Although Furniture generated sales comparable to Office Supplies, it produced only **$18 thousand** in total profit, significantly lower than **Technology ($145 thousand)** and **Office Supplies ($122 thousand)**.

This contrast suggests that high sales do not necessarily translate into high profitability. While Technology achieved both strong sales and strong profit performance, Furniture demonstrated substantially lower profitability despite its considerable sales volume, indicating opportunities to review pricing strategies, discount policies, or cost structures within this category.

#### 2.1.4 Regional Sales Performance

Regional analysis shows that the **West** region generated the highest sales of approximately **$0.73 million**, followed closely by the **East ($0.68 million)**. Meanwhile, the **Central** and **South** regions contributed **$0.50 million** and **$0.39 million**, respectively, indicating that sales performance was primarily driven by the western and eastern markets.

A similar pattern is observed in profitability, where the West region also produced the highest total profit of approximately **$108 thousand**, followed by the East with **$92 thousand**. This suggests that the company's strongest sales markets also generated the highest financial returns.

Interestingly, although the **Central** region generated higher sales than the **South**, it recorded lower total profit (**$40 thousand** compared with **$47 thousand**). This indicates that stronger sales volume does not always result in higher profitability, suggesting differences in regional profitability that may require further investigation.

#### 2.1.5 Key Business Insights

The overall sales performance reveals several important business insights:

- The company maintained strong business performance by generating **$2.30 million** in total sales while achieving a positive **12.5% profit margin**, demonstrating the ability to convert revenue into sustainable profitability.

- Annual sales generally improved throughout the analysis period. Although sales experienced a slight decline in **2015**, the business recovered successfully and reached its highest annual sales in **2017**, indicating sustained long-term growth.

- Product category analysis shows that **Technology** generated both the highest sales and the highest profit, making it the company's strongest-performing category. In contrast, **Furniture** produced sales comparable to other categories but generated significantly lower profit, highlighting opportunities to improve category profitability.

- Regional analysis indicates that the **West** region remains the company's strongest market, leading both sales and profit performance. Meanwhile, the comparison between the **Central** and **South** regions suggests that higher sales volume does not always translate into higher profitability, emphasizing the importance of evaluating regional performance beyond revenue alone.

### 2.2 Customer & Product Analysis

#### 2.2.1 Customer Purchasing Behavior

Customer purchasing behavior indicates a healthy level of purchasing activity throughout the analysis period. On average, each customer generated approximately **$2.90 thousand** in sales, with an average order value of **$458.61** per transaction.

Customers placed an average of **6.3 orders**, suggesting that the business benefited from repeat purchasing rather than relying solely on one-time transactions. In addition, the company sold approximately **38 thousand products**, reflecting strong overall transaction volume across its customer base.

These metrics suggest a stable purchasing pattern across the customer base, supported by consistent repeat orders and a relatively healthy average transaction value.

#### 2.2.2 Customer Segment Analysis

Sales distribution across customer segments shows that the **Consumer** segment was the company's primary revenue contributor, generating approximately **$1.16 million** in total sales. This was followed by the **Corporate** segment with **$0.71 million**, while the **Home Office** segment contributed **$0.43 million**.

The strong performance of the Consumer segment indicates that individual customers represented the company's primary source of revenue throughout the analysis period. However, the Corporate segment also contributed a substantial share of total sales, demonstrating that business customers remained an important part of the company's customer portfolio.

Overall, sales were generated across all customer segments, suggesting that the business maintained a diversified customer base rather than relying exclusively on a single market segment.

#### 2.2.3 Top Customer Performance

The Top 10 Customer analysis shows that the company's highest-value customers generated individual sales ranging from approximately **$12 thousand** to **$25 thousand**. The highest-performing customer contributed around **$25 thousand** in total sales, while the remaining top customers generated relatively similar sales values.

The relatively balanced distribution among the top customers suggests that revenue was not heavily concentrated on a single customer account. Instead, the business generated substantial sales from multiple high-value customers, reducing the company's dependence on individual customers.

This diversified customer contribution provides greater revenue stability and lowers the potential business risk associated with relying on only a few major customers.

#### 2.2.4 Product Performance Analysis

Product-level analysis indicates that several high-value products contributed substantially to total sales. The best-selling product generated approximately **$62 thousand** in sales, while the remaining products in the Top 10 each generated between **$17 thousand** and **$27 thousand**. The highest-performing products were primarily associated with technology-related equipment and office devices, reflecting strong demand for higher-value business products.

At the sub-category level, **Phones** generated the highest sales of approximately **$330 thousand**, followed closely by **Chairs ($328 thousand)** and **Storage ($224 thousand)**. These results indicate that revenue was concentrated in a relatively small number of high-performing product groups.

However, sales performance did not always correspond to strong profitability. The Sales vs Profit analysis reveals that while **Phones** achieved both the highest sales and one of the strongest profit performances, other sub-categories demonstrated weaker financial results despite generating substantial revenue. For example, **Tables** generated approximately **$207 thousand** in sales but recorded a total loss of **$17 thousand**, while **Machines** produced **$189 thousand** in sales with only **$3 thousand** in profit.

These findings highlight that evaluating product performance based solely on sales can be misleading. Profitability should also be considered when assessing product performance, as some high-revenue products contribute relatively little—or even negatively—to overall business profit.

This suggests that certain product groups may require further evaluation regarding pricing strategies, discount policies, or cost efficiency to improve their overall profitability.

#### 2.2.5 Key Business Insights

The customer and product analysis reveals several important business insights:

- Customers demonstrated consistent purchasing behavior, with an average sales value of **$2.90 thousand** per customer, an average order value of **$458.61**, and **6.3 orders** per customer. These metrics indicate that business performance was supported by repeat purchasing rather than one-time transactions.

- The **Consumer** segment remained the company's largest revenue contributor, while the **Corporate** segment also generated a substantial share of total sales. This suggests that the company benefits from a diversified customer base across multiple market segments.

- Revenue was relatively well distributed among multiple high-value customers, with the Top 10 customers contributing between **$12 thousand** and **$25 thousand** in sales. This balanced distribution reduces dependence on individual customer accounts and provides greater revenue stability.

- Product analysis shows that technology-related products dominated the list of best-selling products, while **Phones** emerged as the highest-selling sub-category. However, high sales did not always translate into strong profitability, as sub-categories such as **Tables** and **Machines** generated relatively high sales but produced low or negative profits. These findings emphasize the importance of evaluating product performance based on both sales and profitability rather than sales alone.

### 2.3 Sales Trend & Regional Insights

#### 2.3.1 Selected Year Performance

Based on the latest available reporting period, the selected year (**2017**) generated approximately **$733.2 thousand** in total sales and **$93.4 thousand** in total profit, reflecting another year of strong business performance.

The positive sales and profit achieved in 2017 reflect the company's continued business growth compared with previous years. This performance provides a strong foundation for further analysis of monthly sales trends, year-over-year growth, and regional performance presented in the following sections.

The Selected Year KPIs also serve as a high-level summary of annual performance, allowing decision-makers to quickly evaluate business results before exploring more detailed temporal and regional analyses.

#### 2.3.2 Monthly Sales Trend

Monthly sales performance fluctuated throughout the analysis period but generally followed a positive upward pattern, with sales and profit moving consistently in the same direction. Although monthly performance varied across the years, no prolonged decline was observed, indicating relatively stable business activity.

The company achieved its highest monthly sales of approximately **$118.4 thousand** in **November 2017**, which was more than twice the average monthly sales of **$47.9 thousand**. This exceptional performance highlights the significant contribution of year-end sales to overall annual revenue.

The Monthly Sales Heatmap further reveals a clear seasonal sales pattern. Sales consistently increased during the final quarter of the year, particularly in **November** and **December**, while lower sales were generally observed during the early months of the year. This recurring pattern suggests that customer demand strengthened toward the end of each year.

These findings indicate that the business experiences predictable seasonal fluctuations. Understanding these monthly sales patterns can support better inventory planning, marketing campaign scheduling, and resource allocation during peak demand periods.

#### 2.3.3 Year-over-Year Growth Analysis

Year-over-year (YoY) analysis demonstrates how the company's annual sales performance changed compared with the previous year. Following a slight decline of approximately **2.8%** in **2015**, the business experienced a strong recovery in **2016**, recording its highest annual growth rate of **29.5%**.

Sales growth remained positive in **2017**, with a YoY growth rate of **20.4%**. Although the growth rate was lower than the previous year's peak, the company successfully maintained double-digit sales growth, indicating that the company maintained positive business momentum during the latest reporting period.

Overall, the YoY trend suggests that the temporary decline observed in 2015 was successfully reversed, and the business sustained positive sales momentum over the following two years. This consistent improvement reflects the company's ability to recover from short-term fluctuations while maintaining long-term business growth.

#### 2.3.4 Regional Sales Performance

Regional analysis shows that **California** remained the company's strongest-performing state, generating approximately **$457.7 thousand** in total sales. This was followed by **New York** with **$310.9 thousand**, while **Texas** ranked third with approximately **$170.2 thousand** in sales.

The considerable gap between California and the remaining states indicates that a significant portion of total revenue was generated from a relatively small number of high-performing markets. California generated substantially higher sales than any other individual state throughout the analysis period.

The Top 10 States by Sales further demonstrates that sales performance varied considerably across different geographical markets. While several states consistently generated strong revenue, others contributed relatively smaller sales volumes, suggesting differences in regional market potential.

These findings highlight the importance of maintaining strong performance in high-revenue states while identifying opportunities to improve sales growth in lower-performing markets to achieve a more balanced regional sales distribution.

#### 2.3.5 Key Business Insights

The sales trend and regional analysis reveal several important business insights:

- The latest reporting period (**2017**) generated approximately **$733.2 thousand** in total sales and **$93.4 thousand** in total profit, indicating that the business maintained strong financial performance while continuing its positive growth trajectory.

- Monthly sales exhibited clear seasonal patterns, with demand consistently increasing during the final quarter of the year. **November 2017** recorded the highest monthly sales of approximately **$118.4 thousand**, significantly exceeding the average monthly sales of **$47.9 thousand**, highlighting the importance of year-end sales activities.

- Year-over-year analysis demonstrates that the business successfully recovered from the slight decline experienced in **2015** and sustained positive sales growth over the following two years. The company recorded **29.5%** sales growth in **2016**, followed by a healthy **20.4%** growth in **2017**, reflecting consistent business expansion.

- Regional performance was led by **California**, which generated approximately **$457.7 thousand** in sales and remained the company's strongest-performing state. Together with **New York**, these two markets represented the company's primary revenue-driving regions, highlighting the importance of maintaining strong performance in key geographical markets while identifying growth opportunities in lower-performing states.

### 2.4 Profitability & Discount Analysis

#### 2.4.1 Profitability Overview

Profitability analysis indicates that approximately **20.4%** of completed orders generated negative profit, meaning that approximately one out of every five transactions resulted in a financial loss despite the company's positive overall sales performance. This finding suggests that not all sales contributed positively to business profitability.

Despite the presence of loss-making transactions, the company generated an average profit of approximately **$57.18** per completed order. This indicates that profitable transactions were generally able to offset losses from unprofitable orders, allowing the business to maintain positive overall financial performance.

These profitability indicators provide an overall assessment of the company's financial health and provides the foundation for further analysis of discount strategies, product categories, and individual products presented in the following sections.

#### 2.4.2 Discount Impact on Profitability

Discount analysis reveals a clear negative relationship between discount levels and profitability. Orders without discounts generated the highest total profit of approximately **$320.99 thousand**, with an average profit margin of **29.5%**, indicating that full-price transactions contributed most significantly to the company's overall profitability.

As discount levels increased, both total profit and average profit margin declined steadily. Orders receiving discounts between **0%–10%** and **10%–20%** remained profitable, generating **$9.03 thousand** and **$91.76 thousand** in profit, respectively. However, profit margins decreased from **16.6%** to **11.6%**, demonstrating that even moderate discounting reduced overall profitability.

A significant decline occurred once discounts exceeded **20%**. Transactions within the **20%–30%**, **30%–40%**, and **40%+** discount bands all generated negative profits, with the **40%+** discount band recording the largest loss of approximately **$99.56 thousand** and an average profit margin of **−77.4%**. These findings indicate that excessive discounting substantially eroded profit despite continued sales activity.

The relationship between discounting and profitability is also evident across product categories. **Technology**, which maintained the lowest average discount (**13.2%**), generated the highest total profit of approximately **$145 thousand**. **Office Supplies** followed with an average discount of **15.7%** and **$122 thousand** in profit, while **Furniture** applied the highest average discount (**17.4%**) but generated only **$18 thousand** in profit. This pattern suggests that higher discount levels were generally associated with lower profitability across product categories.

Overall, the analysis demonstrates that while discounts may help increase sales volume, excessive discounting significantly reduces profit margins and can ultimately result in financial losses. Maintaining a balanced discount strategy is therefore essential for achieving sustainable business profitability.

#### 2.4.3 Category Profitability Analysis

Category-level profitability analysis identifies **Technology** as the company's most profitable category, indicating that this category consistently generated the strongest financial returns throughout the analysis period. This suggests that Technology products not only achieved strong sales performance but also maintained healthy profitability.

In contrast, **Tables** was identified as the least profitable sub-category. Despite contributing substantial sales revenue, this sub-category underperformed financially compared with other product groups, indicating that high sales volume alone was insufficient to ensure positive profitability.

The contrast between the most profitable category and the least profitable sub-category highlights that financial performance varies considerably across the product portfolio. These findings emphasize the importance of evaluating both sales and profitability when assessing product performance and making strategic business decisions.

#### 2.4.4 Product Profitability Analysis

Product-level profitability analysis reveals considerable variation in financial performance across individual products. The **Canon imageCLASS 2200 Advanced Copier** emerged as the most profitable product, generating approximately **$25.2 thousand** in total profit. Other highly profitable products—including the **Fellowes PB500 Electric Punch Plastic Comb Binding Machine**, **Hewlett Packard LaserJet 3310 Copier**, and several large-format printers and office equipment—also contributed substantial profits, indicating that premium office technology products were among the company's strongest profit drivers.

Conversely, several products generated significant financial losses despite remaining active in sales transactions. The **Cubify CubeX 3D Printer Double Head Print** recorded the largest product-level loss of approximately **$8.9 thousand**, followed by the **Lexmark MX611dhe Monochrome Laser Printer** with a loss of **$4.6 thousand**. Several conference tables and office furniture products also appeared among the least profitable products, reinforcing the profitability challenges previously identified within the Furniture category.

Interestingly, some products that generated high sales revenue did not necessarily produce strong profitability. For example, products such as the **Cisco TelePresence System EX90 Videoconferencing Unit** appeared among the company's best-selling products while simultaneously recording negative profits. This finding demonstrates that strong sales performance alone does not guarantee positive financial returns and highlights the importance of evaluating profitability alongside sales performance at the individual product level.

Overall, the product profitability analysis suggests that the company's financial performance was primarily supported by a relatively small group of highly profitable products, while several loss-making products reduced overall profitability. These findings emphasize the importance of continuously monitoring product-level performance to optimize pricing strategies, discount policies, and product portfolio decisions.

#### 2.4.5 Key Business Insights

The profitability and discount analysis reveals several important business insights:

- Approximately **20.4%** of completed orders generated negative profit, indicating that nearly one out of every five transactions resulted in financial losses despite the company's positive overall business performance. However, an average profit of **$57.18** per order demonstrates that profitable transactions were generally able to offset these losses.

- Discount strategy had a substantial impact on profitability. Orders without discounts produced the highest profit and profit margin, while profitability declined consistently as discount levels increased. Discounts exceeding **20%** resulted in negative profits, with the **40%+ discount band** recording the largest financial loss and the lowest average profit margin.

- Category-level analysis shows considerable variation in profitability across the product portfolio. **Technology** emerged as the company's most profitable category, whereas **Tables** was identified as the least profitable sub-category, demonstrating that high sales performance does not necessarily translate into strong financial returns.

- Product-level analysis further confirms this pattern. While products such as the **Canon imageCLASS 2200 Advanced Copier** generated substantial profits, several products—including the **Cubify CubeX 3D Printer Double Head Print**—recorded significant financial losses. In addition, some products with high sales volumes also generated negative profits, highlighting the importance of evaluating product performance based on both revenue and profitability rather than sales alone.

## 3. Business Recommendations

### 3.1 Optimize Discount Strategy

The analysis shows that profitability declined significantly as discount levels increased. Orders receiving discounts above 20% consistently generated negative profits, with the 40%+ discount band recording the largest financial losses.

Therefore, the company should review its discount policy by limiting excessive discounts and implementing more targeted promotional campaigns. Discount decisions should prioritize products with healthy profit margins while avoiding deep discounts on already low-margin products. This approach would help improve profitability without eliminating promotional activities entirely.

### 3.2 Improve Product Portfolio Performance

The profitability analysis identified significant differences in financial performance across product categories and individual products. While the Technology category consistently generated the highest profit, several products and sub-categories—particularly Tables—recorded low or negative profitability despite generating considerable sales revenue.

To improve overall business performance, the company should regularly evaluate product profitability in addition to sales performance. High-performing products should receive greater strategic focus through inventory prioritization, promotional support, and product availability. Meanwhile, underperforming products should be reviewed to determine whether pricing adjustments, supplier negotiations, cost optimization, or product rationalization are necessary.

By adopting a profitability-driven product portfolio strategy, the company can allocate resources more effectively, strengthen overall financial performance, and maximize long-term business profitability.

### 3.3 Strengthen Regional Growth Strategy

Regional analysis shows that a significant portion of the company's revenue was generated by a relatively small number of high-performing markets, with California and New York contributing the largest share of total sales. This indicates that the company's overall performance remains highly dependent on several key geographical markets.

To support sustainable long-term growth, the company should continue strengthening its presence in high-performing states while simultaneously developing strategies to improve sales performance in lower-performing regions. This may include implementing region-specific marketing campaigns, expanding customer outreach, optimizing product availability based on regional demand, and identifying new market opportunities.

A more balanced regional sales distribution would reduce dependence on individual markets, improve business resilience against regional demand fluctuations, and create more stable revenue growth across the entire business.

### 3.4 Maximize Seasonal Sales Opportunities

The monthly sales analysis reveals a clear seasonal purchasing pattern, with sales consistently increasing during the final quarter of the year, particularly in **November** and **December**. The highest monthly sales of approximately **$118.4 thousand** were recorded in **November 2017**, significantly exceeding the average monthly sales of **$47.9 thousand**.

To maximize these recurring seasonal opportunities, the company should align its inventory planning, marketing campaigns, and operational resources with periods of peak customer demand. High-demand products should be adequately stocked before the year-end shopping season, while promotional campaigns can be scheduled strategically to capitalize on increased customer purchasing activity.

By proactively preparing for seasonal demand, the company can reduce stock shortages, improve customer satisfaction, increase sales during peak periods, and optimize operational efficiency throughout the year.

### 3.5 Enhance Customer Value & Retention

Customer analysis indicates that the company has established a relatively stable customer base, with customers placing an average of **6.3 orders** and generating approximately **$2.90 thousand** in sales per customer. In addition, the **Consumer** segment contributed the largest share of total sales, making it the company's most valuable customer segment.

To increase long-term business value, the company should strengthen customer retention initiatives by encouraging repeat purchases and improving customer engagement. This may include implementing loyalty programs, personalized product recommendations, targeted promotional campaigns, and customer segmentation strategies based on purchasing behavior.

By increasing customer retention and maximizing customer lifetime value, the company can generate more sustainable revenue growth while reducing the cost of acquiring new customers. Strengthening relationships with existing customers also provides opportunities to increase purchase frequency and average transaction value over time.
