# Function and Power Transformations

These notebooks demonstrate different data transformation techniques used to make feature distributions closer to a normal distribution and analyze their impact on different machine learning models.

## Notebook 1: Function Transformation
This notebook covers the following function-based transformations:

- Log Transformation
- Square Transformation
- Square Root Transformation
- Reciprocal Transformation

## Notebook 2: Power Transformation
This notebook covers the following power transformations:

- Box-Cox Transformation
- Yeo-Johnson Transformation

## Observations

- Function and power transformations help reduce skewness and make feature distributions more Gaussian-like.
- These transformations significantly improve the performance of **linear models** such as Linear Regression and Logistic Regression.
- **Tree-based models** (e.g., Decision Tree) are generally less affected because they do not assume any specific data distribution.
- Although slight changes in Decision Tree performance may occur due to changes in split thresholds, the overall impact is minimal compared to linear models.
- Among the power transformations, **Yeo-Johnson** consistently performed better than **Box-Cox** in this analysis because it can handle both positive and negative values and provided better overall model performance.

## Conclusion

- Use **function or power transformations** when working with skewed numerical features, especially for **linear models**.
- For **tree-based models**, these transformations are usually optional, as they provide little to no improvement in predictive performance.
- **Yeo-Johnson** is generally the preferred power transformation due to its flexibility and better overall performance.