House Price Prediction Using Linear Regression

Oasis Infobyte Data Science Internship – Task 3

Project Overview

This project focuses on predicting house prices using a Machine Learning algorithm called Linear Regression.

The model uses different housing features, such as area, bedrooms, bathrooms, stories, parking, and furnishing status, to estimate house prices.

Objectives

- Explore and understand the housing dataset.
- Perform data cleaning and preprocessing.
- Analyze numerical and categorical features.
- Visualize important patterns and relationships.
- Build a Linear Regression model.
- Predict house prices.
- Evaluate model performance using evaluation metrics.

Dataset Information

Dataset Name: Housing.csv

- Total Records: 545
- Total Columns: 13
- Target Variable: "price"

Features

- Price
- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road
- Guest Room
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status

Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Project Workflow

1. Import required libraries.
2. Load the housing dataset.
3. Perform data exploration.
4. Check missing values and duplicate records.
5. Separate input features and target variable.
6. Preprocess numerical and categorical features.
7. Split the dataset into training and testing sets.
8. Train the Linear Regression model.
9. Predict house prices.
10. Evaluate model performance.
11. Generate visualizations and reports.

Model Used

Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values.

In this project, it is used to estimate house prices based on the available housing features.

Model Performance

The model was evaluated using the testing dataset.

Evaluation Metric| Result
Mean Absolute Error (MAE)| 970043.40
Mean Squared Error (MSE)| 1754318687330.67
Root Mean Squared Error (RMSE)| 1324506.96
R² Score| 0.6529

The model achieved an R² score of approximately 65.29%.

Visualizations

The following visualizations were generated:

- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted Prices
- Residual Plot
- Feature Coefficients

Project Structure

House-Price-Prediction/
│
├── Housing.csv
├── House_Price_Prediction.ipynb
│
└── Results/
    ├── Graphs/
    │   ├── house_price_distribution.png
    │   ├── correlation_heatmap.png
    │   ├── actual_vs_predicted.png
    │   ├── residual_plot.png
    │   └── feature_coefficients.png
    │
    └── Reports/
        ├── prediction_results.csv
        ├── feature_coefficients.csv
        ├── model_evaluation.csv
        └── model_summary.txt

Conclusion

The House Price Prediction project was successfully implemented using Linear Regression.

The project demonstrates how machine learning can be applied to housing data to predict prices based on different property features.

It provided practical experience in data preprocessing, exploratory data analysis, visualization, model building, and evaluation.

Internship

Organization: Oasis Infobyte
Domain: Data Science
Task: Task 3 – House Price Prediction Using Linear Regression