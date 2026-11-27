# Chinook Database Analysis using SQLite and Python
Link;https://roadmap.sh/projects/querying-sql-python
## Project Overview

I worked with the **Chinook Database**, a sample digital music store database.

The main objective of this project was to learn how to connect Python with an SQLite database, execute SQL queries directly from Jupyter Notebook, analyse the results using Pandas, and visualise the findings using Matplotlib.

## Tools & Technologies

- Python
- SQLite
- SQL
- `sqlite3`
- Pandas
- Matplotlib
- Jupyter Notebook

## What I Learned

- Connecting Python to an SQLite database using the `sqlite3` library.
- Exploring database tables using SQL.
- Understanding table structures using `PRAGMA table_info()`.
- Executing SQL queries directly from Python.
- Using SQL JOINs, GROUP BY, ORDER BY, and aggregate functions.
- Loading SQL query results into Pandas DataFrames.
- Creating visualisations using Matplotlib.

## Project Workflow

### 1. Connecting Python to SQLite

Used Python's built-in `sqlite3` library to establish a connection with the Chinook database.

### 2. Exploring Database Structure

- Retrieved the list of available database tables.
- Explored the structure of the Customer table.
- Used `sqlite_master` to identify tables.
- Used `PRAGMA table_info()` to inspect column names and data types.

### 3. SQL Analysis

Worked on the following business questions:

**Question 1: Which are the 10 best-selling tracks?**

- Joined the `InvoiceLine` and `Track` tables.
- Used `SUM()` to calculate the total quantity sold.
- Grouped the results by track.
- Sorted the results in descending order.
- Retrieved the top 10 tracks.

**Question 2: Which country generates the most revenue?**

- Analysed the `Invoice` table.
- Grouped invoice records by billing country.
- Used `SUM(Total)` to calculate country-wise revenue.
- Sorted countries based on total revenue.

**Question 3: Who is the top-performing sales employee?**

- Joined the `Employee`, `Customer`, and `Invoice` tables.
- Connected employees with their assigned customers.
- Calculated total revenue generated through each employee's customers.
- Sorted employees based on revenue.

### 4. Loading Results into Pandas

Used `pd.read_sql_query()` to execute SQL queries and directly store their results in Pandas DataFrames.

DataFrames created:

- `top_tracks`
- `country_revenue`
- `employee_sales`

### 5. Data Visualisation

Used Matplotlib to create a bar chart showing the **Top 10 Countries by Revenue**.

The chart helps compare revenue generated across different countries.

## Key Findings

- **Top 10 best-selling tracks:** The analysis returned 10 tracks, each with 2 units sold in the results.
- **Highest revenue-generating country:** USA, with a total revenue of 523.06.
- **Second-highest revenue-generating country:** Canada, with a total revenue of 303.96.
- **Top-performing sales employee:** Jane Peacock, with total revenue of 833.04.

## Project Structure

```text
Day-33-Chinook-Database-Analysis/
│
├── Chinook_Analysis.ipynb
├── Chinook_Sqlite.sqlite
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Keep `Chinook_Sqlite.sqlite` in the same folder as the notebook.
4. Install the required libraries:

```bash
pip install pandas matplotlib
```

5. Open `Chinook_Analysis.ipynb` in Jupyter Notebook.
6. Run the cells sequentially to explore the database and reproduce the analysis.

`sqlite3` is included with standard Python installations, so it usually does not need a separate installation.

## Conclusion

This project helped me understand how SQL and Python can be integrated into a data analysis workflow.

I learned how to retrieve data from a relational database using SQL, process query results with Pandas, and communicate findings through visualisation.
