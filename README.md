# AI & ML Workshop

Hands-on work by **Anubha Pandit** — third-year BTech Information Technology student at UCET, Hazaribagh — from a 5-day short-term training programme on Artificial Intelligence and Machine Learning.

## What is in this repository

### Car price analysis — `car-price-analysis.ipynb`
A complete beginner machine-learning workflow in Python (Pandas, NumPy, Matplotlib, Seaborn, scikit-learn) on the car price dataset in `data/car_price.csv` (153 cars, 25 features):

- Loading and exploring data with Pandas (`head`, `info`, `describe`)
- Separating categorical and numerical columns
- Handling missing values: dropping, mean/mode imputation, forward fill
- Descriptive statistics: skewness and kurtosis
- Feature scaling: Min-Max normalization and StandardScaler standardization
- Outlier detection with box plots and the IQR method; treatment by trimming and winsorization (clipping)
- Categorical encoding: one-hot encoding and label encoding
- Train–test split and a first predictive model: **Linear Regression** to predict car price
- Model evaluation with R² score and RMSE

### HR employee attrition — `hr-attrition-analysis.ipynb`
Data manipulation and exploration of the HR employee attrition dataset in `data/hr-employee-attrition.csv` (2,940 records, 35 columns):

- Selecting categorical/numerical columns, rows and columns with `iloc`
- `value_counts` and `groupby` analysis by attrition, department and job role
- Filtering (e.g. Sales employees who left, overtime with high income)
- Missing-value checks and imputation, duplicate detection and removal
- Skewness and kurtosis, outlier detection (box plots, IQR) and treatment (trimming, winsorization)
- Min-Max normalization and standardization, one-hot and label encoding
- Visualisation and correlation heatmap

### Data visualisation — `data-visualisation.ipynb`
Day 3 of the workshop, visualising the car price dataset with Matplotlib and Seaborn:

- Histograms with KDE for every numerical variable, with skewness and kurtosis
- Box plots, count plots with labels, pie charts and scatter plots (car length vs price)
- Comparing price by fuel type with hue
- Correlation matrix and annotated heatmaps; finding highly correlated features (> 0.85)

### Datasets — `data/`
- `car_price.csv` — car specifications and price, used in the car price notebook
- `hr-employee-attrition.csv` — HR employee attrition dataset, used in the attrition notebook

## Tools used
Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

## About me
Aspiring AI/ML engineer learning AI/ML in Python and DSA in C++.
Portfolio: https://anubha-pandit.github.io/ · Live project: [AttendWise](https://anubha-pandit.github.io/attendance-tracker/)
