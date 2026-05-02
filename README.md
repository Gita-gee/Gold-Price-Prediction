# Project 5-Gold Price Prediction

This repository features a machine learning project that predicts gold prices based on various economic indicators using a regression model.

## Project Overview
The primary objective of this project is to analyze historical financial data and estimate the price of **GLD** (SPDR Gold Shares). By leveraging economic features like stock market indices and precious metal rates, the model identifies patterns to forecast future prices with high precision.

## Dataset
The project uses the `gld_price_data.csv` dataset:
* **Total Records**: 2,290 entries.
* **Timeframe**: Data spans from January 2, 2008, to May 16, 2018.
* **Features**:
    * `SPX`: S&P 500 Index.
    * `USO`: United States Oil Fund.
    * `SLV`: iShares Silver Trust.
    * `EUR/USD`: Euro to US Dollar exchange rate.
* **Target Variable**: `GLD` (Gold price).

## Key Technical Steps
1. **Data Preprocessing**: Handled data collection and verified that there are no missing values in the dataset[cite: 1].
2. **Exploratory Data Analysis (EDA)**:
    * Conducted statistical analysis including mean and standard deviation.
    * Generated a **Correlation Heatmap** to identify relationships between variables, discovering a strong positive correlation (0.87) between Gold and Silver.
    * Visualized the price distribution of gold.
3. **Model Implementation**:
    * Utilized the **Random Forest Regressor** algorithm.
    * Split the dataset into 80% Training and 20% Testing data.
4. **Evaluation**:
    * Achieved an **R-squared error score of 0.988**, indicating extremely high accuracy.
    * Visualized performance by plotting **Actual Values vs. Predicted Values**.

## Technologies Used
* **Python**
* **Pandas & NumPy** for data manipulation
* **Matplotlib & Seaborn** for data visualization
* **Scikit-learn** for machine learning and evaluation

## How to Use
To explore the analysis and model, open the Jupyter Notebook: 
`Project 5-Gold Price Prediction.ipynb`
