# 🏔 Maven Ski Shop - Black Friday Sales Analysis

> **Project from:** [Python Foundations for Data Analysis – Udemy Course](https://www.udemy.com/course/python-foundations-for-data-analysis/)

## 📌 Project Overview

This project involves analyzing Black Friday sales data from the Maven Ski Shop using **Python** and **Excel automation**. The task was inspired by a real-world scenario where the original Excel analyst was unavailable, and I was asked to step in to calculate missing tax and total sales data, then derive meaningful business insights.

The project helped me consolidate foundational data analysis skills, including:

* Reading and writing Excel files using `openpyxl`
* Extracting and manipulating data using loops and comprehensions
* Creating and managing complex nested dictionaries
* Implementing tax logic with custom functions
* Aggregating and summarizing sales data using reusable functions
* Applying basic statistical techniques (sum, mean, unique counts)

---

## 🧠 Key Learning Reflections

During this project, I had several "aha!" moments that strengthened my analytical thinking and introduced me to Agile-style problem-solving. I consistently asked myself:

* How do I retrieve this value from the dictionary?
* How do I loop through the dictionary to gather a specific type of value?
* How can I transform a data slice into a new structure?
* How do I make this process repeatable and scalable with a function?

These questions guided me through structuring more efficient, scalable code to solve a messy real-world dataset.

---

## 📁 Dataset

* **File**: `maven_ski_shop_data.xlsx`
* **Sheet Used**: `Orders_Info`
* **Missing Fields**: `Tax`, `Total`
* **Columns Analyzed**:

  * Order ID
  * Customer ID
  * Order Date
  * Subtotal
  * Location
  * Items Ordered

---

## ⚙️ Technologies Used

| Tool         | Purpose                              |
| ------------ | ------------------------------------ |
| `Python 3`   | Programming Language                 |
| `openpyxl`   | Excel file reading/writing           |
| `statistics` | Simple statistical analysis          |
| `pprint`     | Nicely formatted dictionary printing |

---

## 🧮 Project Tasks

1. **Load and parse Excel workbook**
   Extract column values from the Excel sheet using `openpyxl`.

2. **Create nested order dictionary**
   Combine columns using `zip()` into a nested dictionary:

   ```python
   {order_id: (customer_id, date, subtotal, location, items_ordered)}
   ```

3. **Calculate tax and totals**
   Write a function using sales tax logic based on location, and append the computed values to each order.

4. **Write back to Excel**
   Update the original Excel sheet with the calculated tax and total columns.

5. **Perform analysis**

   * Total revenue
   * Unique customers
   * Average of subtotal, tax, and total
   * Total items sold
   * Revenue breakdown by location

6. **Create reusable aggregation function**
   Wrote a custom `aggregator()` function to calculate metrics across different categories.

---

## 🔍 Key Functions

```python
def column_printer(worksheet, column_letter):
    # Prints contents of a specific Excel column.
```

```python
def column_sum(column_index, dict_name):
    # Sums a column of values from the order dictionary.
```

```python
def aggregator(categ_index, value_index, dictionary):
    # Aggregates a value (e.g., revenue) by a category (e.g., location).
```

---

## 📊 Sample Insights

* **Total Revenue**: $9348.67 
* **Unique Customers**: 19
* **Average Transaction Value**: $323.39
* **Total Items Sold**: 54

---

## 📦 File Structure

```
📁 maven_ski_shop_analysis
├── maven_ski_shop_data.xlsx
├── maven_ski_shop_data_fixed.xlsx
├── black_friday_analysis.py
├── tax_calculator.py
└── README.md
```

---

## ✅ What I Learned

* How to use `openpyxl` for real-world data manipulation
* Importance of creating reusable code with functions
* How to structure and access nested dictionaries
* How to write clean, readable, and modular Python code
* Basic Excel automation techniques through Python

---

## 🚀 Next Steps

* Visualize insights using `matplotlib` or `seaborn`
* Export cleaned data to `.csv` or a database for further use
* Create a dashboard for real-time reporting
* Refactor the codebase to use `pandas` for scalability

---

## 📬 Contact

If you have any feedback or questions, feel free to connect!

