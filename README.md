# Movies Dataset — Cleaning, Exploration & Analysis

Python (NumPy & Pandas) assignment by **Akber Laasi**: cleaning, exploration and analysis of a Bollywood movies dataset (2001–2019, 1,629 movies, 18 columns).

## Files
| File | Description |
|---|---|
| `Movies_Dataset_Assignment_Akber_Laasi.ipynb` | Complete assignment notebook with outputs |
| `movies.csv` | Original dataset |
| `movies_cleaned.csv` | Cleaned dataset produced by the notebook (1,614 movies, 13 columns) |

## How commands are marked
Every code cell starts with one of these tags:
- `# [Part 1: Taught in class]`: commands taught in Class 12, 13 or 14
- `# [Part 2: Not taught yet]`: new commands this dataset needs (`replace`, `str.contains`, `str.split` + `explode`, `to_csv`)

## What the notebook covers
**Part 1: Commands taught in class**
1. Import libraries & load the dataset
2. Exploration: shape, size, info, describe, null values, duplicates, unique, value counts
3. Fetching rows & columns with `[]` and `iloc`
4. Data cleaning: drop & rename columns, drop duplicates, fix runtime, fill missing values, remove unrated movies
5. Data filtration with masks, `&`, `|`, `~` and `isin`
6. Sort values
7. Group by & statistics (mean, median, mode, std, var, max, min, sum)

**Part 2: Commands not taught yet but needed**
- Search inside genres and actors (`str.contains`)
- Count each genre separately (`str.split` + `explode`)
- Save the cleaned dataset (`to_csv`)

## Tools
Python, Pandas, NumPy, Jupyter Notebook

## How to run
```bash
pip install pandas numpy jupyter
jupyter notebook Movies_Dataset_Assignment_Akber_Laasi.ipynb
```
