# Titanic Exploratory Data Analysis (EDA) — Project 01

Exploratory Data Analysis on the classic Titanic passenger dataset using Python, Pandas, Matplotlib, and Seaborn.

## Research Questions
1. **Sex & Survival:** Did female passengers survive at a higher rate than male passengers?
2. **Ticket Class & Survival:** Did passenger ticket class (`pclass`) relate to survival rate?
3. **Age & Survival:** How were passenger age bands (Child, Teen, Adult, Middle-aged, Senior) associated with survival rates?

## Notebook Workflow
- Load and inspect dataset (`shape`, `head()`, `info()`, `describe()`, column definitions)
- Identify missing values (`isna().sum()`)
- Handle missing values with documented reasoning:
  - `age`: imputed with group median by `(pclass, sex)`
  - `deck`: dropped due to high missingness
  - `embarked` / `embark_town`: imputed with mode
- Check duplicates and standardize categorical data types
- Compute survival rates with `groupby` across `sex`, `pclass`, `age_band` (`pd.cut`), and a `pclass` × `sex` pivot table
- Visualize survival patterns with bar charts and a heatmap

## Files
- `Titanic_EDA_Project_01.ipynb` — Main Jupyter notebook
- `requirements.txt` — Python dependencies

## How to Run
### Option A: Google Colab (Recommended)
Open `Titanic_EDA_Project_01.ipynb` in [Google Colab](https://colab.research.google.com/) and select **Runtime -> Run all**, then fill in the verified numbers in Section 8 (**Final Summary**).

### Option B: Local Jupyter
```bash
python -m venv .venv
# Activate .venv, then:
pip install -r requirements.txt
jupyter notebook Titanic_EDA_Project_01.ipynb
```
