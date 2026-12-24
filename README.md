# CarDekho-Car-Price-Prediction
Used Car Price Prediction using Machine Learning
# 🚗 CarDekho Used Car Price Prediction

## 📌 Project Overview

This project focuses on predicting the selling price of used cars using Machine Learning techniques and the CarDekho dataset.

The project analyzes different car features such as brand, model, vehicle age, kilometers driven, fuel type, transmission type, mileage, engine capacity, and maximum power to estimate the selling price of a used car.

## 🎯 Project Objectives

- Analyze used car datasets.
- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Identify important features affecting used car prices.
- Train and compare multiple Machine Learning models.
- Optimize model performance using hyperparameter tuning.
- Predict the selling price of used cars.

## 📂 Dataset Information

**Dataset:** CarDekho Used Car Dataset

**Dataset Source:** [CarDekho Dataset – GitHub](https://github.com/manishkr1754/CarDekho_Used_Car_Price_Prediction)

### Dataset Features

| Feature | Description |
|---|---|
| car_name | Name of the car |
| brand | Car manufacturer |
| model | Car model |
| vehicle_age | Age of the vehicle |
| km_driven | Kilometers driven |
| seller_type | Type of seller |
| fuel_type | Fuel category |
| transmission_type | Manual or automatic |
| mileage | Fuel efficiency |
| engine | Engine capacity |
| max_power | Maximum engine power |
| seats | Number of seats |
| selling_price | Selling price (target variable) |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook
- Pickle

## 🔄 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Handling Missing Values
5. Duplicate Removal
6. Exploratory Data Analysis (EDA)
7. Feature Selection
8. Feature Engineering
9. Data Preprocessing
10. Train-Test Split
11. Model Training
12. Model Evaluation
13. Hyperparameter Tuning
14. Car Price Prediction
15. Model Saving Using Pickle

## 🤖 Machine Learning Algorithms

The following regression algorithms are used:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

RandomizedSearchCV is used for hyperparameter tuning of the Random Forest model.

## 📊 Model Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help compare prediction accuracy and model performance.

## 💾 Model Saving

The trained preprocessing and prediction pipeline is saved using Python Pickle.

**Saved Model:** `car_price_model.pkl`

The saved model can be loaded later for making predictions without retraining.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/CarDekho-Car-Price-Prediction.git
```

### 2. Navigate to the project folder

```bash
cd CarDekho-Car-Price-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open and run the notebook

Navigate to the notebooks folder and run the project notebook cells in order.

## 🔮 Future Improvements

- Develop a web application using Flask.
- Create an interactive car price prediction interface.
- Add brand and model selection dropdowns.
- Display estimated selling prices instantly.
- Deploy the application online.

## 👨‍💻 Author

**Mohammed Bilaal Basha A.**

B.E. Mechatronics Engineering

Interested in Data Analytics, Python Development, and Machine Learning.

---
