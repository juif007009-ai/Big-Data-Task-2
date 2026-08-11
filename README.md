# Superstore Sales Data Analysis

## 📊 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a Superstore sales dataset using Python.

The main purpose of this project is to understand sales performance, profitability, product categories, discounts, delivery time, and relationships between numerical variables through data analysis and visualization.

The project is implemented in a **Jupyter Notebook / Google Colab environment** using:

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

## The dataset contains **10,194 records and 21 original columns**. During preprocessing, an additional `Delivery Days` column is created, resulting in 22 columns.

## 🎯 Objectives

The main objectives of this project are:

1. Load and inspect the Superstore sales dataset.
2. Understand the structure and data types of the dataset.
3. Perform basic statistical analysis.
4. Convert date columns into appropriate datetime format.
5. Calculate delivery time for each order.
6. Check for missing values.
7. Identify the different product categories.
8. Analyze total sales by category.
9. Analyze profit across categories.
10. Study the distribution of sales and profit.
11. Analyze the relationship between discount and profit.
12. Calculate correlations between numerical variables.
13. Present the findings using charts and graphs.

---

## 🛠️ Technologies Used

| Technology       | Purpose                                             |
| ---------------- | --------------------------------------------------- |
| Python           | Main programming language                           |
| Pandas           | Data loading, cleaning, transformation and analysis |
| NumPy            | Numerical operations                                |
| Matplotlib       | Data visualization                                  |
| Seaborn          | Statistical visualization                           |
| Jupyter Notebook | Development environment                             |
| Google Colab     | Optional cloud execution environment                |

The notebook imports Pandas, NumPy, Matplotlib, and Seaborn at the beginning of the analysis.

---

## 📁 Project Structure

```text
Superstore-Sales-Analysis/
│
├── Superstore_Sales_Analysis.ipynb
├── samplesuperstore.csv
└── README.md
```

### Files

#### `Superstore_Sales_Analysis.ipynb`

Contains the complete Python analysis, data preprocessing, statistical analysis, and visualizations.

#### `samplesuperstore.csv`

Contains the Superstore sales data used by the notebook.

#### `README.md`

Contains project documentation, objectives, installation instructions, methodology, and results.

---

# 📂 Dataset Description

The dataset contains information related to customer orders, products, sales, discounts, profits, geographical information, and shipping.

The original dataset contains **21 columns**:

| Column         | Description                         |
| -------------- | ----------------------------------- |
| Row ID         | Unique row identifier               |
| Order ID       | Unique order identifier             |
| Order Date     | Date on which the order was placed  |
| Ship Date      | Date on which the order was shipped |
| Ship Mode      | Shipping method                     |
| Customer ID    | Customer identifier                 |
| Customer Name  | Customer name                       |
| Segment        | Customer segment                    |
| Country/Region | Customer country or region          |
| City           | Customer city                       |
| State/Province | Customer state or province          |
| Postal Code    | Postal code                         |
| Region         | Sales region                        |
| Product ID     | Product identifier                  |
| Category       | Product category                    |
| Sub-Category   | Product sub-category                |
| Product Name   | Product name                        |
| Sales          | Sales amount                        |
| Quantity       | Number of products ordered          |
| Discount       | Discount applied                    |
| Profit         | Profit generated                    |

The notebook confirms that all 10,194 records contain values for these original columns.

---

# 🔄 Project Workflow

The project follows the following workflow:

```text
Dataset
   ↓
Data Loading
   ↓
Data Inspection
   ↓
Data Type Conversion
   ↓
Feature Creation
   ↓
Missing Value Check
   ↓
Exploratory Data Analysis
   ↓
Sales Analysis
   ↓
Profit Analysis
   ↓
Discount Analysis
   ↓
Correlation Analysis
   ↓
Data Visualization
   ↓
Insights
```

---

# 1. Importing Required Libraries

The following libraries are used:

```python
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import seaborn as sns
```

### Purpose

* `pandas` is used for data manipulation and analysis.
* `numpy` is used for numerical operations.
* `matplotlib.pyplot` is used to create charts.
* `seaborn` is used to create statistical visualizations.

---

# 2. Loading the Dataset

The dataset is loaded using Pandas:

```python
df = pd.read_csv("/content/samplesuperstore.csv")
```

The notebook then uses:

```python
df.head()
```

to display the first five records.

The sample records contain information such as order ID, customer name, category, product name, sales, quantity, discount, and profit.

