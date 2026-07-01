# Bitcoin Market Sentiment and Trader Performance Analysis

## About the Project

This project analyzes the relationship between Bitcoin market sentiment and trader performance using the Bitcoin Fear & Greed Index and Hyperliquid historical trading data.

The main goal is to understand whether market sentiment has an impact on trading performance and to identify patterns that can help improve trading decisions.

## Datasets Used

The analysis uses two datasets:

1. Bitcoin Fear & Greed Index
   - Date
   - Classification
   - Fear & Greed Score

2. Hyperliquid Historical Trader Data
   - Account
   - Coin
   - Execution Price
   - Trade Size
   - Side
   - Direction
   - Closed PnL
   - Fee
   - Timestamp

## What I Did

The project includes the following steps:

- Loaded both datasets
- Cleaned and formatted the data
- Converted timestamps into dates
- Merged both datasets using the trading date
- Performed exploratory data analysis
- Created visualizations
- Compared trader performance across different market sentiments
- Identified important patterns and trends
- Summarized the findings with recommendations

## Analysis Performed

The notebook contains:

- Dataset overview
- Missing value analysis
- Summary statistics
- Market sentiment distribution
- Profit distribution
- Average profit by market sentiment
- Win rate analysis
- Buy vs Sell analysis
- Long vs Short analysis
- Coin-wise profit analysis
- Top trader analysis
- Correlation analysis
- Daily profit trend

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Files Included

- intern.ipynb
- README.md
- requirements.txt
- merged_dataset.csv

## How to Run

Install the required libraries using:

pip install -r requirements.txt

Then open the notebook:

intern.ipynb

Run all the cells from top to bottom.

## Conclusion

The analysis shows that market sentiment influences trader behavior and profitability. By combining market sentiment with trading data, it is possible to identify useful patterns that can support better trading and risk management decisions.