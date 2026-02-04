Synthetic Customer Purchase Data Analysis

Project Overview

This project focuses on generating and analyzing a synthetic customer transaction dataset using Python. The objective is to demonstrate the complete Exploratory Data Analysis (EDA) process, including data generation, cleaning, statistical analysis, visualization, and interpretation of customer purchase behavior.

Objectives

Generate a synthetic dataset of customer records

Perform data cleaning and validation

Compute descriptive statistics

Visualize purchase behavior patterns

Analyze relationships between customer attributes
Present clear initial findings and insights

Technologies Used

Python

NumPy – data generation

Pandas – data manipulation

Matplotlib – data visualization

Seaborn – advanced visualization

Project Workflow

Data Generation
Created synthetic customer data using NumPy

Stored data in a Pandas DataFrame
Data Cleaning & Validation
Checked for missing values

Removed duplicate records

Validated data ranges

Identified potential outliers using the IQR method
Initial Findings Presentation
Dataset shape and structure

Data types and summary statistics

Central tendency and dispersion metrics

Key business observations printed in a structured format
Descriptive Statistics

Mean, median, standard deviation

Minimum and maximum values for numeric variables

Data Visualization

Histogram
Purchase Amount of distribution
Age of distribution
AnnualIncome of distribution

 Scatter plot
 Age vs Purchase Amount
 Age vs AnnualIncome
 AnnualIncome vs Purchase Amount

 Correlation heatmap for numerical variables

 relationships among Age, Annual Income, and Purchase Amount
 Values close to 1 → strong positive relationship

Values close to -1 → strong negative relationship

Values near 0 → weak or no relationship

In most synthetic datasets like this, you’ll usually observe:

Very weak correlation between Age and PurchaseAmount

Low or moderate correlation between AnnualIncome and PurchaseAmount
Interpretation
Analysis of purchase behavior

Identification of variability and trends

Key Insights

The dataset shows no missing or duplicate values, indicating good data quality.

Customer ages span a wide demographic range.

Purchase amounts exhibit noticeable variability, suggesting diverse spending behavior.

Correlation analysis shows weak to moderate relationships among variables, which is expected in synthetic data.

Conclusion

This project successfully demonstrates the end-to-end EDA process using Python. By combining data cleaning, statistical analysis, visualization, and interpretation, it provides meaningful insights into customer purchase behavior and serves as a strong foundation for further data analysis or machine learning tasks.