### Local Execution

If the CSV file is stored in the same project folder, you can use:

```python
df = pd.read_csv("samplesuperstore.csv")
```

---

# 3. Understanding the Dataset

The project uses:

```python
df.info()
```

to understand:

* Number of rows
* Number of columns
* Column names
* Data types
* Non-null values
* Memory usage

The dataset contains:

```text
10,194 rows
21 original columns
```

The original numerical columns include:

* Row ID
* Sales
* Quantity
* Discount
* Profit

The remaining columns are categorical/object fields before date conversion.

---

# 4. Statistical Analysis

The project uses:

```python
df.describe()
```

to generate descriptive statistics.

Important statistics include:

* Count
* Mean
* Standard deviation
* Minimum
* 25th percentile
* Median
* 75th percentile
* Maximum

Some values observed in the dataset are:

| Metric  |    Sales | Quantity | Discount |    Profit |
| ------- | -------: | -------: | -------: | --------: |
| Mean    |   228.23 |     3.79 |    0.155 |     28.67 |
| Minimum |    0.444 |        1 |        0 | -6599.978 |
| Maximum | 22638.48 |       14 |      0.8 |  8399.976 |

The dataset therefore contains both positive and negative profit values.

---

# 5. Date Conversion

Initially, `Order Date` and `Ship Date` are stored as object/string values.

The project converts them into datetime values:

```python
df['Order Date'] = pd.to_datetime(df['Order Date'])

df['Ship Date'] = pd.to_datetime(df['Ship Date'])
```

This makes it possible to perform date-based calculations.

After conversion, both columns have the datatype:

```text
datetime64[ns]
```

---

# 6. Creating Delivery Days

A new feature called `Delivery Days` is calculated:

```python
df['Delivery Days'] = (
    df['Ship Date'] - df['Order Date']
).dt.days
```

This calculates the number of days between the order date and shipping date.

For example:

```text
Order Date: 2023-01-03
Ship Date:  2023-01-07
Delivery Days: 4
```

## The notebook displays this newly created column in the dataset.

# 7. Identifying Product Categories

The project checks the unique product categories using:

```python
df['Category'].unique()
```

The dataset contains three major categories:

```text
Office Supplies
Furniture
Technology
```

---

# 8. Missing Value Analysis

Missing values are checked using:

```python
df.isnull().sum()
```

The analysis shows zero missing values for all columns, including the newly created `Delivery Days` field.

Therefore, according to the notebook's missing-value check, no missing-value treatment is required for this dataset.

---

# 9. Sales Analysis by Category

Sales are grouped by category using:

```python
category_sales = (
    df.groupby('Category')['Sales'].sum()
)
```

The resulting sales totals are:

| Category        |  Total Sales |
| --------------- | -----------: |
| Furniture       | 754,747.7613 |
| Office Supplies | 731,893.3140 |
| Technology      | 839,893.2790 |

Technology has the highest total sales among the three categories in the notebook's result.

---

# 10. Sales by Category Visualization

A bar chart is created using:

```python
category_sales.plot(
    kind='bar',
    figsize=(8,5)
)

plt.title("Sales by Category")
plt.ylabel("Total Sales")
plt.show()
```

### Purpose

The bar chart provides a visual comparison of total sales between:

* Furniture
* Office Supplies
* Technology

---

# 11. Sales Distribution

The project uses a histogram to visualize the distribution of sales:

```python
plt.figure(figsize=(8,5))

sns.histplot(
    df['Sales'],
    bins=30
)

plt.title("Sales Distribution")
plt.show()
```

### Purpose

The histogram helps understand how sales values are distributed across the dataset.

It can help identify:

* Common sales ranges
* Highly concentrated values
* Large sales values
* Possible skewness

---

# 12. Profit Analysis by Category

The project analyzes profit using:

```python
sns.barplot(
    data=df,
    x="Category",
    y="Profit"
)

plt.title("Profit by Category")
plt.show()
```

This visualization compares profit across the three product categories.

It helps identify which categories have stronger average profitability.

---

# 13. Sales Distribution by Category

Another visualization is created using:

```python
sns.barplot(
    data=df,
    x="Category",
    y="Sales"
)

plt.title("Sales Distribution by Category")
plt.show()
```

This provides a category-level comparison of sales values.

---

# 14. Profit Distribution

A box plot is used to understand the overall distribution of profit:

