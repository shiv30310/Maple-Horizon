# Maple Horizon: The Future of Immigration

### Trends in Canadian study permits and work permits, 2000-2023

A data science project that cleans, explores and visualizes official Canadian immigration data to answer one question: **who is coming to Canada to study and work, where do they settle, and how fast is it changing?**

Python | pandas | Matplotlib | scikit-learn | Jupyter Notebook

---

## Table of contents

1. [Why this project exists](#why-this-project-exists)
2. [Key findings at a glance](#key-findings-at-a-glance)
3. [Results and charts](#results-and-charts)
4. [Project objectives](#project-objectives)
5. [Data](#data)
6. [How the project works](#how-the-project-works)
7. [Repository structure](#repository-structure)
8. [How to run it](#how-to-run-it)
9. [Limitations and honest notes](#limitations-and-honest-notes)
10. [Next steps](#next-steps)

---

## Why this project exists

Since 2020, the number of international students, foreign workers and asylum seekers in Canada has risen sharply. The government is putting measures in place to manage this, but it lacks well-organized, analyzed data showing **where newcomers come from, where they settle, and whether that matches policy priorities**.

This project turns raw government spreadsheets into clean tables and charts that make those patterns easy to see.

## Key findings at a glance

All numbers below come from the study permit files in this repository (unique people holding a study permit).

| Finding | Number |
|---|---|
| Study permit holders in 2000 | 122,620 |
| Study permit holders in 2019 (pre-pandemic peak) | 637,780 |
| Study permit holders in 2020 (pandemic dip) | 527,195 (about 17% lower than 2019) |
| Study permit holders in 2023 | 1,040,985 (about 8.5 times the 2000 level) |
| Top two source countries in 2023 | India (427,085) and China (102,150), together about 51% of all holders |
| Province with the most students in 2023 | Ontario (539,480), about 52% of the national total |
| Share studying at the post-secondary level in 2023 | About 81% of holders with a stated province |

In short: growth was slow and steady until about 2015, then accelerated. A short pandemic dip in 2020 was followed by record highs, driven mainly by India. China, the long-time leader, peaked around 2019 and has declined since.

---

## Results and charts

### 1. Total study permit holders, 2000-2023

![Total study permit trend](images/01_total_trend.png)

The number of study permit holders stayed under 200,000 until 2008, passed 500,000 in 2018, dipped in 2020, and then more than doubled between 2020 and 2023.

### 2. Which countries send the most students?

![Top 10 countries](images/02_top10_countries.png)

India and China are far ahead of everyone else. Adding up every year from 2000 to 2023, each has contributed nearly 2 million permit-years, compared with about 541,000 for South Korea in third place.

### 3. How the leading countries changed over time

![Top 5 country trends](images/03_top5_trends.png)

- India was a minor source in 2000 (2,210) and grew to 427,085 by 2023.
- China grew strongly through 2019 (140,535), then declined to 102,150.
- South Korea, France and the United States stayed comparatively flat.

### 4. Where do students settle?

![Provinces in 2023](images/04_provinces_2023.png)

Ontario, British Columbia and Quebec together host roughly 83% of study permit holders. The Atlantic provinces and the territories host far fewer. The source file also lists 16,345 holders whose province was not stated.

### 5. What are they studying?

![Study level](images/05_study_level.png)

Post-secondary study (college and university) accounts for most of the growth. The "Secondary or less" group also grew after 2020, while "Other studies" stayed fairly flat.

### 6. Is the growth a straight line?

![Linear trend](images/06_regression_trend.png)

A straight-line fit gains roughly 30,000 holders per year (R-squared about 0.80), but the points curve upward and sit well above the line after 2021. Growth is accelerating, so a simple linear model underestimates recent years.

### 7. How uneven are the countries?

![Boxplot by year](images/07_boxplot_by_year.png)

In every year, the typical country has only a few hundred permit holders, while a small group of countries sits far above the box. The vertical scale is logarithmic so both groups are visible.

---

## Project objectives

From the original project proposal:

1. Analyze yearly immigration inflows from different countries and channels.
2. Determine where newcomers settle across Canadian provinces.
3. Examine what levels of study international students choose and how trends changed over the past decade.
4. Analyze trends in the permit types people hold when entering Canada.

**Scope:** the analysis focuses on study permit data (country of origin, province, level of study). Individual-level records are excluded, and only public aggregated data is used.

## Data

Six Excel workbooks, three raw and three cleaned versions. The raw files are kept unchanged and cleaned output is saved as separate files.

| Dataset | Raw file | Cleaned file | What it contains |
|---|---|---|---|
| Study permits by country | `education_visa_countrywise.xlsx` | `education_visa_countrywise_cleaned.xlsx` | Permit holders per country of citizenship, 2000-2023 |
| Study permits by province | `education_visa_provincewise.xlsx` | `education_visa_provincewise_cleaned.xlsx` | Permit holders per province/territory and level of study, 2000-2023 |
| Work permits by country | `work_visa_countrywise.xlsx` | `cleaned_work_visa_countrywise.xlsx` | Work permit holders per country of citizenship |

Notes on the raw data:

- Counts are rounded (to the nearest 5) and small values are suppressed with `--`. This is standard for official statistics.
- Numbers are stored as text with commas (for example `1,040,985`) and must be converted before analysis.
- The files include summary rows such as "Total unique persons" that must not be treated as countries.

**Before reusing this data**, confirm the original source and its licence. The files appear to come from Immigration, Refugees and Citizenship Canada (IRCC) open data, but this README does not link a specific table. Add the exact source link here.

## How the project works

```
Raw Excel files  ->  Cleaning  ->  Cleaned Excel files  ->  Visualization  ->  Modeling
```

1. **Data collection:** download public immigration tables.
2. **Data cleaning:** convert text to numbers, handle `--` and missing values, remove summary rows, tidy headers.
3. **Preprocessing and outliers:** prepare the data for charts and models, and identify unusually large countries.
4. **Analysis and visualization:** reusable plotting functions in `visualization.ipynb`:
   - Whole-country views: total trend, top 10 pie, top 10 bar, regression line, bar chart of all countries.
   - Two-country comparison: area, histogram, line and pie charts for the last five years.
   - Single-country views: line, scatter, regression.
   - Distribution views: box plots for one country, all years and totals.
5. **Predictive modeling:** an experiment to estimate permit counts from historical data, evaluated with MSE and RMSE.

### Tools

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, scikit-learn, statsmodels, openpyxl. The proposal also lists Seaborn and PyTorch as possible additions.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── code.ipynb                  # Data cleaning and preparation
├── visualization.ipynb         # All chart functions and example calls
├── data/
│   ├── education visa/         # Study permit files (raw and cleaned)
│   └── work visa/              # Work permit files (raw and cleaned)
└── images/                     # Charts used in this README
```

Adjust the folder names if your layout differs. The visualization notebook reads `data/education visa/education_visa_countrywise_cleaned.xlsx`, so keep that path or edit the `pd.read_excel(...)` line.

## How to run it

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open the notebooks
jupyter notebook
```

Run `code.ipynb` first to produce the cleaned files, then `visualization.ipynb` to draw the charts.

To compare two countries, change the names in this call:

```python
plot_last_5_years_variety(df, 'Afghanistan', 'Albania')
```

## Limitations and honest notes

- **The cleaned country file is missing major countries.** `education_visa_countrywise_cleaned.xlsx` has 132 countries, versus 222 in the raw file. Countries with any suppressed (`--`) cell appear to have been dropped, including India, China, the United States, Nigeria and the Philippines. Any ranking built from the cleaned file (such as the top-10 pie chart in the notebook) therefore leaves out the biggest sources. The charts in this README use the raw file with `--` treated as 0. Fixing this in the cleaning step is the top next step.
- **The cleaned file has no Total row.** The notebook function `trend_of_immigration_over_years` reads the last row as the total, but in the cleaned file the last row is Zimbabwe.
- **Counts are rounded and suppressed**, so small countries are approximate.
- **Not a forecast.** The linear trend above is for illustration. The accuracy of any model that predicts a year from other years, including later ones, does not show how well it predicts future permit counts.
- **Study permits show who held a permit, not where they ended up.** The data does not show permanent residency outcomes.

## Next steps

- Rebuild the cleaning step so suppressed values become 0 or missing instead of removing the whole country.
- Add the work permit analysis with year labels and the same chart set.
- Add a proper time-based forecast, training on early years and testing on later ones, and report MSE and RMSE.
- Add Seaborn heatmaps of country by year.
- Add field-of-study and permanent-residency data to follow students beyond their permits.
