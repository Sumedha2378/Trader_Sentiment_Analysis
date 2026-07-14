# Trader_Sentiment_Analysis

Analysis of how Bitcoin market sentiment (Fear/Greed) relates to trader 
behavior and performance on Hyperliquid.

## Setup & How to Run

1. Open Trader_Sentiment_Analysis.ipynb in Google Colab
2. Run all cells in order (Runtime → Run all)
3. The notebook auto-downloads both datasets via gdown — no manual upload needed
4. Requires: pandas, matplotlib (pre-installed in Colab)

## Methodology

1.Loaded Bitcoin Fear/Greed sentiment data (2,644 rows) and Hyperliquid 
  trader data (211,224 rows)
2.Verified no missing values or duplicates in either dataset
3.Converted timestamps to date-level granularity and merged trader trades 
  with daily sentiment classification
4.Built key metrics: daily PnL, win rate, average trade size, trades per 
  day, and long/short ratio (per account)
5.Simplified sentiment into three buckets: Fear, Greed, Neutral

## Key Insights

1. Traders take larger positions during Fear days* — average trade 
   size is $7,182 during Fear vs $4,574 during Greed (~57% larger), even 
   though win rate is only marginally lower (40.8% vs 42.0%).
2. Greed days show a slight short-bias* — long (buy) ratio drops to 
   47.1% during Greed days vs ~50% during Fear/Neutral, meaning traders 
   are slightly more likely to short during "greedy" market conditions.
3. Infrequent, selective traders outperform frequent traders* — 
   infrequent traders average $136 PnL per trade vs $57.5 for frequent 
   traders (~2.4x higher).
4. Consistent winners trade less but more efficiently* — traders with 
   >50% win rate average 4,516 trades with $88 avg PnL, while inconsistent 
   traders average 6,816 trades with lower win rate (37.9%) but higher 
   total PnL due to volume.

## Strategy Recommendations

1. Reduce position size during Fear days.* Since win rate barely drops 
   despite much larger position sizes, capping size during Fear days to 
   Greed-day averages would reduce drawdown risk without giving up much edge.
2. Favor selective, lower-frequency trading.* Segments with lower win 
   rates and higher frequency (Frequent, Inconsistent) show weaker 
   per-trade profitability. Being more selective, especially in choppy 
   sentiment periods, improves per-trade returns.

## Files
1. Trader_Sentiment_Analysis.ipynb — full analysis notebook
2.sentiment_analysis.png, long_ratio.png — supporting charts
