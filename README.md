# Online Retail: Sales Analysis and Interactive Dashboard

**Module:** Data Visualisation and Communication
**Author:** Fredrick Kimutai | **Student number:** 2024658


## About this project
This project analyses a year of transactions (1 December 2010 to 9 December 2011) from a UK-based gift wholesaler. The company has never analysed its sales data, so the notebook answers four business questions:

1. How do sales change over time?
2. Which products drive revenue?
3. Which countries matter most?
4. What does a typical order look like, and how much does the business depend on loyal customers?

## What is in the notebook
1. **Data quality assessment:** missing values, duplicates, cancellations, invalid values and outliers.
2. **Data cleaning and preparation:** a step-by-step cleaning process with row counts and a reason for every decision, plus new columns such as `TotalPrice`.
3. **Exploratory data analysis:** seven charts (line, bar, horizontal bar, histogram, boxplot and scatter plot), each with an objective, a reason for the chart type and a summary of what it shows.
4. **Interactive dashboard:** filters for date range, country and minimum order value that update headline numbers and four charts together.
5. **Key findings and limitations.**

## How to run it
1. Install [Anaconda](https://www.anaconda.com/download), which includes Jupyter Notebook, pandas, matplotlib, seaborn and ipywidgets.
2. Download `Online_Retail.xlsx`  and place it **in the same folder as the notebook**. The data file is not stored in this repository
3. Open `Online_Retail_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Choose **Kernel > Restart & Run All**. Loading the Excel file takes about 30 seconds.
5. Scroll to **Section 4** to use the dashboard.


## Tools used
- Python 3
- pandas for data cleaning and analysis
- matplotlib and seaborn for the static charts
- ipywidgets for the interactive dashboard

## Data source
Chen, D. (2015) *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
