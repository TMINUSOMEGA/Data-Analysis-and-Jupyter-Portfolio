# Data Analysis and Jupyter Portfolio

A collection of Jupyter notebooks documenting my learning and practice in Python-based data analysis, visualization, and introductory machine learning.

## Repository contents

- **[WorkbenchMLJupyter](WorkbenchMLJupyter/)** — 52 selected notebooks organized into learning-topic and project folders, plus the permitted supporting Hotel Booking dataset.
- **[WorkbenchMLJupyter README](WorkbenchMLJupyter/README.md)** — notebook guide, completion notes, dataset provenance, exclusions, and dependency information.
- **[requirements.txt](requirements.txt)** — core Python packages used by the notebooks.

## Topics explored

- NumPy arrays and numerical operations
- pandas Series, DataFrames, filtering, cleaning, grouping, and combining data
- Data visualization with Matplotlib and Seaborn
- Exploratory data analysis
- Classification and regression practice
- Model experimentation and evaluation
- Working with tabular datasets in Jupyter

## Getting started

Create and activate a Python virtual environment, then install the listed dependencies:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

Some notebooks require datasets that are not included. Review the workbench README for dataset sources, licensing notes, and the expected file paths before running those notebooks.

## Important notes

This is a learning archive, not a collection of uniformly finished projects. Notebooks have different completion statuses; some contain unfinished cells or saved error outputs, and they have not all been rerun in a clean environment. Saved outputs should not be interpreted as freshly verified results.

Only eligible notebooks and supporting data are included. Datasets with unclear redistribution rights, trainer-only materials, checkpoints, virtual environments, and temporary/generated files are excluded. The Hotel Booking dataset copy has had contact-like columns removed; see the workbench README for its source and attribution.

## Documentation

- [Jupyter](https://jupyter.org/documentation)
- [NumPy](https://numpy.org/doc/)
- [pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [scikit-learn](https://scikit-learn.org/stable/)
