Credit Score Analysis Report for Aave V2 Wallets
Overview
We scored 100,000+ user wallets on the Aave V2 protocol (Polygon network) based on their DeFi behavior using transaction-level data. Each wallet was assigned a credit score from 0 to 1000, where:

0–300: High risk (bot-like, speculative, or exploitative)

300–700: Medium risk (average behavior, some risky activity)

700–1000: Low risk (responsible and consistent behavior)


Note: The credit scoring was normalized to [0, 1000] using MinMaxScaler, but original behavior scores were tightly clustered. This causes most wallets to fall in the 600–900 range after normalization.

⚠️ Behavior of Low-Score Wallets (0–300)
Frequent liquidations: Many low-score wallets were liquidated multiple times.

Poor repay behavior: They borrowed without consistent repayments.

Low diversity of actions: Few deposits, mostly borrow + redeem.

High transaction variance: Very spiky activity patterns suggest bot-like or manipulative activity.

Inactive days: Concentrated actions in very few time windows.

✅ Behavior of High-Score Wallets (800–1000)
Consistent deposits and repayments: Healthy cycle of borrow–repay–deposit.

Low liquidation history: No or minimal liquidation calls.

Active over time: Frequent interactions over a longer duration.

Low volatility in transactions: Smooth behavioral patterns.

High deposit-to-borrow ratio: Indicates collateralized and responsible usage.




