# Regression Metrics in Machine Learning | Model Evaluation

## 📌 Project Overview

Evaluating a machine learning model is just as important as building and training it. A regression model may generate predictions, but evaluation metrics help us understand how close those predictions are to the actual values.

This project explores the most commonly used **Regression Evaluation Metrics** through mathematical explanations and practical Python implementation.

Using the `cgpa_placement.csv` dataset, the project focuses on understanding prediction errors and evaluating regression model performance using four important metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (Coefficient of Determination)

The main objective is to understand how each metric measures prediction performance and why selecting the appropriate evaluation metric matters in machine learning.

## 🎯 Project Objectives

- Understand the importance of regression evaluation.
- Learn how actual and predicted values are compared.
- Calculate different regression evaluation metrics.
- Understand the mathematical foundation of each metric.
- Analyze prediction errors.
- Compare different metrics and their interpretations.
- Understand the impact of large prediction errors.
- Build a strong foundation for evaluating regression models.

## 📂 Dataset Information

**Dataset:** `cgpa_placement.csv`

The dataset contains information about students' CGPA and corresponding placement packages.

| Variable | Description | Role |
|---|---|---|
| CGPA | Student's academic performance | Input feature |
| Package | Student's placement package | Target variable |

The dataset is used to obtain actual and predicted target values for demonstrating regression evaluation metrics.

**Note:** Dataset size, exact column names, and preprocessing details should be verified from the actual CSV file.

## 🧠 What Are Regression Evaluation Metrics?

Regression evaluation metrics are statistical measurements used to determine how accurately a machine learning model predicts continuous numerical values.

They measure the difference between:

- **Actual Values:** The original target values from the dataset.
- **Predicted Values:** The values estimated by the trained regression model.

The difference between these values is called the prediction error or residual.

\[
e_i = y_i-\hat y_i
\]

Where:

- \(y_i\) = Actual value.
- \(\hat y_i\) = Predicted value.
- \(e_i\) = Prediction error.

A good evaluation process helps identify model weaknesses and determine whether a model is suitable for a particular prediction task.

## 📖 Regression Metrics Covered

### 1. Mean Absolute Error (MAE)

Mean Absolute Error measures the average absolute difference between actual and predicted values.

It calculates the magnitude of prediction errors without considering their direction.

**Mathematical Formula:**

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
\]

**Key Characteristics:**

- Measures average absolute prediction error.
- Easy to understand and interpret.
- Expressed in the same unit as the target variable.
- Less sensitive to large errors than MSE and RMSE.

**Interpretation:**

A lower MAE indicates that the model's predictions are closer to the actual values on average.

### 2. Mean Squared Error (MSE)

Mean Squared Error calculates the average of squared differences between actual and predicted values.

Squaring the errors gives larger prediction mistakes more influence on the final metric.

**Mathematical Formula:**

\[
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

**Key Characteristics:**

- Penalizes larger prediction errors more heavily.
- Always non-negative.
- Expressed in squared target units.
- Useful when large prediction errors are particularly undesirable.

**Interpretation:**

A lower MSE generally indicates better prediction performance. However, its value can increase significantly when the model makes a few large errors.

### 3. Root Mean Squared Error (RMSE)

Root Mean Squared Error is the square root of Mean Squared Error.

It measures prediction error while giving greater weight to larger mistakes.

**Mathematical Formula:**

\[
RMSE = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2}
\]

**Key Characteristics:**

- Penalizes large errors.
- Expressed in the same unit as the target variable.
- Easier to interpret than MSE in terms of the original target scale.
- Useful when larger prediction mistakes should receive additional attention.

**Interpretation:**

A lower RMSE indicates smaller prediction errors overall. Comparing RMSE with MAE can also help understand whether larger errors are influencing model performance.

### 4. R² Score — Coefficient of Determination

R² Score measures how much of the variation in the target variable is explained by the regression model relative to a baseline that predicts the target mean.

**Mathematical Formula:**

\[
R^2 = 1-\frac{SS_{res}}{SS_{tot}}
\]

Where:

- \(SS_{res}\) = Sum of squared residuals.
- \(SS_{tot}\) = Total sum of squares.

**Key Characteristics:**

- Measures the model's explanatory performance.
- A value of 1 represents a perfect fit.
- A value of 0 means the model performs like the mean-prediction baseline.
- Can be negative when the model performs worse than that baseline.

**Interpretation:**

A higher R² generally indicates that the model explains a larger proportion of the variation in the target variable.

Importantly, a high R² does not automatically mean that prediction errors are small or that the model will generalize well to unseen data.

## 📊 Comparison of Regression Metrics

| Metric | What It Measures | Better Direction | Outlier Sensitivity |
|---|---|---|---|
| MAE | Average absolute error | Lower | Lower than MSE/RMSE |
| MSE | Average squared error | Lower | High |
| RMSE | Square root of average squared error | Lower | High |
| R² | Explained variation relative to mean baseline | Generally higher | Can be affected by large errors |

