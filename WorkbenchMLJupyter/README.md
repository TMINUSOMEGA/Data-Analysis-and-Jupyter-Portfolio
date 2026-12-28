# WorkbenchMLJupyter: Exercises and Data Science Notebooks

This folder preserves eligible notebooks from the original `WorkbenchMLJupyter` workbench, with descriptive filenames and the original learning-folder organization. It complements the curated EV Purchase and Titanic Survival Baseline projects in the repository root; those existing projects remain unchanged.

The notebooks are coursework, practice, and challenge attempts. They are not presented as original course material or as uniformly finished projects. Completion varies, and the notebooks have not been rerun as part of this preparation.

## Featured Project: Fandango Movie Ratings Analysis

[**01 — Fandango Movie Ratings Analysis**](01-Fandango-Movie-Ratings-Analysis/)

An exploratory data analysis project investigating how Fandango's displayed movie star ratings compare with its underlying ratings and ratings from other review platforms. Inspired by FiveThirtyEight's analysis of online movie ratings, the notebook uses Python to explore historical movie-rating data.

**Main questions explored**
- How do Fandango's displayed star ratings compare with its underlying ratings?
- How closely are displayed ratings related to the number of user votes?
- How do critic and audience ratings differ?
- How do Fandango ratings compare with Rotten Tomatoes, Metacritic, and IMDb?

**Workflow and techniques**
- Inspect and summarize movie-rating datasets with Pandas.
- Compare displayed and underlying ratings, including rating differences.
- Explore vote counts and rating distributions.
- Compare critic and audience ratings across platforms.
- Use Matplotlib and Seaborn visualizations, including scatter plots, distribution plots, KDE plots, heatmaps, and clustermaps.

**A few recorded observations**
- The Fandango dataset contains 504 movies.
- The average displayed rating was approximately 3.56, compared with an average underlying rating of approximately 3.38.
- Displayed and underlying ratings had a correlation of approximately 0.995.
- After excluding movies with zero votes for a relevant comparison, 435 movies remained.

These are findings from the historical datasets used in the exercise, not statements about current rating-platform behavior. The notebook requires the `all_sites_scores.csv` input file, which is not included in this repository copy because its redistribution terms have not been verified. See the [project README](01-Fandango-Movie-Ratings-Analysis/README.md) for the dataset source, setup note, detailed methodology, and findings.

## Folder guide

- `01-Fandango-Movie-Ratings-Analysis/` — documented movie-ratings EDA project comparing Fandango's displayed and underlying ratings with other review platforms.
- `02-Numpy/` — arrays, indexing, operations, and exercises.
- `03-Pandas/` — Series and DataFrames, filtering, missing values, grouping, combining, text/time methods, file I/O, pivot tables, and project exercises.
- `04-Matplotlib/` — figures, subplots, styling, plotting exercises, and additional commands.
- `05-Seaborn/` — scatter/distribution/categorical/comparison plots, grids, matrix plots, and an exercise.
- `06-Capstone-Project/` — a course capstone notebook about movie-rating comparisons. The Fandango analysis is a learning exercise here. A documented project copy is also available in [`01-Fandango-Movie-Ratings-Analysis/`](01-Fandango-Movie-Ratings-Analysis/README.md).
- `BClassification of Smoking count/`, `Binary Classification with a Bank Churn Dataset/`, `Diabetes prediction/`, `Predicting Fraud/`, `Titanic/`, `TitanicCrashandAdvancedRegression/`, and `TrainCarCalories/` — classification, regression, and data-analysis attempts. These folders contain a mix of notebook-only work and projects that need their original datasets to run.
- `Overall work just/` — a short NumPy matrix-padding example retained as a small work-in-progress fragment.

## Completion and saved outputs

