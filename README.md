# Ames Housing Price Prediction

### Project Highlights
* **Performance:** Achieved a **Root Mean Squared Error (RMSE) of 0.1134** on the validation set.
* **Model:** Ridge Regression with K-Fold Cross-Validation.
* **Key Techniques:** Advanced Feature Engineering, Outlier Detection, Log-Transformation for Skewed Data.

## Overview
This project focuses on predicting residential home prices in Ames, Iowa. Using the dataset comprising 79 explanatory variables describing (almost) every aspect of residential homes, I built a robust regression model to predict the final price of each home.

The approach emphasizes **statistical data analysis** over complex "black box" models, ensuring high interpretability and stability.

## Workflow & Techniques

### 1. Data Preprocessing
* **Imputation:** Custom strategies for handling missing values (e.g., using Median for `LotFrontage`, Mode for `Electrical`).
* **Target Normalization:** Applied `np.log1p` transformation to `SalePrice` to correct skewness and satisfy linear model assumptions.

### 2. Exploratory Data Analysis (EDA) & Cleaning
* **Outlier Removal:** Identified and removed physical anomalies (e.g., houses with >4000 sqft living area but unusually low prices) to prevent regression bias.
* **Correlation Analysis:** Utilized Heatmaps to identify key drivers of housing prices (e.g., `OverallQual`, `GrLivArea`).

### 3. Feature Engineering
* **Skewness Handling:** Detected skewed numerical features (e.g., `TotalBsmtSF`, `LotArea`) and applied Log transformation.
* **Encoding:** Implemented One-Hot Encoding for categorical variables, resulting in a 315-dimensional feature space.

### 4. Modeling
* **Algorithm:** Ridge Regression (L2 Regularization) to handle multicollinearity among features.
* **Validation:** 5-Fold Cross-Validation to ensure model generalization.
* **Result:** The model achieved a consistent Mean RMSE of **0.1134** (Std: 0.0094).

## Files Description
* `Housing_Price_Prediction_Ridge.ipynb`: The complete Jupyter Notebook with code and visualizations.
* `Project_Report.pdf`: A generated report summary for quick reading.
* `requirements.txt`: List of Python libraries required to run the project.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/Ames-Housing-Price-Prediction.git](https://github.com/JessieWang626/Ames-Housing-Price-Prediction.git)

pip install -r requirements.txt
