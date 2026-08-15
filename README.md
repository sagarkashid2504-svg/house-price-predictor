🏠 House Price Prediction using Machine Learning

A Machine Learning project that predicts house prices based on various property-related features such as location, property type, BHK, size, age, amenities, and other factors.

## 📌 Project Overview

House prices depend on several factors, including property size, location, number of bedrooms, age of the property, furnishing status, and available facilities.
The objective of this project is to build a Machine Learning model that predicts the estimated house price in **Lakhs**.

## 📊 Dataset

The dataset contains **999 house records with 23 features**.

### 🎯 Target Variable

- `Price_in_Lakhs` – The target variable representing the house price.

### 🔑 Main Features

- `State`
- `City`
- `Locality`
- `Property_Type`
- `BHK`
- `Size_in_SqFt`
- `Price_per_SqFt`
- `Year_Built`
- `Furnished_Status`
- `Floor_No`
- `Total_Floors`
- `Age_of_Property`
- `Nearby_Schools`
- `Nearby_Hospitals`
- `Public_Transport_Accessibility`
- `Parking_Space`
- `Security`
- `Amenities`
- `Facing`
- `Owner_Type`
- `Availability_Status`

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Machine Learning Workflow

```text
Dataset
   ↓
Data Exploration
   ↓
Data Cleaning
   ↓
Data Preprocessing
   ↓
Feature Encoding
   ↓
Train-Test Split
   ↓
Model Training
   ↓
Prediction
   ↓
Model Evaluation

🤖 Machine Learning Model

This project is a Regression problem because the target variable Price_in_Lakhs is a continuous numerical value.

Regression algorithms that can be used include:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

📈 Model Evaluation

The model performance can be evaluated using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

R² Score

📁 Project Structure

house-price-prediction-ml/
│
├── E06_house price data less.csv
├── House_Price_Prediction.ipynb
├── README.md
└── requirements.txt

🚀 How to Run the Project

1. Clone the Repository
git clone https://github.com/your-username/house-price-prediction-ml.git

2. Navigate to the Project
cd house-price-prediction-ml

3. Install Required Libraries
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

4. Run Jupyter Notebook
jupyter notebook

Open:

House_Price_Prediction.ipynb

and run the notebook cells.

🎯 Project Objective

The main objective of this project is to develop a Machine Learning model that can predict house prices accurately using different property characteristics.

🔮 Future Scope

Improve model accuracy
Perform hyperparameter tuning
Compare different Machine Learning algorithms
Deploy the model using Flask or Streamlit
Create an interactive house price prediction website
Integrate real-time property data

👨‍💻 Author name:-

Sagar Kashid.
