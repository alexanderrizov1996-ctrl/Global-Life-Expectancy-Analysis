# Data Sources

## 1. World Health Organization (WHO)

- Dataset: Life expectancy at birth
- Indicator code: `WHOSIS_000001`
- API endpoint: https://ghoapi.azureedge.net/api/WHOSIS_000001
- Sex: Both sexes (`SEX_BTSX`)
- Unit: Years
- Period used: 2000–2021

## 2. World Bank – World Development Indicators

The following indicators were retrieved from the World Bank API:

| Variable | Indicator code | Description |
|---|---|---|
| GDP | `NY.GDP.PCAP.PP.KD` | GDP per capita, PPP (constant international dollars) |
| Education | `SE.SEC.ENRR` | School enrollment, secondary (% gross) |
| Urban_population | `SP.URB.TOTL.IN.ZS` | Urban population (% of total population) |

API base URL: https://api.worldbank.org/v2/

## 3. Data Processing and Integration

- Country identifier: ISO3 country code.
- Time identifier: year.
- Period: 2000–2021.
- WHO data were filtered to include country-level observations for both sexes.
- World Bank records were restricted to country codes present in the cleaned WHO dataset.
- The datasets were merged using country ISO3 codes and years.
- Missing GDP and Education values were retained in the merged dataset and excluded only when complete observations were required for regression analysis.
