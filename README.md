Analysis of Trader Behavior vs. Crypto Market Sentiment
Project Overview
This project analyzes historical trade data from the Hyperliquid platform to understand how trader behavior changes in response to shifts in cryptocurrency market sentiment. By merging trade logs with the daily Fear & Greed Index, we uncover patterns in profitability, risk appetite (trade size), and overall trading activity.

This was completed as part of a selection process for a data science internship role.

Key Questions Addressed
How does trader profitability (Profit/Loss) differ between "Fear" and "Greed" market days?

Do traders take on more risk (i.e., larger trade sizes) when the market is greedy or when it is fearful?

Are there actionable patterns or signals that could inform a more data-driven trading strategy?

Data Sources
Historical Trader Data: A transactional dataset from Hyperliquid containing individual trade details like Account, Coin, Size USD, and Closed PnL.

Fear & Greed Index: A daily time-series dataset providing a sentiment score (value) and classification (Fear, Greed, etc.) for the cryptocurrency market.

Key Findings Summary
Our analysis revealed several non-obvious patterns:

Inverted Risk-Taking: The largest average trade sizes were observed during periods of 'Fear', not 'Greed'. This suggests that significant capital is deployed when the market is uncertain, possibly by larger, more strategic players.

Profitability at the Extremes: The highest average profit per trade occurred during 'Extreme Greed', but the second-highest occurred during 'Fear', indicating that volatility creates opportunity on both ends of the sentiment spectrum.

The 'Extreme Greed' Paradox: While being the most profitable period, 'Extreme Greed' saw the smallest average trade sizes. This could signal a market top where retail traders (with smaller sizes) are entering while larger traders are exiting.

For a complete discussion of these findings and their strategic implications, please see the full analysis in ds_report.pdf.