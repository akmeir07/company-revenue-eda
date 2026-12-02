# What drives a company's yearly revenue?

Exploratory data analysis of US public companies, done before building a regression model.
Author: Akmeiir Amirseit, SDU (course SDS 307 Modern Regression Analysis, Homework 1).

**Repository:** [github.com/akmeir07/company-revenue-eda](https://github.com/akmeir07/company-revenue-eda) · **Portfolio:** [akmeir07.github.io](https://akmeir07.github.io) · **All my projects:** [github.com/akmeir07](https://github.com/akmeir07)

| File | What it is |
|---|---|
| [`company_revenue_eda.ipynb`](company_revenue_eda.ipynb) | The full analysis, runs from top to bottom |
| `companies_clean.csv` | The data (one company in one fiscal year per row) |
| [`key_chart.svg`](key_chart.svg) | The key chart shown below |

## 1. Question

Which numbers in a company's financial statements move together with its yearly revenue, and does the data meet the conditions for a linear regression model?

## 2. Data

- **Source:** annual financial statements of US public companies from [SEC EDGAR](https://www.sec.gov/edgar/search/), the public filing database of the US Securities and Exchange Commission, fiscal years 2019 to 2024. The file in this folder is an already cleaned version.
- **One row:** one company in one fiscal year.
- **Size:** 10,778 rows and 20 columns: company name and identifier, fiscal year, revenue (in US dollars) and 16 financial numbers such as total assets, liabilities, cash and net income. There are no missing values.

## 3. Method

- **Shape of revenue:** histograms and a quantile plot (it compares the data with a normal bell curve). Revenue is extremely skewed, because a few giant companies are thousands of times bigger than a typical one, so I used a log transform.
- **Negative numbers:** profit numbers such as net income can be negative, so I used a signed log, which keeps the sign of a loss.
- **Which numbers move with revenue:** three kinds of correlation: Pearson on the raw scale, Pearson on the log scale, and Spearman, which uses only the order of the values and is not pulled by giant companies.
- **Straight-line check:** scatter plots of revenue against the strongest features, because linear regression assumes a straight-line relationship.
- **Repeated information:** the variance inflation factor, which shows how much a feature can be predicted from the other features. Above 10 means the feature mostly repeats the others.
- **Outliers and errors:** the interquartile range rule for extreme values, and checks for suspicious values in the data.

## 4. Main result

Revenue is very skewed (skewness 13.4), but after a log transform it is almost symmetric (skewness −0.68), so a model should predict log revenue. Company-size numbers move most closely with revenue: total assets and current liabilities both have a correlation of 0.91 on the log scale, while profit numbers are much weaker (net income 0.48). Several size numbers repeat the same information (variance inflation factor above 10), so the regression should use a reduced set of features.

![Company size, not profit, moves with revenue](key_chart.svg)

## 5. What I learned

Looking at the data before modelling changed the model itself: one log transform turned an unusable target into a well-behaved one. I also learned to tell real extreme companies, like Amazon, apart from data problems, such as values filled in with the column average.

## How to run

1. Keep `companies_clean.csv` in the same folder as the notebook.
2. Open the notebook in Jupyter or Google Colab and choose **Run all**.

Python libraries: pandas, NumPy, SciPy, Matplotlib, Seaborn.
