# Car Sale Prediction

## About the Project

This project uses Machine Learning to predict the amount a customer may spend on purchasing a car based on customer information.

It was developed using Python and regression algorithms.

## Objective

To analyse customer data, identify factors related to car purchase amounts, train regression models, and predict the amount a customer may spend on purchasing a car.

## Dataset

The dataset contains 500 customer records with information such as age, gender, annual salary, credit card debt, and net worth.

**Dataset source:** [Car Purchasing Dataset - Kaggle](https://www.kaggle.com/datasets/mohdshahnawazaadil/sales-prediction-dataset)

The target variable is `car purchase amount`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Workflow

1. Data Collection
2. Data Exploration and Analysis
3. Data Preprocessing
4. Train-Test Split
5. Model Training
6. Model Evaluation
7. Model Comparison
8. Final Model Selection
9. Model Saving and Prediction

## Machine Learning Models

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## Model Results

The models were evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² score.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.15 | 1.45 | 1.0000 |
| Decision Tree | 2675.95 | 3491.66 | 0.8871 |
| Random Forest | 1601.96 | 2326.51 | 0.9499 |

## Final Model Selection

Linear Regression was selected as the final model because it achieved the lowest MAE and RMSE, along with the highest R² score among the three models.

The trained model was saved as `car_purchase_model.pkl` using Joblib and was loaded to make predictions for new customer data.

## Project Files

- `Car_Sale_Predection.ipynb` - Jupyter Notebook containing data analysis, preprocessing, model training, and evaluation.
- `car_purchasing.csv` - Dataset used for the project.
- `car_purchase_model.pkl` - Saved Linear Regression model.
- `requirements.txt` - Required Python libraries.

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/aarx4real/car-sales-predection.git
   ```

2. Open the project folder:

   ```bash
   cd car-sales-predection
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Car_Sale_Predection.ipynb` and run the cells.

## Conclusion

Linear Regression performed the best among the three models and was selected for predicting customer car purchase amounts.