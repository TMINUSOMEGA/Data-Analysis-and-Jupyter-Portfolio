# Electric Vehicle Purchase Baseline

Source notebook: WorkbenchMLJupyter/TrainCarCalories/ElectroCar.ipynb. A notebook exploring a synthetic Kaggle competition dataset and fitting a simple logistic-regression classifier to predict whether a customer will buy an electric vehicle.

## Objective and method

The notebook inspects the columns and target balance, encodes categorical features with LabelEncoder, makes a random 80/20 train/test split with seed 42, fits LogisticRegression, and reports a confusion matrix and classification report.

## Saved notebook results

The saved run reports 0.83 accuracy on 133,733 held-out rows. For the positive Yes class, precision is 0.49, recall is 0.32, and F1 is 0.39. The fit also contains an lbfgs convergence warning at the default iteration limit. These are values recorded in the notebook output; the notebook was not rerun for this portfolio.

Accuracy alone hides the low positive-class recall. The warning and class imbalance are limitations of this baseline, not a claim of competition-level performance.

## Data

Download the competition data from [Kaggle Playground Series S6E9](https://www.kaggle.com/competitions/playground-series-s6e9). Place the training file at data/train.csv. The dataset is not included. Follow Kaggle's current competition rules and data terms.

## Libraries

- pandas for tabular data
- seaborn and matplotlib for visualization
- scikit-learn for splitting, logistic regression, and evaluation

Install dependencies from the portfolio root:

    python -m pip install -r requirements.txt

Then open the notebook from this folder with Jupyter. Saved results may differ from a fresh run if data or library versions change.

## Official documentation

- [pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [scikit-learn LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
