# Polynomial Regression — Position Salaries

## Objective
A company wants to estimate the salary of employees based on their position level. Since the relationship between position level and salary is non-linear, this project develops a **Polynomial Regression** model (degree = 3) to predict employee salaries from position level.

## Dataset Link
[Position Salaries Dataset — Kaggle](https://www.kaggle.com/datasets/akram24/position-salaries)

> The dataset is **not included** in this repository. Download it from the Kaggle link above and place `Position_Salaries.csv` in the project root before running the notebook.

## Libraries Used
- `pandas` — data loading and manipulation
- `numpy` — numerical operations
- `matplotlib` — visualization
- `scikit-learn` — `PolynomialFeatures`, `LinearRegression`, `train_test_split`, evaluation metrics (`mean_absolute_error`, `mean_squared_error`, `r2_score`)

## Methodology
1. **Data Understanding** — Loaded the dataset, inspected the first five records, identified `Level` as the input feature and `Salary` as the target variable, and reviewed dataset info/summary statistics.
2. **Data Preprocessing** — Checked for missing values (none found), selected `Level` (X) and `Salary` (y), and split the data 80/20 into training and testing sets.
3. **Model Development** — Transformed `Level` into polynomial features of degree 3 using `PolynomialFeatures`, trained a `LinearRegression` model on the transformed features, and generated predictions on the test set.
4. **Model Evaluation** — Evaluated predictions using MAE, MSE, and R² Score, and visualized the results with a scatter plot of the original data overlaid with the fitted polynomial regression curve.

## Results
| Metric | Value |
|---|---|
| MAE | ≈ 70,635 |
| MSE | ≈ 6.26 × 10⁹ |
| R² Score | ≈ 0.876 |

*(Exact values may vary slightly depending on the train/test split random state.)*

**Observations:**
- The degree-3 polynomial curve fits the sharp upward curve in salary at senior position levels far better than a straight line would.
- With only 10 data points and an 80/20 split (2 test points), the evaluation metrics are illustrative of the workflow rather than a statistically robust measure of generalization.
- The model should not be used to extrapolate salaries for levels outside the 1–10 range, since polynomial curves can behave unpredictably outside their training domain.

## Conclusion
This project showed that a **Polynomial Regression model (degree = 3)** captures the relationship between position level and salary far better than a simple straight line, since real salary growth accelerates sharply at senior levels rather than increasing at a constant rate. The key finding is that salary rises non-linearly with level, and the cubic curve closely follows this pattern.

The core difference between **Linear Regression** and **Polynomial Regression** is that linear regression fits a single straight line and assumes a constant rate of change, while polynomial regression fits a curved line by adding higher-degree terms of the same feature, allowing it to model curvature and acceleration in the data.

One clear advantage of Polynomial Regression for this dataset is its ability to model the steep, accelerating jump in salary at senior levels (Partner → C-level → CEO) — something a linear model would systematically underestimate.

## Repository Contents
- `Assignment-3.ipynb` — full notebook with code, outputs, and plots
- `README.md` — this file
