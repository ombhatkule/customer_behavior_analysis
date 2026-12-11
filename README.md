# customer_behavior_analysis
End-to-end customer behavior analysis using Python, MySQL, and Power BI, covering data cleaning, 10 SQL-driven business insights, and an interactive dashboard. Highlights revenue drivers, customer segments, and subscription trends to support data-driven decisions.
# Customer Behavior Analysis

An end-to-end data analytics project that explores customer shopping behavior 
to uncover revenue drivers, customer segments, and subscription trends.

## Workflow
1. Data cleaning & feature engineering (Python, Pandas): handled missing review 
   ratings using category-wise median, standardized column names, created 
   age_group and purchase_frequency_days, and removed a redundant column.
2. Data loading: loaded the cleaned dataset into MySQL using SQLAlchemy.
3. SQL analysis: answered 10 business questions using aggregations, subqueries, 
   CTEs, CASE statements, and window functions.
4. Visualization: built an interactive Power BI dashboard.

## Key Business Questions Answered
- Revenue by gender and by age group
- Discount users who spent above average
- Top-rated products and most-discounted products
- Standard vs. Express shipping spend
- Subscribers vs. non-subscribers: spending and revenue
- Customer segmentation: New, Returning, Loyal
- Top 3 products in each category
- Link between repeat buying and subscriptions

## Tools
Python (Pandas), Jupyter Notebook, MySQL, SQLAlchemy, Power BI

## Key Insights
- Clothing is the top category in both revenue and sales.
- Young Adults contribute the highest purchase amount.
- About 60% of customers are not subscribed, which is an opportunity for 
  subscription growth.
<img width="1268" height="686" alt="Screenshot 2026-12-11 214943" src="https://github.com/user-attachments/assets/acbbcab4-4fdd-482a-826d-3e2c9854ee34" />
