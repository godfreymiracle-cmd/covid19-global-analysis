# Global COVID-19 Cases and Deaths Analysis

**Exploratory Data Analysis | Python (Pandas, Matplotlib, Seaborn)**

An exploratory analysis of reported COVID-19 cases and deaths worldwide from 31 December 2019 to 1 July 2020, covering country rankings, continent comparisons, time trends, and population-adjusted figures.

---

## Objective

To answer 13 questions about the early spread of COVID-19:

1. Which countries reported the most cases and the most deaths?
2. What were the global totals and the overall reported death-to-case ratio?
3. Which continents were hit hardest, in cases and in deaths?
4. How did daily and monthly cases and deaths change over time?
5. How strongly are monthly cases and monthly deaths related?
6. Which countries and continents had the highest reported death-to-case ratios?
7. Which countries and continents had the most cases relative to their population?

## Dataset

- **File:** `covidset.csv`
- **Content:** daily reported COVID-19 cases and deaths by country, in the format published by the ECDC
- **Size:** 26,982 rows and 11 columns
- **Period:** 31 December 2019 to 1 July 2020
- **Key columns:** `dateRep`, `cases`, `deaths`, `countriesAndTerritories`, `popData2019`, `continentExp`

The raw dataset is not included in this repository.

## Tools

- Python
- Pandas and NumPy for data cleaning and analysis
- Matplotlib and Seaborn for visualisation
- Jupyter Notebook

## Data Preparation

- Checked missing values, duplicates, data types and descriptive statistics
- Restored Namibia's `geoId` ("NA"), which pandas had read as a missing value
- Left `countryterritoryCode` and `popData2019` empty for the Japan cruise-ship entry (64 rows), because it is not a country and has no population
- Converted `dateRep` to a datetime column (day-first format)
- Created a `year_month` column for monthly analysis
- Found 15 negative case values and 2 negative death values, and kept them in the totals (see Assumptions and Limitations)

## Analysis Steps

1. Global totals and reported death-to-case ratio
2. Top 10 countries by cases and by deaths
3. Cases and deaths by continent
4. Global daily and monthly trends
5. Correlation between monthly cases and deaths
6. Death-to-case ratio by country and by continent
7. Cases per 100,000 people by country and by continent

## Key Findings

- **Global totals:** about 10.45 million reported cases and 511,037 reported deaths, a reported death-to-case ratio of 4.89%.
- **Most cases:** United States (2,634,432), then Brazil (1,402,041), Russia, India and the United Kingdom.
- **Most deaths:** United States (127,410), then Brazil (59,594) and the United Kingdom (43,730).
- **Continents:** America had the most cases (about 5.33 million) and deaths (252,485), followed by Europe (2.44 million cases, 191,962 deaths).
- **Trends:** monthly cases peaked in June 2020 (4,244,686), while monthly deaths peaked earlier, in April 2020 (189,116).
- **Cases vs deaths:** the correlation between monthly cases and deaths was 0.88, a strong positive relationship. This does not prove that more cases directly caused more deaths.
- **Death-to-case ratio:** Yemen had the highest ratio (26.94%), followed by Sint Maarten (19.48%) and France (18.11%). Europe had the highest continent ratio (7.86%).
- **Population-adjusted:** Qatar had the most cases per 100,000 people (about 3,393), followed by San Marino (2,026) and Bahrain (1,630). By continent, America (about 526) was highest, then Europe (about 319).

## Visuals

### Top 10 countries by reported cases
![Top 10 cases](images/top10_cases.png)

### Top 10 countries by reported deaths
![Top 10 deaths](images/top10_deaths.png)

### Global daily reported cases
![Daily cases](images/daily_cases.png)

### Monthly global deaths
![Monthly deaths](images/monthly_deaths.png)

### Monthly cases vs monthly deaths
![Cases vs deaths](images/cases_vs_deaths.png)

### Top 10 countries by cases per 100,000 people
![Cases per 100k](images/cases_per_100k_country.png)

More charts are in the [images](images) folder.

## Assumptions and Limitations

- All figures are **reported** counts. Countries differed in testing coverage and reporting practices, so comparisons between them should be made carefully.
- The death-to-case ratio is a simple division of reported deaths by reported cases. It is not a true fatality rate, and small countries with few cases can show extreme ratios.
- The correlation is based on only 8 monthly data points, and December 2019 and July 2020 each cover a single day.
- Negative daily values are corrections made by the reporting authorities. They were kept, so totals include them. Together they reduce the totals by 7,124 cases (about 0.07%) and 1,949 deaths (about 0.38%), and a few single days on the daily charts dip below zero.
- The Japan cruise-ship entry has no population, so it has no per-100,000 figure. Its continent, "Other", is left out of the cases-per-100,000 continent chart.
- The data covers only the period up to 1 July 2020.

## How to Run

1. Clone this repository
2. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
3. Place `covidset.csv` in the same folder as the notebook
4. Open `covid.ipynb` and run all cells

## Folder Contents

```
covid19-global-analysis/
├── README.md
├── covid.ipynb
└── images/
```

## Author

**Godfrey Miracle**
Data Analyst

- LinkedIn: [Miracle Godfrey](https://www.linkedin.com/in/miracle-godfrey-815b60225/)
- GitHub: [godfreymiracle-cmd](https://github.com/godfreymiracle-cmd)
