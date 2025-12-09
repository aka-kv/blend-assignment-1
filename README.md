# Amazon Sales Data Analysis - Assignment 1

Hey there! 👋

This folder contains my complete solution for the eRetail Sales Data Cleaning & Exploratory Analysis assignment.

## What's Inside?

- **Amazon_Sales_Analysis.ipynb** - The main Jupyter notebook with all the code, analysis, and visualizations
- **Amazon_Sale_Report_Cleaned_Final.csv** - The cleaned dataset after processing
- **README.md** - This file you're reading right now

## What I Did

### 1. Data Cleaning
I tackled the messy raw data by:
- Handling missing values (different strategies for different columns)
- Removing duplicate transactions
- Fixing incorrect data types
- Converting date columns to proper datetime format
- Cleaning up numeric columns that had issues

### 2. Object-Oriented Approach
As requested, I implemented **two main classes**:
- **`DataCleaner`** - Handles all data cleaning operations
- **`SalesAnalyzer`** - Computes KPIs and generates insights

This keeps the code organized and reusable!

### 3. Key Performance Indicators (KPIs)
I calculated several important metrics:
- **Monthly Revenue** - Sales trends over time
- **Region-wise Sales** - Which regions perform best
- **Profit Margin (%)** - How profitable we are
- **Average Order Value** - Typical transaction size
- **Top Selling Categories** - What products sell most
- **Cancellation Rate** - Order fulfillment insights
- **City-Level Performance** - Granular sales breakdown

### 4. Visualizations
Created clear charts to show:
- Sales trends over time
- Regional performance comparisons
- Top categories and products
- Outlier detection (unusual orders)
- Distribution analysis

All done with **Matplotlib** and **Seaborn** for professional-looking plots!

## How to Run

1. Make sure you have Python installed with these libraries:
   - pandas
   - numpy
   - matplotlib
   - seaborn

2. Open `Amazon_Sales_Analysis.ipynb` in Jupyter Notebook or VS Code

3. Run all cells from top to bottom

4. The cleaned data will be saved as `Amazon_Sale_Report_Cleaned_Final.csv`

## Dataset Details

- **Source**: Amazon India Fashion Sales (April-May 2022)
- **Original Size**: 128,975 transactions with 24 columns
- **Time Period**: Approximately 2 months of sales data

## Key Findings

The notebook includes detailed analysis and insights, but here are some highlights:
- Identified sales patterns across different states
- Discovered which product categories drive the most revenue
- Analyzed order fulfillment and cancellation trends
- Detected unusual transactions (outliers)


