markdown
#My Project
sales intelligence project
This project analyzes sales data to uncover business insights such as monthly profit trends, top-performing cities, and customer order patterns. It demonstrates a full analytics pipeline — from raw data cleaning to SQL table creation, advanced querying, and CSV exports — all built using Python, pandas, and PostgreSQL.

 Tools used are;
Python (pandas, sqlalchemy)

PostgreSQL

Jupyter Notebook

CSV exports

GitHub for sharing and documentation

Files Included
File Name	                                                 Description
Salesintelligence _project .ipynb                            Main notebook with data cleaning, SQL uploads, queries, and exports
cleaned_sales_intell_data.csv	                             Cleaned version of raw sales data
monthly_profit.csv	                                         Aggregated monthly totals (sales, profit)
product.csv                                                  Exported SQL table: product categories
customer.csv                                                 Exported SQL table: customer categories
date.csv                                                     Exported SQL table: time categories
payment.csv                                                  Exported SQL table: product categories
location.csv                                                 Exported SQL table: location categories
order.csv	                                                 Exported SQL table: order details
	

Workflow Summary
Data Cleaning

Removed nulls, standardized formats, verified column types

Saved cleaned data as cleaned_sales_intell_data.csv

SQL Table Creation

Uploaded cleaned DataFrames to PostgreSQL using SQLAlchemy

Created tables:  product, customer, date, payment, location, order

Business Analysis

calculated the average sales
calculated the total profit
calculated the total sales




