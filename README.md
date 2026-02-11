![Rent Comparison Plot](rent_comparison.png)
# Brazil Housing Analysis 🇧🇷

This project analyzes rental prices in various districts of Brazil, converting currency to USD and exploring the relationship between apartment area and cost.

## Project Highlights
* **Currency Conversion:** Rent was converted from BRL to USD using an exchange rate of 0.19.
* **Data Cleaning:** Handled district-specific data and prepared visualizations for mean rent.
* **Statistical Insight:** During the analysis, several districts (like *Rua João Adolfo*) returned `NaN` for correlation. This was because every apartment in that specific data subset had the exact same square footage, resulting in zero variance.

## Files
* `Brazil_housing_analysis.ipynb`: The main Python analysis.
* `data.csv`: The raw dataset used for this project.