There are 52 unique included notebooks, plus the copied Fandango notebook in `01-Fandango-Movie-Ratings-Analysis/`. That copy duplicates `06-Capstone-Project/fandango_ratings_capstone_exercise.ipynb` and is present to preserve the separate project folder. Some are mostly complete practice lessons; others are partial or have unrun cells. Examples of notably unfinished work include `06-Capstone-Project/fandango_ratings_capstone_exercise.ipynb` (71 of 87 code cells unrun), `03-Pandas/hotel_booking_data_analysis_exercise.ipynb` (19 of 39 unrun), `03-Pandas/pandas_practice_notebook.ipynb` (all 42 code cells unrun), `Diabetes prediction/diabetes_knn_prediction.ipynb` (34 of 34 unrun), and the two KNN notebooks in `TitanicCrashandAdvancedRegression/` (27 and 29 code cells unrun).

Saved error outputs remain in `02-Numpy/numpy_learning_notes.ipynb` (1), `03-Pandas/pandas_combining_dataframes.ipynb` (1), `03-Pandas/pandas_practice_notebook.ipynb` (2), and `TrainCarCalories/abalone_age_regression_grid_search.ipynb` (3). They are retained as part of the learning record, not evidence that the notebooks work.

`Titanic/titanic_survival_analysis.ipynb`, `Titanic/titanic_survival_model_exercise.ipynb`, and `TitanicCrashandAdvancedRegression/titanic_knn_survival_prediction.ipynb` cover overlapping Titanic material but are distinct notebooks and approaches. The Fandango notebook is the one exact duplicate across these two folders. The other included notebooks are not exact duplicates. Checkpoint copies are excluded. Outputs containing contact-like email data were cleared from three cells of `03-Pandas/hotel_booking_data_analysis_exercise.ipynb`; local user-specific file paths were changed to relative workbench paths in copied notebooks. Three occurrences of an unverified Google Drive data link were removed from `03-Pandas/pandas_homework_exercises.ipynb`; its data source needs manual verification.

## Datasets and redistribution

Only one supporting dataset is included: `03-Pandas/hotel_booking_data.csv`. Its source is the Hotel Booking Demand dataset by Nuno Antonio, Ana de Almeida, and Luis Nunes, published in *Data in Brief* 22 (2019), [DOI 10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126). The article states that customer-identification data were removed and that the data are supplied with the article; the article is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The local workbench copy added four contact-like columns (`name`, `email`, `phone-number`, and `credit_card`). Those four columns were removed from this portfolio copy; the remaining booking data are real, de-identified records. The source CSV was not changed.

