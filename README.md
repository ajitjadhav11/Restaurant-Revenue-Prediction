# Restaurant-Revenue-Prediction
A Machine Learning project using Simple Linear Regression to predict restaurant revenue based on order volumes.

# 🍽️ Restaurant Revenue Prediction: Machine Learning

## 📌 Project Overview
This project involves building a Machine Learning model to predict the total revenue of a restaurant based on the number of orders placed. The dataset contains 100 observations of restaurants across various cities and categories.

## 🛠️ Tech Stack & Libraries Used
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib
* **Machine Learning:** Scikit-Learn (Simple Linear Regression)

## 📊 Methodology
1. **Data Cleaning:** Examined the dataset for missing values (none found) and dropped irrelevant categorical columns (`Id`, `Name`, `Franchise`, `Category`, `City`, `No_Of_Item`) to focus on the core numerical drivers.
2. **Train/Test Split:** Split the data into 80% training and 20% testing sets.
3. **Modeling:** Trained a Simple Linear Regression model where `Order_Placed` is the independent variable and `Revenue` is the dependent variable.
4. **Evaluation:** Evaluated the model's accuracy on unseen test data.

## 🏆 Model Performance
* **Algorithm:** Simple Linear Regression
* **Accuracy (R² Score):** `0.9109` (91.1%)
* **Conclusion:** The model demonstrates a highly strong positive linear relationship between the volume of orders placed and the total revenue generated.

## 📂 Files in this Repository
* `Revenue_Prediction_EDA_and_Model.ipynb`: The Jupyter Notebook containing all Python code, EDA, and model training.
* `revenue_prediction_dataset.csv`: The raw dataset containing 100 restaurant observations.
* `revenue_prediction_problem_statement.pdf`: The original problem statement and data dictionary.
