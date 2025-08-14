📄 README — Basic Sales Summary from SQLite Database using Python
📌 Project Overview

This project demonstrates how to connect Python to a SQLite database, run SQL queries, and visualize the results using pandas and matplotlib.

You can:

Create a new SQLite database and insert sample sales data.
Or connect to an existing sales_data.db file and run the same queries.

The output is:

A printed sales summary in the console.
A bar chart showing revenue by product (sales_chart.png).

🛠 Tools & Libraries Used

Python 3.x — core programming
sqlite3 — built-in Python module for SQLite databases
pandas — to load SQL results into DataFrames
matplotlib — to plot a simple bar chart
VS Code / Jupyter Notebook — for running the script

Install dependencies:

pip install pandas matplotlib

📂 Files in This Project

sales_data.db — SQLite database (created automatically if not present)
sales_chart.png — saved bar chart output
main.py — contains both scripts:
Script 1: Creates DB, inserts sample data, runs query, plots chart
Script 2: Connects to existing DB, runs query, plots chart

🚀 How to Run
Option 1 — Create New Database & Insert Sample Data
If you don’t have sales_data.db, this part of the script will:
Create the sales table
Insert 7 rows of example data
Run the query & show the chart

Run:

python main.py
Option 2 — Use Existing Database
If you already have a sales_data.db file in the same folder:
The script will skip table creation & insertion
It will connect directly to your existing database and run the query

Run:

python main.py

📊 SQL Query Used
SELECT
    product,
    SUM(quantity) AS total_qty,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY product
ORDER BY revenue DESC;


This query:

Groups sales by product

Calculates:

total_qty — total quantity sold per product
revenue — total sales value per product
Sorts results by revenue in descending order

📈 Output Example

Console:

📊 Basic Sales Summary:
    product  total_qty   revenue
0    Laptop          8  443000.0
1   Monitor          4   60000.0
2  Keyboard         20   25200.0
3     Mouse         35   16500.0


Chart:

Bar chart of Revenue by Product
Saved as sales_chart.png

💡 Notes

sqlite3 is built into Python — no extra install needed.
If you run the create new DB script multiple times without removing sales_data.db, data will be duplicated unless you handle inserts carefully.
To reset, delete sales_data.db and rerun the script.
