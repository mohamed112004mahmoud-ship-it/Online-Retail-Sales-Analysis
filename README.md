# Online Retail Sales Analysis

**GitHub repository description:** Exploratory analysis of the UCI Online Retail dataset using Python, Pandas, and Seaborn to study sales trends, products, countries, customers, cancellations, and pricing.

## Project overview

This project explores online retail transactions with Python. The notebook prepares the data, calculates sales, and analyzes sales over time, product and country performance, customer behavior, invoice cancellations, and the relationship between price and quantity.

## Dataset

The dataset used in this project is available on [Kaggle – Online Retail CSV](https://www.kaggle.com/datasets/fadouamounir/online-retail-csv). It contains invoice numbers, product codes and descriptions, quantities, invoice dates, unit prices, customer IDs, and countries.

The raw and cleaned CSV files are not included in this repository because they are large. Download the original dataset from UCI and place `OnlineRetail.csv` in the `data/` folder before running the notebook. The notebook reads it with `encoding="cp1252"`.

## Questions explored

1. How do total sales change from month to month, and which month had the highest sales?
2. Which 10 countries had the highest total sales?
3. Which 10 products generated the most revenue?
4. Which 10 products sold the most units, and are they the same products that generated the most revenue?
5. What were the average, highest, and lowest invoice values?
6. Which day of the week and hour had the most sales?
7. Which customers purchased more than once, and who were the top customers by total spending?
8. What percentage of invoices were cancelled, and were cancellations higher in certain months?
9. Are higher-priced products generally sold in smaller quantities?
10. Are sales concentrated in a small number of products or countries?

## Tools and preparation

- Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, and Seaborn
- Parsed invoice date and time fields
- Reviewed missing values and potential outliers using the IQR rule
- Calculated line sales as `Quantity × UnitPrice`
- Summarized and visualized sales by month, country, product, customer, day, and hour

Outlier removal can exclude legitimate large orders or returns, so interpret results with that cleaning choice in mind.

## Visualizations

### Monthly sales trend

![Monthly sales trend](<Images/Monthly Sales Trend.png>)

### Top 10 countries by sales

![Top 10 countries by sales](<Images/Top 10 Countries by Sales.png>)

### Top 10 products by revenue

![Top 10 products by revenue](<Images/Top 10 Products by Revenue.png>)

### Top 10 products by quantity sold

![Top 10 products by quantity sold](<Images/Top 10 Products by Quantity Sold.png>)

### Invoice value distribution

![Invoice value distribution](<Images/Invoice Value Distribution.png>)

### Sales by day of the week

![Sales by day of the week](<Images/Sales by Day of the Week.png>)

### Sales by hour

![Sales by hour](<Images/Sales by Hour.png>)

### Top repeat customers by invoice count

![Top repeat customers by invoice count](<Images/Top 10 Repeat Customers by Number of Invoices.png>)

### Top customers by total spending

![Top customers by total spending](<Images/Top 10 Customers by Total Spending.png>)

### Monthly invoice cancellation rate

![Monthly invoice cancellation rate](<Images/Monthly Invoice Cancellation Rate.png>)

### Unit price and quantity correlation

![Unit price and quantity correlation](<Images/Correlation Between Unit Price and Quantity.png>)

### Top 10 countries by total sales

![Top 10 countries by total sales](<Images/Top 10 Countries by total_Sales.png>)

## Run the notebook

1. Install Python and the required libraries:

   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```

2. Download the dataset from UCI and place `OnlineRetail.csv` in `data/`.
3. Open `Online_Retail_analysis.ipynb` in VS Code or Jupyter and run the cells.

## Repository structure

```text
Online_Retail_analysis/
├── data/                         # Place the downloaded CSV here (not tracked)
├── Images/                       # Chart images displayed above
├── Online_Retail_analysis.ipynb
└── README.md
```
