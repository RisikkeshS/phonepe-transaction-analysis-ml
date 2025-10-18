# PhonePe Transaction Analysis and Prediction

## Objective
Analyze transaction-level data from a PhonePe-style fintech ecosystem to understand user behavior, business performance, and predict transaction success probability.

---

## Project Highlights
- Performed extensive data cleaning, validation, and KPI generation such as GMV, AOV, cashback percentage, and success rate.  
- Conducted exploratory data analysis across states, merchant categories, and transaction types.  
- Derived insights on cashback impact, merchant dependency, and revenue efficiency through trend and correlation analysis.  
- Built a **Random Forest ML model** to predict whether a transaction will be successful or failed.  
- Achieved **98% accuracy and precision**, indicating strong model reliability in identifying successful transactions.  
- Included **time-based features** like month and weekend indicators to make the model more realistic and behavior-driven.

---

## Technologies Used
- **Python:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook  
- **ML Model:** Random Forest Classifier (with feature importance and confusion matrix visualization)

---

## Key Insights

### State-Level Performance
The highest GMV states are **Kerala (₹5.06M)**, **Uttar Pradesh (₹5.02M)**, and **West Bengal (₹5.00M)**. These regions show strong digital payment adoption.  
The average order value (AOV) across most states is around ₹520–₹530, with Uttar Pradesh showing slightly better efficiency. Success rates are stable at around 98%, meaning payment reliability is quite high across regions.  
States with lower GMV, such as Telangana and Karnataka, still show similar success rates and spending patterns, indicating a fairly balanced market distribution.

### Category-Wise Overview
**Food & Beverages** and **Retail** categories generate the highest GMV, around ₹12.4M and ₹9.8M respectively. Utilities follow next with steady usage and better revenue efficiency since cashback spending is lower.  
Cashback as a share of GMV stays around **2.8–2.9%**, showing that incentive spending is under control.  
However, revenue efficiency is slightly negative for high-volume categories, which means promotional costs like cashback and discounts are still higher than platform earnings.

### Merchant Insights
The **top 10% of merchants** contribute about **16% of total GMV**, which shows a healthy spread of transaction volume among merchants.  
This means the business isn’t heavily dependent on a small group of merchants, though Retail and Food merchants still drive most of the activity.

### Monthly Trends
The peak GMV months are **January 2024** and **January 2023**, both around ₹2 million. This might be due to festive or sale-related offers.  
Monthly transaction trends overall appear steady, showing a consistent level of user engagement throughout the year.

### Cashback and Revenue Impact
The average cashback is roughly **7.5%** of the transaction amount.  
The average revenue per transaction is slightly negative (around –₹0.06), which supports the observation that heavy cashback campaigns slightly reduce profit margins.  
Scatter plots showed a clear negative link between cashback percentage and revenue per transaction — the more cashback is offered, the lower the platform’s earnings.

### Overall Summary
PhonePe’s ecosystem shows strong transaction volume and reliability across states.  
However, there’s visible pressure on profitability due to promotional spending.  
The company can focus on optimizing cashback and discount strategies and promoting high-efficiency categories like Utilities and Education to improve revenue without hurting user growth.

