# Stock Market Prediction using Machine Learning

A machine learning project that predicts whether the **S&P 500 index** will move up or down on the next trading day using historical market data and a **Random Forest Classifier**. The project performs feature engineering, backtesting, and model evaluation to simulate real-world trading predictions.

---

## Features

- Downloads historical **S&P 500** data using Yahoo Finance
- Creates a binary prediction target (market up/down)
- Performs feature engineering using rolling averages and trend indicators
- Uses a **Random Forest Classifier** for prediction
- Implements realistic walk-forward backtesting
- Evaluates model performance using Precision Score
- Improves prediction quality by introducing multiple historical horizons

---

## Project Structure

```
.
├── market_prediction.ipynb    # Main Jupyter Notebook
├── sp500.csv                  # Cached historical data (generated automatically)
└── README.md
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- yFinance
- Matplotlib

---

## Dataset

Historical daily stock market data is downloaded directly from **Yahoo Finance** using the `yfinance` library.

The dataset includes:

- Open
- High
- Low
- Close
- Volume

Dividend and stock split columns are removed since they are not required for prediction.

---

## Prediction Goal

The objective is to predict whether the market will **close higher on the next trading day**.

Target Variable:

```
1 → Market goes up tomorrow
0 → Market goes down (or stays the same)
```

---

## Feature Engineering

The project first uses basic price-based features:

- Open
- High
- Low
- Close
- Volume

It then creates more informative indicators using multiple rolling windows:

- 2-day horizon
- 5-day horizon
- 60-day horizon
- 250-day horizon
- 1000-day horizon

For each horizon, the notebook computes:

- Rolling average ratios
- Historical trend statistics

These engineered features significantly improve prediction quality over raw prices.

---

## Machine Learning Model

The project uses a **Random Forest Classifier** with the following parameters:

- `n_estimators = 200`
- `min_samples_split = 50`
- `random_state = 1`

Random Forest was selected because it:

- Handles nonlinear relationships
- Is resistant to overfitting
- Works well with tabular financial data

---

## Backtesting Strategy

Instead of randomly splitting the data, the notebook performs **walk-forward validation**.

This better simulates real-world trading by:

1. Training on historical data
2. Predicting future unseen data
3. Expanding the training window
4. Repeating the process

This approach helps avoid look-ahead bias.

---

## Model Evaluation

The primary evaluation metric is:

- Precision Score

The notebook also compares:

- Predicted market direction
- Actual market direction

to measure model performance.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/stock-market-prediction.git
cd stock-market-prediction
```

Install the required dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn yfinance
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
market_prediction.ipynb
```

Run all cells sequentially.

The notebook will automatically download market data (or use the cached `sp500.csv` if available).

---

## Future Improvements

- Add technical indicators such as RSI, MACD, and Bollinger Bands
- Include moving average crossover signals
- Perform hyperparameter optimization
- Experiment with Gradient Boosting and XGBoost
- Incorporate financial news sentiment analysis
- Predict future returns instead of only market direction
- Build a complete trading strategy based on model predictions

---

## License

This project is intended for educational and research purposes.

---

## Author

Developed as a machine learning project demonstrating stock market prediction using historical price data and ensemble learning techniques.