```python
sns.boxplot(
    data=df,
    y="Profit"
)

plt.title("Profit Distribution")
plt.show()
```

### Box Plot Shows

* Median profit
* Interquartile range
* Spread of profit
* Potential outliers
* Extreme profit values

The descriptive statistics show that profit ranges from approximately **-6599.978 to 8399.976**, demonstrating a substantial spread in profitability.

---

# 15. Profit Variation Across Categories

The project compares profit variation between categories:

```python
sns.boxplot(
    data=df,
    x="Category",
    y="Profit"
)

plt.title("Profit Variation Across Categories")
plt.show()
```

This visualization allows the distribution and variability of profit to be compared across:

* Furniture
* Office Supplies
* Technology

---

# 16. Discount Analysis

The notebook checks the different discount values using:

```python
df["Discount"].unique()
```

Discount is then compared with profit using a scatter plot.

```python
sns.scatterplot(
    data=df,
    x="Discount",
    y="Profit"
)

plt.title("Impact of Discount on Profit")
plt.show()
```

### Purpose

The scatter plot helps examine whether changes in discount are associated with changes in profit.

The dataset's descriptive statistics show discounts ranging from:

```text
0.0 to 0.8
```

while profit ranges from:

```text
-6599.978 to 8399.976
```

---

# 17. Numerical Data Selection

The project selects numerical columns using:

```python
numeric_df = df.select_dtypes(
    include="number"
)
```

This extracts numerical fields for correlation analysis.

---

# 18. Correlation Analysis

The correlation matrix is calculated using:

```python
corr = numeric_df.corr()
```

Correlation analysis helps identify the strength and direction of relationships between numerical variables.

The numerical variables include:

* Row ID
* Sales
* Quantity
* Discount
* Profit
* Delivery Days

---

# 19. Correlation Heatmap

The project visualizes correlations using:

```python
sns.heatmap(
    corr,
    annot=True
)

plt.title("Correlation Heatmap")
plt.show()
```

### Purpose

The heatmap provides a visual representation of relationships between numerical variables.

A correlation value can generally be interpreted as:

| Correlation | Interpretation                |
| ----------- | ----------------------------- |
| +1          | Perfect positive relationship |
| 0           | No linear relationship        |
| -1          | Perfect negative relationship |

The actual correlation matrix is generated directly from the notebook's numerical dataset.

---

# 📈 Visualizations Included

The notebook includes the following major visualizations:

1. **Sales by Category**
2. **Sales Distribution**
3. **Profit by Category**
4. **Sales Distribution by Category**
5. **Profit Distribution**
6. **Profit Variation Across Categories**
7. **Impact of Discount on Profit**
8. **Correlation Heatmap**

These visualizations are used to convert numerical analysis into easier-to-understand graphical insights.

---

# 🔍 Key Findings from the Notebook

Based on the executed analysis:

### 1. Dataset Size

The dataset contains:

```text
10,194 records
21 original columns
```

and becomes 22 columns after adding `Delivery Days`.

### 2. Product Categories

There are three categories:

```text
Furniture
Office Supplies
Technology
```

### 3. Highest Sales Category

Technology has the highest total sales:

```text
Technology: 839,893.2790
```

followed by:

```text
Furniture: 754,747.7613
Office Supplies: 731,893.3140
```

### 4. Missing Values

The missing-value check reports zero missing values for every analyzed column.

### 5. Profit Variation

The dataset contains both positive and negative profit values, with the observed minimum at approximately:

```text
-6599.978
```

and maximum at approximately:

```text
8399.976
```

### 6. Delivery Analysis

Delivery duration is calculated from the difference between shipping date and order date.

This creates a useful derived feature called:

```text
Delivery Days
```

---

# ▶️ How to Run the Project

## Option 1: Google Colab

1. Open Google Colab.
2. Upload the `.ipynb` notebook.
3. Upload `samplesuperstore.csv`.
4. Update the dataset path if necessary.
5. Run the cells from top to bottom.

The original notebook uses a Google Colab path:

```python
/content/samplesuperstore.csv
```

---

## Option 2: Jupyter Notebook

Install Python and Jupyter Notebook.

Then install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

---

# 💻 Local Dataset Path

If the CSV file is placed in the same directory as the notebook, change:

```python
df = pd.read_csv("/content/samplesuperstore.csv")
```

to:

```python
df = pd.read_csv("samplesuperstore.csv")
```

