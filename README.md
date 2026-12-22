# 🚗 End-to-End Used Car Price Prediction | CarDekho Dataset

## 📌 Project Overview

This project focuses on predicting the selling prices of used cars in India using Machine Learning regression algorithms.

The project uses the CarDekho dataset, which contains information about used vehicles, including brand, model, vehicle age, kilometres driven, mileage, engine capacity, maximum power, fuel type, transmission type, and selling price.

The main objective is to develop, evaluate, and compare multiple regression models to identify the best-performing model for predicting used car prices.

## 🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand the factors affecting used car selling prices.
- Clean and preprocess the dataset.
- Perform feature engineering.
- Build multiple Machine Learning regression models.
- Apply hyperparameter tuning.
- Evaluate and compare model performance.
- Select the best-performing regression model.
- Interpret model predictions using SHAP.

## 📊 Dataset Information

- **Dataset:** CarDekho Used Car Dataset
- **Source:** Kaggle
- **Market:** India
- **Original Records:** 15,411
- **Records After Removing Duplicates:** 15,244
- **Target Variable:** `selling_price`

The dataset contains vehicle-related information such as:

- Car name, brand and model
- Vehicle age
- Kilometres driven
- Mileage
- Engine capacity
- Maximum power
- Number of seats
- Fuel type
- Transmission type
- Seller type
- Selling price

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Model Interpretation | SHAP |
| Version Control | Git, GitHub |

## 🔄 Project Workflow

1. Data Collection
2. Data Understanding
3. Exploratory Data Analysis (EDA)
4. Data Cleaning
5. Data Preprocessing
6. Feature Engineering
7. Train-Test Split
8. Model Building
9. Hyperparameter Tuning
10. Model Evaluation
11. Model Comparison
12. Model Interpretation

## 📈 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset, identify patterns, examine distributions, and explore relationships between different vehicle features and selling prices.

The analysis included:

- Distribution of vehicle age and mileage.
- Distribution of fuel and transmission types.
- Analysis of engine capacity and maximum power.
- Correlation analysis.
- Selling price analysis by fuel type.
- Top car brands and popular models.
- Relationship between vehicle age and kilometres driven.

### Data Visualizations

The following visualizations are available in the `Visualization` folder.

| Visualization | Link |
|---|---|
| Average Selling Price by Fuel Type | [View](Visualization/Average%20Selling%20Price%20by%20Fuel%20Type.png) |
| Box Plot of Engine | [View](Visualization/Box%20Plot%20of%20engine.png) |
| Box Plot of Mileage | [View](Visualization/Box%20Plot%20of%20mileage.png) |
| Box Plot of Vehicle Age | [View](Visualization/Box%20plot%20of%20vehicle_age.png) |
| Correlation Heatmap | [View](Visualization/Correlation%20Heatmap.png) |
| Distribution of Car Mileage | [View](Visualization/Distribution%20of%20Car%20Mileage.png) |
| Distribution of Maximum Power | [View](Visualization/Distribution%20of%20max%20power.png) |
| Distribution of Vehicle Age | [View](Visualization/Distribution%20of%20vehicle%20Age.png) |
| Fuel Type Distribution | [View](Visualization/Fuel%20Type%20Distribution.png) |
| Top 10 Brands by Total Selling Price | [View](Visualization/Top%2010%20Brands%20by%20Total%20Selling%20Price.png) |
| Top 10 Brands | [View](Visualization/Top%2010%20brands.png) |
| Top 20 Sold Cars | [View](Visualization/Top%2020%20Sold%20Cars.png) |
| Transmission Type of Cars Sold | [View](Visualization/Transmission%20Type%20of%20Cars%20Sold.png) |
| Vehicle Age Based on KM Driven | [View](Visualization/Vehicle%20age%20based%20km%20driven.png) |
| Selling Price Distribution | [View](Visualization/selling_price.png) |

## 🧹 Data Preprocessing

The following preprocessing techniques were applied:

- Removed duplicate records (167 duplicates).
- Standardized categorical values.
- Converted appropriate columns into categorical data types.
- Handled zero values in the seats column by replacing them with 5.
- Applied One-Hot Encoding to categorical features.
- Aligned training and testing feature columns after encoding.
- Applied feature scaling where appropriate.
- Applied log transformation to the target variable.
- Used inverse transformation to calculate evaluation metrics in the original price scale.
- Split the dataset into training and testing sets using an 80:20 ratio.
- Fitted preprocessing transformations using training data to avoid data leakage.

