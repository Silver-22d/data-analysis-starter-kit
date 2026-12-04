# Guide 3: Loading and Inspecting a Dataset

Before analysing anything, load your data and look at it. This guide uses the practice dataset in this repository: `datasets/students_sample.csv` (8 made-up students).

## Python (in Google Colab)

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Silver-22d/data-analysis-starter-kit/main/datasets/students_sample.csv"
df = pd.read_csv(url)

print(df.head())        # first rows
print(df.shape)         # (rows, columns)
df.info()               # column types and non-missing counts
print(df.describe())    # summary statistics
print(df.isna().sum())  # missing values per column
```

## R (in Posit Cloud)

```r
url <- "https://raw.githubusercontent.com/Silver-22d/data-analysis-starter-kit/main/datasets/students_sample.csv"
df <- read.csv(url)

head(df)               # first rows
dim(df)                # rows, columns
str(df)                # column types and a preview
summary(df)            # summary statistics
colSums(is.na(df))     # missing values per column
```

## What you should see

- 8 rows and 4 columns: student_id, age, study_hours_per_week, test_score
- One missing value, in study_hours_per_week (student 6)
- Mean test_score of about 60.9
- Mean study_hours_per_week of about 8.4, calculated from the 7 students who have a value
- In Python, study_hours_per_week appears as decimals (5.0 instead of 5). A column that contains a missing value is stored as decimal numbers.

## Questions to ask when inspecting any dataset

1. How many rows and columns are there?
2. What does each column mean, and what are its units?
3. Are the data types correct (numbers stored as numbers)?
4. Where are values missing?
5. Do any values look impossible or extreme?

## Practice

Which student has the highest test_score? How many hours did they study? Write your answer in a comment on the roadmap Issue.

## Next guide

Guide 4 (planned): Cleaning messy data.
