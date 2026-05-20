# Customer Segmentation using RFM Analysis and K-Means Clustering

## Project Overview

This project performs customer segmentation using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering on e-commerce transaction data.

The objective is to identify different customer groups based on purchasing behavior and provide actionable business insights.

---

## Project Objectives

- Perform data cleaning and preprocessing
- Conduct Exploratory Data Analysis (EDA)
- Create RFM features
- Apply customer segmentation
- Implement K-Means clustering
- Generate customer insights

---

## Dataset Information

The dataset contains e-commerce transaction-level records including:

- CustomerID
- InvoiceNo
- InvoiceDate
- Product Description
- Quantity
- UnitPrice
- Country

---

## Project Workflow

### 1. Data Understanding
- Dataset shape
- Column information
- Statistical summary
- Missing value analysis
- Duplicate record detection

### 2. Data Cleaning
- Removed missing CustomerID values
- Removed missing descriptions
- Removed invalid quantities
- Removed invalid unit prices
- Removed duplicate records
- Converted date column into datetime format

### 3. Feature Engineering
- Revenue column creation
- Customer-level aggregation
- Average Order Value calculation

### 4. RFM Analysis
- Recency calculation
- Frequency calculation
- Monetary value calculation

### 5. Exploratory Data Analysis (EDA)
- Top countries by revenue
- Most sold products
- Top revenue-generating products
- Customer purchase frequency distribution
- Average order value distribution
- Outlier analysis

### 6. Customer Segmentation
- Standardization
- Elbow Method
- K-Means clustering
- Cluster analysis

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- JupyterLab

---

## Output Files

The project generates visualizations inside the `outputs/` folder.

---

## Results

The clustering process divided customers into different behavioral segments based on:

- Spending behavior
- Purchase frequency
- Recency of purchase

This segmentation helps businesses improve customer targeting, retention strategies, and marketing performance.

---

## Author
Ankita Tiwari
MBA Business Analytics