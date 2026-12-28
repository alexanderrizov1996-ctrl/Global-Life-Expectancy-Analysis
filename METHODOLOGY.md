# Methodology

## 1. Research Design

This project uses a quantitative approach to explore relationships between life expectancy and economic and social factors across countries from 2000 to 2021.

The analysis focuses on four variables:

- Life expectancy at birth
- GDP per capita (PPP)
- Secondary school enrollment
- Urban population (%)

## 2. Data Collection

Data was collected from two independent sources:

- World Health Organization (WHO): life expectancy at birth.
- World Bank: GDP per capita, secondary school enrollment and urban population.

The analysis covers the period from 2000 to 2021.

## 3. Data Cleaning and Integration

The WHO dataset was filtered to include country-level observations for both sexes.

The World Bank datasets were cleaned separately. Records were restricted to country codes available in the cleaned WHO dataset to avoid regional aggregates.

The datasets were combined using ISO3 country codes and years as common identifiers.

The final merged dataset contains 4,070 observations from 185 countries.

## 4. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was used to understand the structure and distribution of the data.

The analysis included:

- Descriptive statistics
- Life expectancy distribution
- Changes in average life expectancy over time
- Scatter plots of life expectancy against the selected factors
- Correlation analysis

Pearson correlation coefficients were used to measure the strength and direction of linear relationships between variables.

## 5. Linear Regression

A multiple linear regression model was developed to examine the relationship between life expectancy and three predictors:

- GDP per capita
- Secondary school enrollment
- Urban population

The regression dataset included 2,883 complete observations from 176 countries.

Rows containing missing values in the selected variables were excluded from the regression analysis.

## 6. Model Validation

The data was divided into training and testing sets using GroupShuffleSplit.

Countries were used as groups to ensure that observations from the same country did not appear in both sets.

The training set contained 140 countries, while the testing set contained 36 countries.

## 7. Model Evaluation

The model was evaluated using three metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Residual analysis was also performed using:

- Residual plots
- Residual distribution histogram
- Boxplot of residuals
- Mean and standard deviation of residuals

The Variance Inflation Factor (VIF) was calculated to check multicollinearity between predictors.

## 8. Limitations

The analysis identifies statistical relationships but does not establish causation.

The regression model uses only three predictors, while other factors may also influence life expectancy.

In addition, missing observations reduced the regression dataset compared with the original merged dataset.