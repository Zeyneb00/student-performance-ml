# Student Performance Prediction

This project applies supervised machine learning techniques to predict student performance using both numerical and categorical features.

## Models Used
- Linear Regression
- Ridge Regression
- Random Forest Regressor

## Preprocessing
- Numerical features scaled using StandardScaler
- Categorical features encoded using OneHotEncoder
- ColumnTransformer used to apply transformations correctly

## Results
| Model | R² Score |
|------|----------|
| Linear Regression | ~0.72 |
| Ridge Regression | ~0.73 |
| Random Forest | ~0.80 |

Random Forest achieved the best performance, indicating non-linear relationships in the data.

## Tools
- Python
- scikit-learn
- pandas
- numpy
