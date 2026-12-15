# Titanic Survival Baseline

Source notebook: WorkbenchMLJupyter/Titanic/TitanicT.ipynb. A classification notebook that explores passenger age, fare, and survival, then trains a logistic-regression baseline on an 80/20 random split.

## Method

The notebook drops passenger ID, name, ticket, and cabin columns; fills missing ages with the median and missing embarkation values with S; encodes text columns; and fits logistic regression after the split. It reports a confusion matrix, classification report, and an age-versus-fare plot.

## Saved notebook results

The saved classification report records 0.81 accuracy over 179 test rows. For the survived class, precision is 0.79, recall is 0.74, and F1 is 0.76. The confusion matrix is [[90, 15], [19, 55]]. These are preserved notebook outputs, not results from a new run.

This is a simple baseline. The original notebook encodes and imputes the full dataset before splitting, which can leak information from held-out rows. A stronger version would fit preprocessing only on training folds using a scikit-learn pipeline and use stratified validation.

## Data

Download the training file from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic) and place it at data/train.csv. The dataset is not included; review Kaggle's current competition rules and data terms before use.

## Libraries

- pandas for tabular data
- seaborn and matplotlib for visualization
- scikit-learn for preprocessing, splitting, logistic regression, and evaluation

Install dependencies from the portfolio root:

    python -m pip install -r requirements.txt

## Official documentation

- [pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [scikit-learn train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
- [scikit-learn LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
