# 📊 Retail Sales Data Analytics

### Transforming Retail Data into Actionable Business Insights with Python

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Computing-013243?style=for-the-badge&logo=numpy)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Analytics-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)

---

## 📌 Project Overview

This project focuses on analyzing retail sales data to uncover meaningful business insights related to sales performance, profitability, customer segments, product categories, and regional trends.

Using Python, Pandas, NumPy, Matplotlib, and Seaborn, the project performs data cleaning, feature engineering, exploratory data analysis, and generates 10 professional visualizations using a modern dark theme.

The objective is to help businesses understand sales patterns, identify profitable products, and make data-driven decisions.

## ✨ Key Features

- **Data Cleaning:** Standardize columns, clean text fields, convert dates, and remove duplicate records.
- **Feature Engineering:** Create year, month, quarter, shipping days, profit margin, and discount categories.
- **Sales Analysis:** Analyze revenue and profit across categories and sub-categories.
- **Trend Analysis:** Explore monthly and yearly sales performance.
- **Regional Analysis:** Compare sales distribution across regions and customer segments.
- **Discount Analysis:** Understand the relationship between discounts, sales, and profitability.
- **Statistical Analysis:** Explore distributions and correlations between numerical variables.
- **Automated Visualization:** Generate 10 professional charts using a single Python script.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Core programming |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| Scikit-learn | Machine learning utilities |
| MySQL Connector | Database connectivity |
| SQLAlchemy | Database integration |

## 📂 Project Structure

```text
Retail-Sales-Data-Analytics/
│
├── dataset/
│   ├── superstore_sales.csv
│   └── superstore_clean.csv
│
├── visualizations/
│   ├── 01_category_sales_profit.png
│   ├── 02_subcategory_profit.png
│   ├── 03_monthly_sales_trend.png
│   ├── 04_region_segment_pie.png
│   ├── 05_monthly_heatmap.png
│   ├── 06_sales_profit_scatter.png
│   ├── 07_category_sales_boxplot.png
│   ├── 08_profit_histogram.png
│   ├── 09_correlation_matrix.png
│   └── 10_top_products.png
│
├── generate_outputs.py
├── requirements.txt
└── README.md
```

## 📈 Data Analysis & Visualizations

The project automatically generates 10 visualizations:

| # | Visualization | Business Purpose |
|---|---|---|
| 01 | Sales & Profit by Category | Compare category performance |
| 02 | Sub-Category Profit | Identify profitable and loss-making products |
| 03 | Monthly Sales Trend | Understand sales trends over time |
| 04 | Region & Segment Distribution | Analyze regional and customer contributions |
| 05 | Monthly Sales Heatmap | Identify seasonal sales patterns |
| 06 | Sales vs Profit Scatter Plot | Examine discount and profitability relationships |
| 07 | Category Sales Box Plot | Understand sales distribution |
| 08 | Profit Histogram | Analyze transaction profitability |
| 09 | Correlation Matrix | Identify relationships between numerical variables |
| 10 | Top 10 Products | Identify highest-revenue products |

## 🔍 Data Cleaning & Feature Engineering

The Python script performs the following operations:

- Standardizes column names.
- Converts order and shipping dates into datetime format.
- Cleans customer names, city, state, and postal codes.
- Converts categorical columns into category data types.
- Removes duplicate records.
- Creates additional analytical features.

**Engineered Features:**

| Feature | Description |
|---|---|
| order_year | Year of order |
| order_month | Month number |
| month_name | Month abbreviation |
| order_quarter | Quarterly information |
| shipping_days | Days between order and shipment |
| profit_margin_pct | Profit margin percentage |
| revenue_per_unit | Revenue per quantity |
| has_discount | Discount indicator |
| discount_band | Discount classification |

## 🚀 Getting Started

### Prerequisites

- Python 3.12
- Git
- Basic knowledge of Python and data analytics

### 1. Clone the Repository

```bash
git clone https://github.com/abhishekkothawade-08/Retail-Sales-Data-Analytics.git

cd Retail-Sales-Data-Analytics
```

### 2. Create a Virtual Environment

```bash
py -3.12 -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare Dataset

Place the original dataset inside:

```text
dataset/superstore_sales.csv
```

### 5. Generate Outputs

Run:

```bash
py -3.12 generate_outputs.py
```

The script automatically:

- Loads and cleans the dataset.
- Creates engineered analytical features.
- Saves the cleaned dataset as `superstore_clean.csv`.
- Generates 10 professional charts inside the `visualizations/` folder.

## 📊 Business Insights

This analysis helps businesses:

- Identify high-performing product categories.
- Discover loss-making sub-categories.
- Understand monthly and seasonal sales patterns.
- Compare regional and customer segment performance.
- Evaluate the impact of discounts on profitability.
- Identify top-performing products.
- Understand relationships between sales, profit, and other variables.

## 🎯 Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Aggregation & Grouping
- Statistical Analysis
- Data Visualization
- Business Intelligence
- Python Automation
- Analytical Problem Solving

## 👨‍💻 Author

**Abhishek Kothawade**

https://github.com/abhishekkothawade-08

**GitHub Repository:** [Retail Sales Data Analytics – View Project](https://github.com/abhishekkothawade-08/Retail-Sales-Data-Analytics)
