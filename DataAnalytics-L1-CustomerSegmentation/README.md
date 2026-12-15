Customer Segmentation Analysis

1. Project Overview

This project focuses on Customer Segmentation Analysis using the Mall Customers dataset. It uses Python and the K-Means clustering algorithm to group customers based on their annual income and spending score.

2. Objective

- Analyse customer demographic information.
- Understand customer income and spending patterns.
- Identify different customer segments.
- Apply K-Means clustering.
- Visualize customer groups.
- Provide business recommendations based on the results.

3. Dataset Description

The Mall Customers dataset contains 200 customer records and the following attributes:

- CustomerID
- Genre
- Age
- Annual Income (k$)
- Spending Score (1-100)

4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

5. Data Preprocessing

- Loaded and inspected the dataset.
- Checked missing values and duplicate records.
- Converted columns into appropriate data types.
- Cleaned the data for analysis.
- Standardized clustering features using StandardScaler.

6. Exploratory Data Analysis

The project includes:

- Customer distribution by genre.
- Age distribution.
- Annual income distribution.
- Spending score distribution.
- Income and spending comparisons by genre.
- Correlation heatmap.

7. Machine Learning Method

K-Means clustering was used to group customers.

The Elbow Method was used to examine the suitable number of clusters. Five clusters were selected for the final analysis.

The silhouette score for the final clustering was 0.5547.

8. Key Results

A total of 200 customers were grouped into five clusters:

Cluster| Customers| Customer Segment
1| 81| Moderate Income - Moderate Spending
2| 39| High Income - High Spending
3| 22| Low Income - High Spending
4| 35| High Income - Low Spending
5| 23| Low Income - Low Spending

9. Business Recommendations

- Provide premium offers and loyalty rewards to high-income, high-spending customers.
- Use personalized promotions for high-income, low-spending customers.
- Offer reward points and value bundles to low-income, high-spending customers.
- Introduce affordable offers for customers with lower income and spending scores.
- Develop targeted marketing campaigns for different customer segments.

10. Project Structure

DataAnalytics-L1-CustomerSegmentation/
│
├── Customer_Segmentation.ipynb
├── Mall_Customers.xls
├── README.md
│
└── Customer_Segmentation_Results/
    ├── Graphs/
    ├── Reports/
    ├── Segmented_Customers.csv
    └── Cleaned_Mall_Customers.csv

11. Conclusion

This project successfully applied data analysis and K-Means clustering to identify five different customer segments. The findings can help businesses understand customer behaviour, improve marketing strategies and make better business decisions.

12. Limitation

The dataset provides a spending score rather than actual transaction history. Therefore, the analysis uses the spending score as an indicator of customer spending behaviour.