Other bundled data were not copied because their specific source, license, or redistribution terms could not be established from the workbench. This includes course and Seaborn examples (see the [Seaborn data repository](https://github.com/mwaskom/seaborn-data)), Fandango rating files (the notebook points to the [FiveThirtyEight data repository](https://github.com/fivethirtyeight/data)), and local train/test/submission files that appear to come from Kaggle-style challenges. Competition files must be reacquired from the relevant competition page and used according to its rules. The notebooks identify the [Titanic](https://www.kaggle.com/competitions/titanic/data), [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data), and [Diabetes Prediction Challenge](https://www.kaggle.com/competitions/playground-series-s5e12/data) pages. For the smoking-count, bank-churn, fraud, and car/calorie files, the exact source competition is not recorded and needs manual review. Kaggle requires participants to accept each competition's rules before downloading data or submitting; those competition-specific rules must be checked before reuse.

### Dataset and support files withheld

- `02-Numpy/axis_logic.png`, `numpy_indexing.png`: diagrams/plot assets with no source or license note.
- `03-Pandas/`: `example.csv`, `movie_scores.csv`, `mpg.csv`, `newfile.csv`, `new_file.csv`, `RetailSales_BeerWineLiquor.csv`, `Sales_Funnel_CRM.csv`, `tips.csv`; `example.xlsx`, `my_excel_file.xlsx`, `new_workbook.xlsx`; `sample_table.html`, `simple.html`; and `reshaping_pivot.png`. Tiny I/O files, workbooks, HTML, and plot images are generated exercise artifacts; the other datasets lack a clear per-file redistribution record. The `hotel_booking_data.csv` exception is described above.
- `04-Matplotlib/`: `example.png`, `figure.png`, `myfirstplot.png`, `new_figure.png`, `new_subplots.png`, `subplots.png`, and `test.png`; generated plot outputs.
- `05-Seaborn/`: `application_record.csv`, `country_table.csv`, `diamonds.csv`, `dm_office_sales.csv`, and `StudentsPerformance.csv`; source/license status is not established for these copies. `catplot_solution.png`, `DistPlot_solution.png`, `heatmap_solution.png`, `example_scatter.jpg`, `my_plot.jpg`, and `task_one.jpg` are generated or course-provided image assets with no redistribution record.
- `06-Capstone-Project/`: `all_sites_scores.csv` and `fandango_scrape.csv`; omitted because this is the already-published Fandango learning project and the files have no per-file license documentation here.
- `BClassification of Smoking count/` and `Binary Classification with a Bank Churn Dataset/`: each folder's `train.csv`, `test.csv`, `sample_submission.csv`, and `submission.csv`; exact source/competition rules are not recorded alongside the local copies.
- `csv/`: `calories.csv`, `car_price.csv`, `electrocar.csv`, `mouse_viral_study.csv`, `titanic.csv`, `train1.csv`, `train2.csv`, and `Predicting Fraud/{sample_submission.csv,test.csv,train.csv}`; the source/license record is incomplete. `jupyter-notebook.txt` is a temporary note.
- `DATA/`: `Advertising.csv`, `airline_tweets.csv`, `AMES_Final_DF.csv`, `Ames_Housing_Data.csv`, `Ames_NO_Missing_Data.csv`, `Ames_outliers_removed.csv`, `bank-full.csv`, `cancer_tumor_data_features.csv`, `cement_slump.csv`, `census_income_data.csv`, `CIA_Country_Facts.csv`, `cluster_blobs.csv`, `cluster_circles.csv`, `cluster_moons.csv`, `cluster_mpg.csv`, `cluster_two_blobs_outliers.csv`, `cluster_two_blobs.csv`, `country_iso_codes.csv`, `credit_default_risk.csv`, `data_banknote_authentication.csv`, `data-dictionary.csv`, `digits.csv`, `example.csv`, `gene_expression.csv`, `hearing_test.csv`, `heart.csv`, `iris.csv`, `mouse_viral_study.csv`, `movie_scores.csv`, `moviereviews.csv`, `mpg.csv`, `mushrooms.csv`, `pattern_test_results.csv`, `penguins_lter.csv`, `penguins_size.csv`, `players_20.csv`, `RetailSales_BeerWineLiquor.csv`, `rock_density_xray.csv`, `sex_height_weight.csv`, `sonar.all-data.csv`, `Telco-Customer-Churn.csv`, `tips.csv`, `voting_data_eng.csv`, `wholesome_customers_data.csv`, `wine_fraud.csv`, `winequality-red.csv`, and `winequality-white.csv`. The associated `palm_trees.jpg` and `Ames_Housing_Feature_Description.txt` are also withheld. Their per-file provenance/redistribution rights were not established.
- `TrainCarCalories/`: `car_price.csv` and `train.csv`; data provenance and redistribution terms are not recorded.

Generated plot files, `.DS_Store`, `.pyc`, temporary lists, checkpoint notebooks, and data files without confirmed redistribution rights are omitted. The explicit `AI/`, `Trainer Work/`, `Books/`, and `venv/` folders are excluded as requested.

## Dependencies

Core package dependencies used by the notebooks are listed in [`requirements.txt`](requirements.txt). Some notebooks also assume a Kaggle or Google Colab environment, a database connection, or local competition data; those resources are not included. The root requirements file for the existing baseline projects remains unchanged.

## Documentation

- [NumPy documentation](https://numpy.org/doc/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [Seaborn documentation](https://seaborn.pydata.org/)
- [SciPy documentation](https://docs.scipy.org/doc/scipy/)
- [scikit-learn documentation](https://scikit-learn.org/stable/)
