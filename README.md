I have completed power bi Assignment 4-DAX AND DATA VISUALIZATION
This project focuses on analyzing sales performance using Microsoft power bi.The objective is to compare actual sales with sales targets,understand profit patterns, and identify geographical sales trends through visualizations.
Data import and preparation
imported sales datasets into power BI.worked with list of orders,order details, and sales target tables.checked and prepared the data for analysis.
Data Modelling
created relationships between tables.created a separate category table using the distinct function.corrected relationship cardinality and cross-filter directions.
dax formula- Category table
Category table = DISTINCT('SALES TARGET'[CATEGORY])
DAX calculated measures
total order count
order count = countrows('order details')
Average profit in Delhi
average profit in Delhi = calculate(average('order details'[profit]),'list of orders (1)'[city] = "Delhi")
Year-to-date sales
ytd sales = totalytd(SUM('order details'[amount],'list of orders (1) '[order date])
DAX calculated columns
revenue per prder = 'order details'[amount] * 'order details'[quantity]
Sales category = IF('order details'[amount] > CALCULATE(AVERAGE('Order details'[amount])ALL('ORDER DETAILS')),"ABOVE AVERAGE","BELOW AVERAGE")
Data visualization
created the following visualizations
sales target achievement by category-clustered column chart
Max profit margin by sub-category-Donut chart
Monthly sales trend-Line chart
Comparison of profit and quantity by sub-category-scatter chart
comparison of total sales amount and target-card visuals
minimum target by segment -Multi row card
Sales performance Matrix- Matrix visual
Geographic Sales Analysis - Map Visual
Sales Distribution by sub-category-tree map
Order count analysis by state-Funnel chart.