## 🤖 Machine Learning Models

The following regression algorithms were implemented and evaluated:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree Regressor
5. Random Forest Regressor
6. AdaBoost Regressor
7. Gradient Boosting Regressor
8. XGBoost Regressor

## ⚙️ Model Evaluation

The models were evaluated using the following performance metrics:

**R² Score**

Measures how well the model explains the variation in the target variable.

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted values.

**Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted values.

## 🏆 Best Performing Model: XGBoost Regressor

After evaluating and comparing multiple regression algorithms, XGBoost Regressor was selected as the final model based on its overall predictive performance.

### XGBoost Model Performance

| Evaluation Metric | Training | Testing |
|---|---:|---:|
| R² Score | 0.9772 | 0.9292 |
| MAE | 76,131.64 | 95,084.99 |

The model achieved a test R² score of approximately 0.93, indicating that it explains around 93% of the variation in used car selling prices.

The trained model is saved as `best_car_price_model.pkl` in the repository.

## 🔍 Model Interpretation

SHAP (SHapley Additive exPlanations) was used to interpret the predictions made by the selected XGBoost model.

It helps to understand:

- Feature importance.
- How individual features influence predictions.
- The contribution of different features to model predictions.

## 📁 Repository Structure

```text
end-to-end-cardekho-price-prediction/
│
├── Visualization/
│   ├── Average Selling Price by Fuel Type.png
│   ├── Box Plot of engine.png
│   ├── Box Plot of mileage.png
│   ├── Box plot of vehicle_age.png
│   ├── Correlation Heatmap.png
│   ├── Distribution of Car Mileage.png
│   ├── Distribution of max power.png
│   ├── Distribution of vehicle Age.png
│   ├── Fuel Type Distribution.png
│   ├── Top 10 Brands by Total Selling Price.png
│   ├── Top 10 brands.png
│   ├── Top 20 Sold Cars.png
│   ├── Transmission Type of Cars Sold.png
│   ├── Vehicle age based km driven.png
│   └── selling_price.png
│
├── LICENSE
├── best_car_price_model.pkl
├── cardekho_dataset.csv
├── end_to_end_car_price_prediction.ipynb
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/praveenbhashitha16/end-to-end-cardekho-price-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd end-to-end-cardekho-price-prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
```

### 4. Open the Notebook

Open `end_to_end_car_price_prediction.ipynb` using Google Colab or Jupyter Notebook.

### 5. Load the Dataset

Make sure `cardekho_dataset.csv` is available in the correct location before executing the notebook.

Run the notebook cells sequentially to reproduce the analysis and model development process.

## 📦 Trained Model

The best-performing trained model is available in the repository:

`best_car_price_model.pkl`

The saved model can be loaded using Python's Pickle library. Use compatible library versions and the same preprocessing steps used during training.

## 📜 Dataset Source and License

The dataset was obtained from Kaggle.

- **Dataset:** CarDekho Used Car Dataset
- **Platform:** Kaggle
- **Database License:** Open Database License (ODbL) 1.0
- **Contents License:** Database Contents License (DbCL) 1.0

The dataset is subject to its original licensing terms.

- [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1.0/)
- [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1.0/)

Please refer to the original Kaggle dataset page for source attribution and licensing information.

## 📝 Conclusion

This project demonstrates how Machine Learning regression algorithms can be applied to predict used car selling prices.

Through data preprocessing, exploratory data analysis, feature engineering, hyperparameter tuning, and model evaluation, multiple regression algorithms were developed and compared.

Among the evaluated models, XGBoost achieved strong predictive performance and was selected as the final model.

## 👨‍💻 Author

**Praveen Bhashitha**

BSc in Applied Data Analytics  
University of Colombo

- GitHub: [@praveenbhashitha16](https://github.com/praveenbhashitha16)

## 📄 Code License

The project source code is licensed under the MIT License.

The dataset is subject to its original ODbL and DbCL licensing terms. The MIT License applies to the project code, not automatically to the dataset.
