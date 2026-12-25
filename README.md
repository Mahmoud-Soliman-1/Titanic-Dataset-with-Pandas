# Titanic Passenger Survival Analysis

A pandas notebook cleans passenger records and compares survival rates by sex, class, and age group.

## Question
How did survival rates differ across passenger sex, ticket class, and age groups in the included dataset?

## Data
`titanic.xls` has 1,309 rows and 14 columns. The source is not cited in the repository. The age field has 263 missing values; the notebook fills them with zero before analysis.

## Method
The notebook removes several identifying or fare-related columns, fills missing ages with zero, plots distributions, and calculates survival rates by sex, passenger class, and derived age group.

## Results
The saved notebook reports survival rates of 72.75% for female passengers and 19.10% for male passengers. It reports 61.92% for first class, 42.96% for second class, and 25.53% for third class. Age-group results should be treated cautiously because missing ages were set to zero and then counted as babies.

## Tools
Python, pandas, Matplotlib, Jupyter Notebook.

## Files and run instructions
- [Notebook](Pandas_Titanic_Project.ipynb)
- [Original dataset](titanic.xls)
- [Cleaned export](Titanic_Cleand.xls)

Open the notebook in Jupyter and update its Windows-only input path to `titanic.xls`. The cleaned export is tab-separated text despite its `.xls` extension; re-export it with a matching file type before use.
