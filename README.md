# Sales Data Analysis Project

## Project Overview
This project focuses on analysing sales data to understand business performance, identify sales trends, and discover meaningful insights using Python, Pandas, NumPy, Matplotlib, and SQL.

The analysis is performed on the Sample Superstore dataset, which contains 9,994 records and 21 columns.

## Objectives
- Analyse overall sales and profit.
- Identify top-performing products and categories.
- Understand regional sales performance.
- Explore monthly sales trends.
- Clean and prepare data for analysis.
- Use SQL queries to answer business-related questions.
- Create visualizations to present insights.

## Technologies Used
- **Python** – Programming and data analysis
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **SQL (SQLite)** – Database queries and analysis
- **Jupyter Notebook** – Development environment

## Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Explored the dataset using `head()`, `info()`, and `shape`.

### 2. Data Cleaning
- Checked for missing values.
- Checked and removed duplicate records if required.
- Converted Order Date and Ship Date into datetime format.
- Converted Postal Code into string format.
- Saved the cleaned dataset.

### 3. Exploratory Data Analysis (EDA)
Performed analysis to understand:
- Overall sales and profit.
- Category-wise sales and profit.
- Sub-category performance.
- Top 5 products by sales.
- Region-wise sales and profit.
- Monthly sales trends.

### 4. SQL Analysis
Used SQLite to perform queries such as:
- Calculate total sales and profit.
- Analyse sales by region and category.
- Find the top 10 products by sales.
- Identify the most profitable category.
- Calculate average order value.
- Analyse yearly sales.
- Find the top 5 states by sales.
- Analyse monthly sales trends.

### 5. Data Visualization
Created charts using Matplotlib to understand:
- Category-wise sales.
- Sub-category performance.
- Regional sales and profit.
- Monthly sales trends.

## Repository Structure

```text
Sales-Data-Analysis/
│
├── Sales_Analysis.ipynb
├── Superstore_Cleaned.csv
├── sales_analysis.db
└── README.md
```

## How to Run This Project

1. Clone or download this repository.
2. Install Python on your computer.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

4. Open the project folder.
5. Start Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Sales_Analysis.ipynb`.
7. Run the notebook cells in order.

**Note:** Make sure the dataset is available at the file path specified in the notebook before running it.

## Key Learning Outcomes
- Learned how to clean and manipulate real-world datasets.
- Improved understanding of Pandas and NumPy.
- Practised SQL queries using SQLite.
- Learned to create visualizations using Matplotlib.
- Developed skills in exploratory data analysis and identifying business trends.

## Author
**Shivam Tomar**

GitHub: [IShiv1920](https://github.com/IShiv1920)

---

*This project was created as part of my learning journey in Python, SQL, and Data Analytics.*
