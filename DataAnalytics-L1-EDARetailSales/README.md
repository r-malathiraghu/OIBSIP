Exploratory Data Analysis on Retail Sales Data

Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on retail sales data to understand sales performance, customer behaviour and product category trends.

The analysis helps identify important business insights that can support better decision-making.

Objective

- Understand the retail sales dataset.
- Identify sales trends over time.
- Analyse customer age and gender distribution.
- Compare product category performance.
- Study relationships between numerical variables.
- Provide useful business recommendations.

Dataset Details

- Dataset Name: retail_sales.csv
- Number of Records: 1,000
- Original Number of Columns: 9
- Missing Values: None
- Duplicate Records: None

Dataset Columns

1. Transaction ID
2. Date
3. Customer ID
4. Gender
5. Age
6. Product Category
7. Quantity
8. Price per Unit
9. Total Amount

Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

Analysis Performed

1. Data loading and inspection.
2. Data cleaning and preprocessing.
3. Descriptive statistical analysis.
4. Monthly and quarterly sales analysis.
5. Customer age distribution analysis.
6. Gender distribution analysis.
7. Product category revenue analysis.
8. Product category quantity analysis.
9. Correlation matrix and heatmap.
10. Sales distribution analysis.
11. Sales comparison by gender.
12. Top 10 customer transaction records.

Key Findings

- Total sales generated: ₹4,56,000.
- Average transaction amount: ₹456.
- Highest monthly sales: May 2023 (₹53,150).
- Highest quarterly sales: Q4 2023 (₹1,26,190).
- Electronics generated the highest revenue (₹1,56,905).
- Clothing recorded the highest quantity sold (894 units).
- The 46–60 age group had the highest customer count (331 records).
- Female customers contributed slightly higher total sales than male customers.

Business Recommendations

1. Maintain sufficient stock of Electronics products because they generate the highest revenue.
2. Introduce promotional offers for Clothing products to improve sales further.
3. Use discounts and seasonal campaigns during lower-sales periods.
4. Focus marketing campaigns on the major customer age groups.
5. Monitor monthly and quarterly sales to understand changing customer demand.

Dataset Limitations

- The dataset does not contain individual product names, so the top 10 best-selling individual products cannot be identified.
- Product performance is analysed at the category level.
- Complete customer purchase histories are not available for detailed repeat-purchase analysis.
- January 2024 may contain incomplete monthly data.

Project Structure

DataAnalytics-L1-EDARetailSales/
│
├── Retail_Sales_EDA.ipynb
├── retail_sales.csv
├── README.md
│
└── EDA_Results/
    ├── Graphs/
    ├── Reports/
    └── cleaned_retail_sales.csv

Conclusion

This project successfully analysed retail sales data using Python and data visualization techniques. The findings provide useful information about sales trends, customer distribution and product category performance. The insights can help businesses improve inventory management, marketing strategies and overall sales performance.