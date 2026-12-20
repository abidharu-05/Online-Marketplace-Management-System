# Online Marketplace Management System

A MySQL database project that manages customers, sellers, products and orders for a multi-seller online marketplace, using SQL JOINs to generate report-ready output.

## Tables
- customers (customer_id, customer_name, city)
- sellers (seller_id, seller_name, city)
- products (product_id, product_name, category, price, seller_id)
- orders (order_id, customer_id, product_id, quantity, order_date)

## Concepts Covered
- DDL and DML
- Primary Key and Foreign Key relationships
- INNER JOIN, LEFT JOIN, RIGHT JOIN
- GROUP BY and aggregate functions (SUM)

## Reports
- Orders placed by each customer
- Complete order report (customer, product, quantity, total)
- Customers without orders (LEFT JOIN)
- Products never ordered (RIGHT JOIN)
- Category-wise revenue
- Seller-wise revenue

## Tools
MySQL, MySQL Workbench

## Future Scope
- Payment and delivery status
- Product reviews and ratings
- Power BI dashboard
