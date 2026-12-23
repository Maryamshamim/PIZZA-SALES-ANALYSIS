# 🍕 Pizza Sales Analysis (SQL)

A SQL case study that turns raw pizza orders into business insights on revenue, customer preferences and busy hours.

## Database
| Table | Key columns |
|---|---|
| orders | order_id, order_date, order_time |
| order_details | order_details_id, order_id, pizza_id, quantity |
| pizzas | pizza_id, pizza_type_id, size, price |
| pizza_types | pizza_type_id, name, category, ingredients |

## Questions Answered
1. Total number of orders
2. Total revenue
3. Highest-priced pizza
4. Most common pizza size
5. Total quantity ordered by category
6. Top 5 pizza types by quantity
7. Orders by hour of the day
8. Number of pizza types in each category
9. Average pizzas ordered per day
10. Top 3 pizza types by revenue
11. Revenue share of each category

## Key Insights
- **21,351** orders generated **817,860.05** in revenue.
- About **138** pizzas were ordered per day on average.
- **Large** was the most common size (18,526 order lines).
- **The Classic Deluxe** was the most ordered pizza (2,453).
- **Thai Chicken** earned the most revenue (43,434.25).
- **Classic** was the top category, with 26.91% of revenue.
- Orders peaked at **12–2 PM**, with a second rush at **5–7 PM**.
- **The Greek Pizza** had the highest price (35.95).

## SQL Skills Used
JOINs, aggregate functions, GROUP BY, ORDER BY, LIMIT, subqueries, date and time functions

## Tools
MySQL

## Repository Contents
- `README.md`: project overview
- `pizza_sales_queries.sql`: all queries
- `pizza_sales_sql_project_ppt.pdf`: case study presentation
