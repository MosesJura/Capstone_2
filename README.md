# Capstone 2: Business Analysis with Python — EmporiUm Sales Territory Analysis

## Project Overview

This project analyzes sales data for **EmporiUm**, a fictional growing student bookstore chain that sells textbooks, tech gear, art supplies, and other products both in-store and online. Sales are segmented by region, with each region containing multiple sales territories.

A marketing manager requested an analysis comparing sales in **two assigned territories** to inform marketing strategy. This repository contains the full analysis as a Jupyter Notebook, including data loading, cleaning, merging, analysis, and at least two Matplotlib visualizations.

**Territories analyzed:** South Carolina and Connecticut

## Data

The sample data includes multiple CSV files covering store sales, store details, products, product categories and customers. Key shared identifiers (e.g., `StoreID`, `ProductID`, `States`, `CategoriesID`, `SubcategoriesID`) enable merging across files for analysis.

Data was loaded with `pd.read_csv()` and inspected with `.info()` and `.head()` before analysis.

## Analysis Steps

1. **Setup** — Repository creation, data download, notebook creation, and data loading
2. **Load & Inspect** — Each CSV loaded individually with `.info()` confirmation
3. **Filter** — Boolean indexing and `.isin()` to scope relevant records
4. **Merge** — Left merges and chained merges to join sales, location, product, and customer data
5. **Dates & Periods** — `pd.to_datetime()` and `.dt.to_period('M')` for monthly analysis
6. **Group & Aggregate** — `.groupby()`, `.sum()`, `.count()`, `.agg()`, and `.reset_index()`
7. **Sort & Rank** — `.sort_values()`, `.head()`, `.nlargest()`
8. **Pivot Tables** — `pd.pivot_table()` with `.fillna(0)` for chart-ready output

## Visualizations

At least **two Matplotlib charts** are included:

- **Chart A — Monthly Revenue Trend** (line chart): Revenue over time by territory
- **Chart B — Category Revenue Comparison** (grouped bar chart): Revenue by product category and territory
- **Chart C — Store Ranking** (horizontal bar chart)]

## Key Findings
- Territory
- 
## Recommendation
> In Jupyter Notebook, In capstone 2 repository.

## Video Demonstration

**10-minute video presentation walkthrough:** https://drive.google.com/file/d/1w2u36TNmWxpYNLg4mkI6pPTRDT68cHx6/view?usp=sharing 

The video covers the project setup, analysis steps, visualizations, key findings, and recommendations.

## Live Presentation

A 5-minute live in-class presentation of the sales territory analysis, powerpoint in the repository.
