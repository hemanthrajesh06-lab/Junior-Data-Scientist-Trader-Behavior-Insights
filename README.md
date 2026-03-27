#  Trader Behavior vs Market Sentiment

## Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using Hyperliquid trading data.

## Objective
To explore how trader profitability, risk-taking, and behavior change across Fear and Greed market conditions.

## Datasets Used
- Hyperliquid historical trading data
- Bitcoin Fear & Greed Index

## Methodology
- Data cleaning and preprocessing
- Merging datasets by date
- Classification of sentiment into Fear, Greed, Neutral
- Analysis of:
  - Profitability (Closed PnL)
  - Win rate
  - Trade size and fees
  - Buy vs Sell performance
  - Trader-level performance

## Key Findings
- Fear markets had the highest number of trades and total profit
- Greed markets had higher average profit per trade
- Buy trades performed better during Fear
- Sell trades performed better during Greed
- Trader performance is sentiment-dependent

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib

## Dataset
The dataset used in this project is too large to upload to GitHub.

You can download it here:
https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing
https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing

## Results

The analysis outputs are available in the `analysis_outputs` folder, including:
- Summary tables (CSV)
- Visualizations (PNG)

## How to Run
```bash
python trader_behavior_analysis