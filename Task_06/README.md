# House Price Prediction using Linear Regression

## Task Objective
The objective of this project is to predict house prices based on various property features such as size, number of bedrooms, location, and other attributes. The model learns patterns from historical data to estimate property prices accurately.

---

## Dataset Used
The dataset used in this project is the **House Price Prediction Dataset (Kaggle)**.

It contains features such as:
- Square footage of the house
- Number of bedrooms and bathrooms
- Location (city, statezip)
- Date of sale
- Other property-related attributes

The target variable is:
- **Price** (house price)

---

## Models Applied
Only one regression model was used in this project:

- **Linear Regression**
  - Used to model the relationship between independent features and house price
  - Trained using a supervised learning approach
  - Evaluated using MAE (Mean Absolute Error) and RMSE (Root Mean Squared Error)

Additionally, feature scaling (StandardScaler) was applied to improve model performance.

---

## How to Run the Project

### 1. Install Required Libraries
Run the following command:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 2. Download the Project Files

Make sure you have the following files in your project folder:

- Untitled8.ipynb (Jupyter/Colab notebook)
- data.csv (dataset file)

### 3. Open the Notebook

You can run this project using either of the following:

- **Google Colab**
  - Upload the `.ipynb` file
  - Upload the `data.csv` file

### 4. Load the Dataset

Make sure the dataset file (data.csv) is in the correct directory.

If needed, update the file path in the code:
df = pd.read_csv("/content/data.csv")

### 5. Run the Project

Run all cells in the notebook from top to bottom.

The project will:

- Load and preprocess the dataset
- Train the Linear Regression model
- Evaluate performance using MAE and RMSE
- Display visualizations of actual vs predicted prices
---

## Key Results and Findings

- The Linear Regression model successfully captures the general relationship between house features and price.
- Model evaluation results:
  - MAE: ~155,873  
  - RMSE: ~981,460  
- The model performs reasonably well but shows higher error for extreme values.
- This is mainly due to the presence of outliers and skewed price distribution.
- Feature scaling improved model stability and ensured better handling of numerical features.

---

## Conclusion

This project demonstrates how Linear Regression can be used to predict house prices effectively. While the model performs well on general trends, its accuracy is affected by outliers and data skewness. Further improvements can be made using advanced models or outlier handling techniques.