### MAE vs MSE

- MAE treats errors proportionally.
- MSE squares errors, making larger mistakes more influential.

### MSE vs RMSE

- MSE is expressed in squared target units.
- RMSE converts the error back to the original target scale.

### MAE vs RMSE

When RMSE is substantially larger than MAE, it can indicate that some larger prediction errors are affecting the model.

## ⚙️ Project Implementation Workflow

### Step 1: Import Required Libraries

Import the Python libraries needed for dataset handling, numerical operations, visualization, and metric calculation.

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

### Step 2: Load and Explore the Dataset

- Load the `cgpa_placement.csv` dataset.
- Inspect the dataset structure.
- Understand the available variables.
- Examine the actual target values.
- Check for missing or inconsistent observations.

### Step 3: Prepare Actual and Predicted Values

Regression evaluation requires two corresponding sets of values:

- Actual target values.
- Predicted target values generated by a regression model.

Both arrays must represent the same observations and have compatible shapes.

### Step 4: Calculate MAE

Calculate the average absolute difference between actual and predicted values.

This provides an intuitive measurement of average prediction error.

### Step 5: Calculate MSE

Calculate the average squared prediction error.

This helps identify the influence of larger mistakes.

### Step 6: Calculate RMSE

Take the square root of MSE to express the error in the original target units.

### Step 7: Calculate R² Score

Measure how much target variation is explained by the regression model relative to the mean-prediction baseline.

### Step 8: Analyze and Compare Results

Compare the calculated metric values to understand:

- Average prediction error.
- Impact of larger prediction mistakes.
- Overall explanatory performance.
- Strengths and limitations of each evaluation metric.

### Step 9: Visualize Prediction Performance

Use visualizations to understand the relationship between actual and predicted values and examine prediction errors.

Possible visualizations include:

- Actual vs Predicted scatter plot.
- Residual plot.
- Prediction error distribution.

## 🛠️ Libraries and Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Dataset loading and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-Learn | Regression evaluation metrics |

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mani787060/Regression-Metrics.git
```

### 2. Navigate to the Project Directory

```bash
cd Regression-Metrics
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4. Run the Python File

Replace the filename below with the actual uploaded Python filename if it differs.

```bash
python Regression-Metrics.py
```

If the project is maintained as a Jupyter Notebook, open the notebook using Jupyter Notebook or JupyterLab.

## 🔍 Key Observations

The project demonstrates several important ideas:

- No single regression metric explains every aspect of model performance.
- MAE provides an intuitive measurement of average absolute error.
- MSE gives greater importance to larger prediction errors.
- RMSE expresses squared-error-based performance in the original target units.
- R² measures explained variation relative to a baseline.
- Different metrics should be interpreted together when assessing a regression model.

The actual metric values and conclusions depend on the predictions generated by the implementation.

## ⚖️ Advantages of Regression Evaluation Metrics

- Help measure regression model performance.
- Support comparison between different regression models.
- Help identify large prediction errors.
- Provide different perspectives on prediction quality.
- Support model selection and improvement.
- Help communicate model performance in understandable terms.

## ⚠️ Limitations and Considerations

- MAE does not penalize large errors as strongly as MSE or RMSE.
- MSE can be difficult to interpret because it uses squared target units.
- RMSE is sensitive to unusually large prediction errors.
- R² does not directly measure average prediction error.
- R² can be negative on evaluation data.
- Metrics should be calculated on appropriate held-out data when assessing generalization.
- Comparing metrics across datasets with different target scales requires care.

## 🚀 Possible Future Improvements

- Compare multiple regression models using the same evaluation dataset.
- Implement all four metrics manually using NumPy.
- Add residual analysis and error-distribution visualizations.
- Explore Mean Absolute Percentage Error (MAPE), where appropriate.
- Introduce cross-validation for more reliable model evaluation.
- Compare training and testing performance.
- Investigate the effect of outliers on regression metrics.

## 🏁 Conclusion

Regression evaluation metrics are essential for understanding how well a machine learning model predicts continuous numerical values.

This project explores four important metrics — MAE, MSE, RMSE, and R² Score — and explains their mathematical foundations, interpretations, and practical differences.

By understanding these metrics, we can evaluate prediction errors more effectively, compare regression models, and make better decisions when selecting and improving machine learning algorithms.

## 👨‍💻 Author

**Mani Ratan**

B.Tech | Computer Science and Engineering (AI & Data Science)

- GitHub: [mani787060](https://github.com/mani787060)
- LinkedIn: [Mani Ratan](https://linkedin.com/in/mani-ratan-159963289)

---

⭐ If you find this project useful, consider giving the repository a star!
