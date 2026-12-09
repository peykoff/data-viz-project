SUPSI 2025-26  
Data Visualization course, C-D3202E 
Teacher Giovanni Profeta


# Too much, too little: the global food paradox
Authors: Artem Starodubtsev, Mahdi Hamrouni, [Petar Neykov](https://github.com/peykoff)


## Abstract
The world produces enough food for everyone, yet obesity, hunger and food waste exist side by side. This project compares countries on the share of obese adults, the cost of a healthy diet, GDP per capita and population, and puts them next to undernourishment, extreme poverty and food waste per capita. The goal is to show where people eat too much, where they eat too little, and how strongly this depends on how rich a country is.


## Introduction
Obesity is usually seen as a problem of rich countries and hunger as a problem of poor ones. The data shows a more mixed picture: in many middle-income countries obesity is rising while part of the population still cannot afford a healthy diet. At the same time a large amount of food is wasted by households, shops and restaurants.

We look at these questions:
- Does the share of obese adults grow with GDP per capita, and does it differ by continent?
- How much does a healthy diet cost, compared with what people earn?
- Where is undernourishment still high, and how does it relate to extreme poverty?
- How much food is wasted per person, and where (households, retail, restaurants)?


## Data sources
All datasets are country-level time series. Most come from [Our World in Data](https://ourworldindata.org), which republishes data from international organisations.

| Indicator | Unit | Original source | Years used |
|---|---|---|---|
| [Share of adults defined as obese](https://ourworldindata.org/grapher/share-of-adults-defined-as-obese) | % of adults with BMI ≥ 30 | WHO | 2017-2022 |
| [Cost of a healthy diet](https://ourworldindata.org/grapher/cost-healthy-diet) | int. $ (PPP) per person per day | FAO, World Bank | 2017-2023 |
| [GDP per capita](https://ourworldindata.org/grapher/gdp-per-capita-worldbank) | int. $ (PPP, 2021 prices) | World Bank | 2017-2023 |
| [Population](https://ourworldindata.org/grapher/population-with-un-projections) | people | UN World Population Prospects | 2017-2023 |
| [Food waste per capita](https://ourworldindata.org/grapher/food-waste-per-capita) | kg per person per year | UNEP (SDG 12.3.1) | 2017-2022 |
| [Prevalence of undernourishment](https://www.kaggle.com/datasets/whenamancodes/hunger-and-undernourishment-data) | % of population | FAO, via Kaggle | 2001-2019 |
| [People in extreme poverty](https://ourworldindata.org/grapher/total-population-in-extreme-poverty) | people living on less than $3 a day (2021 prices) | World Bank PIP | 1963-2024 |


## Data pre-processing
Done in Python with pandas.

1. Keep the years from 2017, the first year with data on the cost of a healthy diet.
2. Rename the long column names (for example `GDP per capita, PPP (constant 2021 international $)` → `gdp`).
3. Merge obesity, cost of a healthy diet, GDP per capita and population on `Entity` and `Year`, and drop the rows with missing values.
4. Remove aggregates such as `World`, and add the continent of each country with `country_converter`.
5. Clean food waste, undernourishment and poverty in the same way and save each one as a separate file.

The result is `data.csv`, with 172 countries, 2017-2023, 1192 rows. There are also `data_food_waste.csv`, `data_undernourishment.csv` and `data_poverty.csv`.

```Python
import pandas as pd
import country_converter as coco

df = pd.merge(df_cost_healthy, df_gdp_percapita, on=['Year', 'Entity'], how='right').dropna()
df = pd.merge(df, df_population, on=['Year', 'Entity'], how='right').dropna()
df = df[df['Entity'] != 'World']
df['Region'] = coco.CountryConverter().convert(df['Entity'], to='continent', not_found='Unknown')
df = df.merge(df_obese[['Year', 'Entity', 'bmi']], on=['Year', 'Entity'], how='left')
df.to_csv('data.csv', index=False)
```

Note: in `data.csv` the column `bmi` is the share of obese adults (%), not an average BMI.


## Data visualizations
*To be completed when the visualizations are ready.*

### Title of the data visualization n. 1
*Description*

[<img src="assets/images/03.png" width="800" alt="Placeholder image">]()

### Title of the data visualization n. 2
*Description*

[<img src="assets/images/04.png" width="800" alt="Placeholder image">]()


## Key findings
*To be completed.*

## Next steps
*To be completed.*
