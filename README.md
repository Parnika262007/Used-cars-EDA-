# Exploratory Data Analysis (EDA) on a Used Cars Dataset

**Student:** Parnika Reddy  
**Project Type:** Individual Minor Project (UNLOX)  
**Submission Date:** December 22, 2026  

## Project Overview
This project performs a complete Exploratory Data Analysis (EDA) on a used cars dataset to inspect data quality, clean inconsistencies, calculate descriptive statistics, check for outliers, and visualize key patterns. As specified in the assignment brief, no machine-learning model is built.

## Files in This Repository
* **`Parnika Reddy _ Used Cars_ EDA.ipynb`** — Complete Jupyter Notebook containing data loading, cleaning, statistical analysis, outlier detection, and visualizations.
* **`Parnika_Reddy_Cars_EDA_Report.pdf`** — 8-section project report summarizing the methodology, tables, charts, written observations, key findings, limitations, and conclusion.

## Dataset Summary
* **Source:** Synthetic Used Cars Dataset generated programmatically in the notebook using NumPy (`seed = 42`) and Pandas (`n = 150` rows) to simulate real-world data quality issues.
* **Raw Shape:** 150 rows × 13 columns
* **Final Cleaned Shape:** 150 rows × 18 columns (0 missing values, 0 duplicates, 0 object columns after encoding)

## EDA Workflow
1. **Inspection:** Checked shape, column names, data types, missing values, and duplicates.
2. **Data Cleaning:** Dropped unnecessary columns (`car_id`, `listed_date`), standardized inconsistent category labels (e.g., `toyta` → `toyota`, `bengaluru` → `bangalore`, `auto` → `automatic`), and converted `km_driven` from text to numeric.
3. **Missing Value Imputation:** Imputed numerical missing values using the median and categorical missing values using the mode.
4. **Visualization & Analysis:** Created univariate, bivariate, and multivariate charts including a count plot, histogram with KDE, bar plot, correlation heatmap, and box plots.
5. **Outlier Check:** Applied the 1.5 × IQR rule to `price_inr` and `km_driven` (0 outliers detected).
6. **Encoding:** Applied one-hot encoding to categorical features and exported the cleaned dataset.

## Key Insights
* After standardizing labels, **Toyota** is the most common brand (49 listings) and **Bangalore** is the top city (52 listings).
* **Automatic** transmission accounts for 66.7% of the listings (100 automatic vs. 50 manual).
* Fuel types are nearly evenly distributed: **CNG** (52), **Petrol** (51), and **Diesel** (47).
* **Second-owner** cars are the most frequent category (67), followed by first-owner (60) and third-owner (23).
* Pairwise correlations between numerical features are close to zero, reflecting the independent random sampling of the synthetic dataset.
