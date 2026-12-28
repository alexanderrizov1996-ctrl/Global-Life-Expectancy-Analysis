# Research Results

## 1. Dataset Overview

The final dataset contains:

- 185 countries
- 4,070 observations
- 22 years of data (2000–2021)

The data combines life expectancy information from the World Health Organization (WHO) with economic and social indicators from the World Bank.

## 2. Life Expectancy Trends

The analysis shows that average life expectancy increased between 2000 and 2019.

A decrease was observed in 2020 and 2021. This period coincided with the COVID-19 pandemic, although this analysis does not establish a causal relationship.

## 3. Correlation Analysis

The Pearson correlation analysis identified positive relationships between life expectancy and all three selected factors:

| Factor | Correlation |
|---|---:|
| Education | 0.806 |
| Urban population | 0.674 |
| GDP per capita | 0.653 |

Education showed the strongest positive correlation with life expectancy in this dataset.

## 4. Linear Regression Results

The multiple linear regression model used three predictors:

- GDP per capita
- Secondary school enrollment
- Urban population

The regression dataset contained 2,883 complete observations from 176 countries.

Model evaluation results:

| Metric | Result |
|---|---:|
| MAE | 2.94 years |
| RMSE | 3.70 years |
| R-squared | 0.76 |

The model explained approximately 76% of the variation in life expectancy in the test dataset.

## 5. Residual Analysis

Most residuals were concentrated around zero.

However, the residual distribution was not perfectly symmetrical and included several negative outliers.

The residual plots also showed some patterns, suggesting that the linear model does not capture all relationships in the data.

## 6. Multicollinearity Analysis

The Variance Inflation Factor (VIF) values were:

| Predictor | VIF |
|---|---:|
| GDP | 1.975 |
| Education | 2.038 |
| Urban population | 2.220 |

All values were below 3, indicating that multicollinearity was not a serious concern among the selected predictors.

## 7. Main Conclusion

The results suggest that economic and social factors are positively related to life expectancy.

Education showed the strongest correlation among the selected factors.

However, correlation does not imply causation. The model also has limitations because it uses only three predictors and excludes observations with missing values.

Further research could include additional health, environmental and social indicators.