# Used-Car Price Analysis

## Project Overview
This project performs exploratory data analysis (EDA) and feature engineering on a dataset of used cars to understand the factors that influence resale prices. It transitions from raw data inspection to preparing a clean feature set for predictive modeling.

## Dataset
- **Source:** `/Car details v3.csv` (Car details v3)
- **Size:** 8,128 entries
- **Features:** Year of manufacture, selling price, kilometers driven, fuel type, transmission, and more.

## Key Steps
1. **Data Cleaning:** Handled missing values and removed unrealistic outliers in price and year.
2. **Feature Engineering:** 
   - Created `year`: Years since manufacture.
   - Created `km_driven`: Average usage intensity.
3. **Visualization:** Analyzed price distributions and correlations between vehicle age/mileage and market value.
4. **Modeling Preparation:** Scaled and selected numerical features for linear regression or tree-based models.

## Tools Used
- Python (Pandas, NumPy)
- Visualization (Matplotlib, Seaborn)
- Environment: Google Colab
