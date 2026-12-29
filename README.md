# Global Health & Economic Data Analysis in R (Gapminder)

A complete statistical computing and data visualization project in **R**, exploring global **life expectancy**, **population**, and **GDP per capita** from **1952 to 2007** using the Gapminder dataset.

## Files in this Repository
- **`gapminder_clean.csv`** — Clean dataset (1,704 rows, 6 columns: `country`, `continent`, `year`, `lifeExp`, `pop`, `gdpPercap`).
- **`R_AmyAshish_01_Formatted.ipynb`** — Full Google Colab (R runtime) notebook covering:
  - Vectors, matrices, arrays, data frames, and lists
  - Descriptive statistics, moments, skewness, kurtosis, and frequency tables
  - Data visualization (histograms, boxplots, scatterplots, pairs plots, and saving PNG/PDF charts)
  - Conditional statements, `for` loops, `while` loops, numerical methods, and Monte Carlo simulations

## Key Findings (Gapminder, 1952–2007)
- **Income & Life Expectancy:** There is a moderate-to-strong positive correlation between `lifeExp` and `gdpPercap` ($r \approx 0.58$); life expectancy rises sharply with income at lower GDP levels before leveling off.
- **Regional Disparities:** Oceania and Europe consistently have the highest average life expectancy with the lowest variation, making **Oceania** the most consistent continent by coefficient of variation (CV). Africa accounts for the largest share of observations in the lower life-expectancy ranges.
- **Distribution Shape:** Global life expectancy is **left-skewed** (negative skewness, longer tail toward lower values) and **platykurtic** (flatter than a normal distribution), with **no IQR outliers**. By contrast, `gdpPercap` shows numerous high-end outliers reflecting wide global wealth inequality.
- **Population Weighting:** Weighting life expectancy by population shifts the global average slightly upward compared to the unweighted country mean.
- **Data Quality:** All 1,704 observations across the 6 variables are complete with **zero missing values**.

## Load the Dataset Directly in R
```r
gm <- read.csv("[https://raw.githubusercontent.com/Amy-Ashish/gapminder-r-statistical-analysis/refs/heads/main/gapminder_clean.csv](https://raw.githubusercontent.com/Amy-Ashish/gapminder-r-statistical-analysis/refs/heads/main/gapminder_clean.csv)",
               stringsAsFactors = TRUE)
head(gm)

