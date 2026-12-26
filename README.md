# Iris Exploratory Data Analysis

## Project objective
Explore the Iris flower dataset, check data quality, summarize measurements, and visualize patterns across species.

## Dataset source
UCI Machine Learning Repository, Iris dataset  
https://archive.ics.uci.edu/dataset/53/iris

The dataset contains sepal and petal measurements for three Iris species.

## Tools used
- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- fg-data-profiling

## Method
1. Loaded the Iris dataset into a pandas DataFrame.
2. Checked column types, summary statistics, missing values, and duplicate rows.
3. Removed duplicate and missing rows to create the cleaned dataset.
4. Compared measurements by species.
5. Created scatter and correlation charts.
6. Generated an HTML profiling report.

## Key insights
- Petal length and petal width are strongly related.
- Setosa flowers have shorter petals than the other species.
- Virginica flowers generally have longer and wider petals.
- Versicolor measurements usually fall between Setosa and Virginica.
- The notebook checks the data for missing values and duplicate rows.
- The charts help show differences in flower measurements by species.

## Project files
- `eda_analysis.ipynb` — analysis notebook
- `iris_eda_report.html` — automated profiling report

## Run the project
Install the packages:

```powershell
python -m pip install pandas numpy matplotlib seaborn jupyter fg-data-profiling
## Charts

### Petal measurements by species
![Petal length and width by species](iris_scatter.png)

### Correlation between measurements
![Correlation chart](iris_correlation.png)
