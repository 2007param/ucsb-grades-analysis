# UCSB Course Grade Analysis

A Python notebook on how average section GPA at UC Santa Barbara varies by quarter, department and class size.

Notebook: [`UCSB_Grades.ipynb`](UCSB_Grades.ipynb)

## What it does
- Filters to 50,166 undergraduate course sections (no summer, 10+ letter-graded students, no in-progress grades)
- Compares quarters with a bootstrap and permutation tests, before and after adjusting for course
- Ranks departments with 200+ sections
- Looks at class size and GPA, overall and within the same course

## Main results
- The mean section GPA was about 3.33
- Fall was about 0.03 below Spring; after adjusting for course the gap was about 0.003 with no strong evidence of a difference
- Class size and GPA had a correlation of about -0.38 overall, but about 0.04 within courses

## Data
[Daily Nexus grades data](https://github.com/dailynexusdata/grades-data). The first cell clones it, so the notebook runs as is.

## Tools
Python, babypandas, NumPy, Matplotlib, Google Colab

## Limitations
Section averages, not individual grades. Sections are weighted equally. Results are for UCSB only and do not show causation.
