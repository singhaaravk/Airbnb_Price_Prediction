# Airbnb Price Prediction using MLflow and AWS S3

## Project Overview
This project predicts Airbnb listing prices using machine learning.
The dataset contains Airbnb listings from New York City (2019).

AWS S3 is used to store and retrieve the dataset. Google Colab is
used for data processing and model training. MLflow is used to
track experiments and register the best model.

## Technologies Used
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- AWS S3 and Boto3
- MLflow
- Google Colab
- GitHub

## Dataset
- Original records: 48,895
- Original columns: 16
- Records after cleaning: 45,527
- Target variable: price (USD)
- Final price range: $10 to $300 USD

## Data Preprocessing
- Removed duplicate records.
- Handled missing values.
- Removed invalid prices.
- Applied IQR-based outlier filtering.
- Selected relevant features.
- Encoded categorical variables.
- Scaled numerical variables.
- Split data into training and testing sets.

## Machine Learning Models
1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

## Model Results

| Model | MAE | RMSE | R2 Score |
|---|---:|---:|---:|
| Random Forest | 30.84 | 42.76 | 0.5841 |
| Gradient Boosting | 31.84 | 43.58 | 0.5679 |
| Linear Regression | 33.33 | 45.36 | 0.5321 |

Random Forest achieved the best results, with an MAE of approximately
$30.84 and an R2 score of 0.5841.

## MLflow Tracking
MLflow tracked model parameters, evaluation metrics, experiment runs,
and model artifacts.

The best model was registered as:
`Airbnb_Best_Price_Prediction`

The final Random Forest model is Version 3.

## Project Structure
- notebooks/: Main Google Colab notebook
- results/: Model comparison and feature importance charts
- screenshots/: Project and MLflow screenshots
- src/: Supporting source files
- requirements.txt: Python dependencies
- README.md: Project documentation

## How to Run
1. Open the notebook in Google Colab.
2. Install dependencies from requirements.txt.
3. Configure AWS credentials securely using Google Colab Secrets.
4. Run the notebook cells in order.
5. Retrieve the dataset from AWS S3.
6. Train and compare the machine learning models.
7. Review the results and MLflow experiment tracking.

Never upload AWS access keys or secret keys to GitHub.

## Conclusion
This project demonstrates an end-to-end machine learning workflow
using cloud storage, data preprocessing, regression models,
experiment tracking, and model registration.