This makes the project easier to run locally.

---

# 📋 Requirements

The project requires:

```text
Python 3.x
pandas
numpy
matplotlib
seaborn
jupyter
```

Example installation:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

# 🧪 Data Analysis Techniques Used

The project demonstrates several important data-analysis techniques:

### Data Loading

```python
pd.read_csv()
```

### Data Inspection

```python
df.head()
df.info()
df.describe()
```

### Data Type Conversion

```python
pd.to_datetime()
```

### Feature Engineering

```python
df['Delivery Days']
```

### Missing Value Detection

```python
df.isnull().sum()
```

### Grouping and Aggregation

```python
df.groupby()
```

### Numerical Feature Selection

```python
df.select_dtypes()
```

### Correlation Analysis

```python
df.corr()
```

### Visualization

```python
matplotlib
seaborn
```

---

# 📊 Business Questions Addressed

This project can help answer questions such as:

1. Which product category generates the highest sales?
2. How are sales values distributed?
3. How does profit vary between categories?
4. Which categories show greater profit variation?
5. What is the relationship between discount and profit?
6. How long does it take for orders to be shipped?
7. Which numerical variables are correlated?
8. Are there unusually high or low profit values?
9. What is the overall sales distribution?
10. How can sales and profitability be visually compared?

---

# 🚀 Future Improvements

The current notebook focuses mainly on exploratory data analysis. It can be extended with:

### 1. Time-Series Analysis

Analyze:

* Monthly sales
* Yearly sales
* Monthly profit
* Seasonal trends

### 2. Regional Analysis

Compare:

* Sales by region
* Profit by region
* State-level performance
* City-level performance

### 3. Customer Analysis

Analyze:

* Top customers
* Customer segments
* Customer-wise sales
* Customer-wise profit

### 4. Product Analysis

Identify:

* Best-selling products
* Most profitable products
* Low-profit products
* Products with high discounts

### 5. Interactive Dashboard

The analysis could be converted into a dashboard using:

* Power BI
* Tableau
* Streamlit
* Plotly

### 6. Predictive Analysis

Machine-learning models could be added to predict:

* Future sales
* Future profit
* Customer purchasing behavior
* Product demand

---

# ⚠️ Limitations

This project is primarily an **Exploratory Data Analysis (EDA)** project.

It does not currently implement:

* Machine-learning prediction
* Automated forecasting
* Interactive dashboard functionality
* Automated report generation
* Deployment as a web application

The conclusions are based on the dataset and analyses present in the notebook.

---

# 📚 Learning Outcomes

After completing this project, a learner can understand:

* How to load CSV data using Pandas.
* How to inspect a DataFrame.
* How to identify data types.
* How to convert dates into datetime format.
* How to create new features.
* How to check missing values.
* How to group data and calculate totals.
* How to create bar charts.
* How to create histograms.
* How to create box plots.
* How to create scatter plots.
* How to calculate correlations.
* How to create a correlation heatmap.
* How to perform basic exploratory data analysis.

---

# 👨‍💻 Project Summary

**Project Name:** Superstore Sales Data Analysis

**Project Type:** Exploratory Data Analysis

**Programming Language:** Python

**Dataset:** Superstore Sales Dataset

**Records:** 10,194

**Original Features:** 21

**Final Features:** 22 after adding `Delivery Days`

**Main Libraries:**

```text
Pandas
NumPy
Matplotlib
Seaborn
```

**Main Analysis Areas:**

```text
Data Inspection
Data Cleaning
Date Processing
Feature Engineering
Sales Analysis
Profit Analysis
Discount Analysis
Delivery Analysis
Correlation Analysis
Data Visualization
```

---

# 🏁 Conclusion

The Superstore Sales Data Analysis project demonstrates how Python can be used to transform raw sales data into meaningful information.

The project starts by loading and inspecting the dataset, converts order and shipping dates into usable datetime values, creates a delivery-duration feature, verifies that there are no missing values, and then performs category-level sales and profit analysis.

Visualization techniques such as bar charts, histograms, box plots, scatter plots, and correlation heatmaps make it easier to understand sales performance, profit variation, discount relationships, and numerical relationships.

The analysis shows that **Technology has the highest total sales among the three categories in the analyzed dataset**, while the dataset also contains considerable variation in profit, including both positive and negative values.
This project provides a strong foundation for further business intelligence, dashboard development, and predictive analytics work.
