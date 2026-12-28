# Global Life Expectancy Analysis (2000–2021)

## Project Description

This project analyses life expectancy in different countries between 2000 and 2021.

The main goal is to explore how economic and social factors are related to life expectancy.

## Data Sources

The project uses data from two sources:

- World Health Organization (WHO)
- World Bank

## Variables

The analysis includes the following variables:

- Life expectancy
- GDP per capita (PPP)
- Secondary school enrollment
- Urban population (%)

## Methods

The project includes:

- Data collection and cleaning
- Data merging
- Exploratory Data Analysis (EDA)
- Descriptive statistics
- Correlation analysis
- Data visualization
- Linear regression

## Main Results

The correlation analysis showed positive relationships between life expectancy and all three selected factors.

- Education: 0.806
- Urban population: 0.674
- GDP: 0.653

The linear regression model achieved an R² score of 0.76 on the test dataset.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

- `data/raw/` — original datasets
- `data/processed/` — cleaned and merged dataset
- `global_life_expectancy_analysis.ipynb` — main analysis
- `Data_Sources.md` — detailed information about data sources
- `requirements.txt` — required Python libraries

## Conclusion

The results suggest that economic and social factors are related to life expectancy. However, correlation does not prove causation.