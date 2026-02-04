🏠 House Price Prediction Using Machine Learning

This project implements a machine learning regression model to predict house prices based on demographic, geographic, and housing-related features. It demonstrates data exploration, normalization, outlier analysis, model training, and persistence.

📌 Project Overview

Accurate house price prediction is essential for real estate analysis and urban planning. This project uses a supervised learning approach to estimate house prices using structured tabular data.

Highlights:

Exploratory Data Analysis (EDA) with boxplots

Feature normalization

Outlier detection and visualization

Regression model training

Saved trained model for reuse

📂 Project Structure
HousePricePrediction/
│
├── HousePricePrediction.ipynb   # Jupyter Notebook (EDA + Model Training)
├── dataset.png                  # Boxplot visualization of raw features
├── x_train_norm.png             # Boxplot after normalization
├── model.pkl                    # Saved trained regression model
├── README.md                    # Project documentation

📊 Dataset Description

The dataset contains housing and demographic attributes commonly used in real estate price prediction.

🔹 Features

MedInc (Median Income)

HouseAge

AveRooms

AveBedrms

Population

AveOccup

Latitude

Longitude

🎯 Target Variable

Price (Median house value)

📈 Exploratory Data Analysis
🔸 Before Normalization

Significant skewness and extreme outliers

Population feature shows very high variance

Different feature scales affecting model learning

🔸 After Normalization

Features are centered and scaled

Improved comparability across variables

Better suitability for machine learning models

(Visualized using boxplots in dataset.png and x_train_norm.png)

⚙️ Technologies Used

Python

Jupyter Notebook

NumPy

Pandas

Matplotlib

Scikit-learn

Pickle

🧠 Machine Learning Workflow

Load and inspect the dataset

Perform EDA and visualize distributions

Detect and analyze outliers

Normalize features

Split data into training and testing sets

Train a regression model

Evaluate performance

Save the trained model

▶️ How to Run the Project
1️⃣ Clone the Repository
git clone https://github.com/Kirisaki00/HousePricePrediction-ML-Model-.git
cd HousePricePrediction

2️⃣ Install Dependencies
pip install numpy pandas matplotlib scikit-learn

3️⃣ Run the Notebook

Open HousePricePrediction.ipynb and execute cells in sequence.

💾 Using the Saved Model

The trained model is saved as:

model.pkl


Load it using:

import pickle

with open("model.pkl", "rb") as file:
    model = pickle.load(file)


Use the model to predict house prices on new, normalized input data.

📈 Results

Model successfully learns price patterns from data

Normalization significantly improves stability

Suitable for academic and learning purposes

🚀 Future Improvements

Try advanced regression models (Random Forest, XGBoost)

Hyperparameter tuning

Feature engineering

Web deployment using Flask or Streamlit

Add evaluation metrics visualizations

🧑‍🎓 Author
Anupam Singh (Kirisaki)
Developed as part of a Machine Learning & Data Science project.
