# GDP per Capita and CO₂ Emissions Prediction Using Regression Analysis

## 1. Project Overview

This project focuses on analysing the relationship between GDP per capita and CO₂ emissions per capita using regression analysis. The main objective is to use GDP per capita as the independent variable to predict CO₂ emissions per capita as the dependent variable.

The project uses three regression techniques: Linear Regression (Degree 1), Polynomial Regression (Degree 2), and Polynomial Regression (Degree 3). Their performance is evaluated and compared using different evaluation metrics.

## 2. Dataset Description

The dataset used in this project is `gdp_data.csv`.

- **Total observations:** 60
- **Input feature:** GDP per capita (`gdp`)
- **Target variable:** CO₂ emissions per capita (`co2`)

The dataset contains GDP per capita and CO₂ emissions per capita values for different countries.

## 3. Project Objectives

The main objectives are:

- Explore and understand the dataset.
- Identify GDP per capita as the input feature.
- Use CO₂ emissions per capita as the target variable.
- Develop a Linear Regression model.
- Develop Polynomial Regression models of degrees 2 and 3.
- Evaluate and compare the performance of all three models.
- Visualise the regression fits and evaluation metrics.
- Identify the most suitable regression model based on its performance.

## 4. Regression Models

Three regression models are implemented:

### Linear Regression (Degree 1)

Linear Regression is used as the baseline model. It assumes a linear relationship between GDP per capita and CO₂ emissions per capita.

### Polynomial Regression (Degree 2)

Polynomial Regression of degree 2 is used to capture a possible curved relationship between the input and target variables.

### Polynomial Regression (Degree 3)

Polynomial Regression of degree 3 provides additional flexibility to model more complex patterns in the dataset.

## 5. Model Evaluation Metrics

The models are evaluated using the following metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **MSE (Mean Squared Error):** Measures the average squared prediction error.
- **RMSE (Root Mean Squared Error):** Measures the square root of the average squared error.
- **R² Score:** Indicates how well the model explains the variation in the target variable.

These metrics help compare the prediction performance of the three regression models.

## 6. Task 4 – Data Visualisation

Task 4 focuses on producing visualisations to explore the data, illustrate evaluation metrics, and compare regression fits.

The following visualisations are included:

1. **Scatter Plot:** Shows the distribution of GDP per capita against CO₂ emissions per capita.
2. **Regression Fit Plot:** Compares the Linear Regression, Polynomial Regression Degree 2, and Polynomial Regression Degree 3 fitted curves.
3. **Evaluation Metrics Visualisation:** Presents the model performance using MAE, MSE, RMSE, and R².
4. **Combined Visualisation:** Brings the regression fits and model evaluation results together for easier comparison.

These plots help understand the dataset and compare the behaviour and performance of the regression models.

## 7. Project Workflow

1. Import the required Python libraries.
2. Load the `gdp_data.csv` dataset.
3. Explore and inspect the dataset.
4. Identify the input feature and target variable.
5. Visualise the data using a scatter plot.
6. Split the data into training and testing sets.
7. Train the Linear Regression model.
8. Train Polynomial Regression models of degrees 2 and 3.
9. Generate predictions using the trained models.
10. Calculate MAE, MSE, RMSE, and R² scores.
11. Create visualisations for regression fits and evaluation metrics.
12. Compare the models and select the most suitable model.

## 8. Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 9. Project Files

- `gdp_data.csv` – Dataset used for the analysis.
- `GDP_Regression_Project.ipynb` – Jupyter Notebook containing the complete implementation, analysis, model evaluation, and Task 4 visualisations.
- `README.md` – Documentation describing the project.

## 10. Conclusion

This project demonstrates how regression techniques can be used to predict CO₂ emissions per capita using GDP per capita. Three regression models are developed and evaluated using standard performance metrics. The visualisations provide a comparison of the regression fits and model performance.

The project helps demonstrate the application of Linear Regression and Polynomial Regression in a practical Data Science task.

## 11. How to Run the Project

1. Download or clone the project files.
2. Ensure that Python and Jupyter Notebook are installed.
3. Keep `gdp_data.csv` in the same folder as the Jupyter Notebook.
4. Open `GDP_Regression_Project.ipynb` using Jupyter Notebook.
5. Run the notebook cells in order to reproduce the analysis and visualisations.
