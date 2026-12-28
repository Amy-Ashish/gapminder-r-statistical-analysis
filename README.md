# Global Health & Economic Data Analysis in R (Gapminder)

A complete statistical computing and data visualization project in **R**, exploring global **life expectancy**, **population**, and **GDP per capita** from **1952 to 2007** using the Gapminder dataset.

## Files in this Repository
- **`gapminder_clean.csv`** — Clean dataset (1,704 rows, 6 columns: `country`, `continent`, `year`, `lifeExp`, `pop`, `gdpPercap`).
- **`R_AmyAshish_01_Formatted.ipynb`** — Full Google Colab (R runtime) notebook covering:
  - Vectors, matrices, arrays, data frames, and lists
  - Descriptive statistics, moments, skewness, kurtosis, and frequency tables
  - Data visualization (histograms, boxplots, scatterplots, pairs plots, and saving PNG/PDF charts)
  - Conditional statements, `for` loops, `while` loops, numerical methods, and Monte Carlo simulations

## Load the Dataset Directly in R
```r
gm <- read.csv("[https://raw.githubusercontent.com/Amy-Ashish/gapminder-r-statistical-analysis/refs/heads/main/gapminder_clean.csv](https://raw.githubusercontent.com/Amy-Ashish/gapminder-r-statistical-analysis/refs/heads/main/gapminder_clean.csv)",
               stringsAsFactors = TRUE)
head(gm)
