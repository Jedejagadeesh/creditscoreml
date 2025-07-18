				      Wallet Credit Scoring System

This project calculates a synthetic creditworthiness score for crypto wallet users based on their on-chain behavior using DeFi protocol activity (e.g., Aave v2). The score is designed to help assess user reliability and trustworthiness based on historical transaction patterns.


						Objective
To build a transparent, interpretable credit scoring system for DeFi users using a blend of behavioral metrics derived from blockchain transactions (deposits, borrows, repayments, liquidations, etc.).

					Architecture Overview
	
          ┌─────────────────────────────┐
          │   user-wallet-transactions │
          │        (JSON Dataset)      │
          └─────────────┬──────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │  Data Cleaning & Parsing   │
         └─────────────┬──────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │  Feature Engineering       │
         │ (ratios, counts, activity) │
         └─────────────┬──────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │     Score Computation      │
         │ (custom weighted formula)  │
         └─────────────┬──────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │       Normalization        │
         │    (min-max to 0–1000)     │
         └─────────────┬──────────────┘
                        │
                        ▼
         ┌────────────────────────────┐
         │       Analysis + Graphs    │
         │  (distribution, behavior)  │
         └────────────────────────────┘
🔧 Methodology
✅ Key Features Used:

Feature	Description
repay_ratio		Ratio of amount repaid to amount borrowed. Higher is better.
deposit_borrow_ratio	Ratio of deposits to borrows. Indicates cautious behavior.
txn_variance		Variability in transaction volumes. High variance may indicate inconsistent behavior.
active_days		Days active on-chain. Measures engagement over time.
liquidation_count	Number of liquidation events. Higher count negatively impacts score.
borrow_to_repay_lag	Time delay (in days) between borrow and repay events. Shorter is better.


Credit Score Formula:

df_scaled["credit_score"] = (
    df_scaled["repay_ratio"] * 400 +
    df_scaled["deposit_borrow_ratio"] * 200 +
    (1 - df_scaled["txn_variance"]) * 100 +
    df_scaled["active_days"] * 100 -
    df_scaled["liquidation_count"] * 200 -
    df_scaled["borrow_to_repay_lag"] * 50
)


This raw score is then scaled to a 0–1000 range using MinMaxScaler.

📊 Score Distribution
Score Buckets:
0–100: Very risky wallets, often liquidated or low activity.

100–200: Risky, may be inconsistent in repayments or deposits.

200–300: Moderate risk, with slightly below-average behavior.

...

900–1000: Highly reliable wallets, strong repayment history, consistent activity.



 Behavioral Insights
🔻 Low-Score Wallets (0–300):

High liquidation counts

Low deposit-borrow ratio

Long lag between borrow and repay

Minimal on-chain activity

🔺 High-Score Wallets (700–1000):

Excellent repayment history

High activity across DeFi platforms

Low or zero liquidation events

Proactive in managing positions

Output Files
wallet_credit_scores.json: Contains wallet addresses and their computed scores

