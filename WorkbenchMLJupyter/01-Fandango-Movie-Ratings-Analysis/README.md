# 🎬 Fandango Movie Ratings Analysis

## 📌 Project Overview

This project explores movie ratings from Fandango and investigates how its displayed star ratings compare with its underlying ratings and ratings from other movie review platforms.

The analysis is inspired by FiveThirtyEight's investigation into online movie ratings, particularly the differences between Fandango's displayed ratings and other sources.

## 🎯 Objectives

- Explore and understand the Fandango movie ratings dataset.
- Investigate the relationship between movie ratings and the number of votes.
- Compare displayed star ratings with underlying ratings.
- Examine differences between critics' and users' ratings.
- Compare ratings across multiple movie review platforms.
- Use data visualization to identify patterns and unusual differences.

## 📊 Datasets

The project uses two datasets:

**1. Fandango Movie Ratings**
- `FILM` — Movie title.
- `STARS` — Displayed star rating.
- `RATING` — Underlying rating.
- `VOTES` — Number of user votes.

**2. Movie Ratings Across Platforms**
- Rotten Tomatoes critic ratings.
- Rotten Tomatoes user ratings.
- Metacritic critic and user ratings.
- IMDb ratings.
- User vote counts.

Original dataset source: [FiveThirtyEight Data Repository](https://github.com/fivethirtyeight/data/tree/master/fandango).

### Input file note

The notebook loads `all_sites_scores.csv`. Its copied notebook now expects that file beside the notebook. The CSV is not included because redistribution terms have not been verified for this portfolio. Obtain it from the FiveThirtyEight source above and place it in this folder before running the notebook. Although this README describes `fandango_scrape.csv`, the notebook does not currently load that file.

## 🛠️ Technologies & Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn

## 🔍 Analysis & Methodology

### 1. Data Exploration
- Loaded the datasets using Pandas.
- Examined dataset structure, data types, and descriptive statistics.
- Investigated movie vote counts and rating distributions.

### 2. Fandango Rating Analysis
- Compared displayed star ratings with underlying ratings.
- Examined the relationship between ratings and vote counts.
- Extracted movie release years from movie titles.
- Identified movies with the largest rating differences.
- Filtered out movies with zero votes for relevant comparisons.

### 3. Cross-Platform Rating Comparison
- Compared Rotten Tomatoes critic and user ratings.
- Examined rating disagreements between critics and audiences.
- Investigated Metacritic and IMDb ratings.
- Compared normalized ratings across platforms.

### 4. Data Visualization
Created visualizations using Matplotlib and Seaborn, including:
- Scatter plots.
- Distribution plots.
- KDE plots.
- Count plots.
- Comparison plots.
- Heatmaps and clustermaps.

## 📈 Key Findings

- The Fandango dataset contains 504 movies.
- The average displayed star rating was approximately 3.56, while the average underlying rating was approximately 3.38.
- The correlation between displayed stars and underlying ratings was approximately 0.995.
- After filtering out movies with zero votes, 435 movies remained.
- *Turbo Kid (2015)* had a displayed rating of 5.0 compared with an underlying rating of 4.0.
- Rotten Tomatoes critic and user ratings showed notable disagreements for some movies.
- The analysis also compared ratings across Rotten Tomatoes, Metacritic, IMDb, and Fandango.

## 📁 Project Structure

```text
01-Fandango-Movie-Ratings-Analysis/
│
├── README.md
└── [00-Capstone-Project.ipynb](00-Capstone-Project.ipynb)
```

## 📚 What I Learned

Through this project, I practiced:

- Exploratory Data Analysis (EDA).
- Data cleaning and filtering.
- Working with Pandas DataFrames.
- Statistical analysis and correlation.
- Comparing datasets from different sources.
- Data visualization with Matplotlib and Seaborn.
- Identifying patterns, trends, and outliers.
- Communicating findings through data analysis.

## ⚠️ Notes

This project is an educational data analysis exercise based on historical movie ratings data. The findings describe the datasets used and should not be interpreted as conclusions about current movie rating platforms.

---

**Part of my Data Analysis and Jupyter Portfolio.**
