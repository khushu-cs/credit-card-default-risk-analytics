# Credit Card Default Risk Analytics

Interactive dashboard: https://khushu-cs.github.io/credit-card-default-risk-analytics/

This is a credit risk analysis of 30,000 real credit card customers from a Taiwanese bank. The data covers six months of their bills, payments and repayment history, plus whether each customer defaulted the following month. I wanted to answer the questions a card issuer's risk team actually asks: who defaults, what behaviour gives an early warning, and what a bank could do with a risk score once it has one.

I used SQL (DuckDB), Python (pandas, scikit-learn) and a Jupyter notebook, and built an interactive dashboard plus a Power BI model.

[![Dashboard preview](images/dashboard_preview.png)](https://khushu-cs.github.io/credit-card-default-risk-analytics/)

In the dashboard you can:

- filter the portfolio by credit limit, age, education and marital status
- follow the analysis across five sections
- use a cutoff simulator to see what happens when a bank picks a different risk threshold

## The data

The dataset is Yeh, I. (2009), *Default of Credit Card Clients*, from the UCI Machine Learning Repository ([doi.org/10.24432/C55S3H](https://doi.org/10.24432/C55S3H), CC BY 4.0). For each of 30,000 card holders it includes:

- the credit limit and some demographics
- six monthly bills, six monthly payments and six monthly repayment-status codes (April to September 2005)
- whether they defaulted in October 2005

Amounts are in New Taiwan dollars; in 2005, US$1 was about NT$32. The data was collected during Taiwan's 2005-06 card debt crisis, which explains the very high default rate of 22%.

## Cleaning it

The raw file had 12 problems worth writing down. I logged each one, along with what I did about it, in `reports/data_quality.csv`. The main ones:

- **Undocumented category codes.** Education codes 0, 5 and 6 and marital code 0 aren't explained anywhere (345 and 54 rows). I grouped them as "Unknown".
- **Unexplained repayment codes.** Repayment codes -2 and 0 aren't explained either (120,334 values). I used the common reading: -2 means no balance, and 0 means revolving but not late.
- **A suspicious spike.** "One month late" was recorded 3,688 times in September but only 34 times across April to August. That's almost certainly a recording change, not a real spike, so my month-to-month trends use "two or more months late", which is recorded consistently.
- **Negative bills and over-limit bills.** 3,932 bills were negative (the customer overpaid) and 8,274 were above the credit limit. I kept both and flagged them.
- **A column naming gap.** The payment-status columns jump from PAY_0 to PAY_2. I renamed them so the months line up.

I then reshaped the data from one wide row per customer into two tables: customers (30,000 rows) and monthly statements (180,000 rows).

## What I found

**The portfolio was getting riskier before anyone defaulted.** Balances grew 32% in six months, from NT$1.17B to NT$1.54B, and average utilization rose from 23% to 31%.

**The credit line says more than demographics do.** Customers with a limit of NT$50K or less defaulted 32% of the time, compared with 12% for limits above NT$400K. Differences by age, education and marital status were small. That works out well, since fair-lending rules limit how banks can use demographics anyway.

**One missed payment is the moment to act.** Being one month late raises the default rate from about 13% to 34%, and two months late raises it to 69%. Customers who were late in four or more of the six months defaulted 64% of the time. Only 25% of accounts that are one to two months late catch up the following month.

**Customers who are behind hold most of the money at risk.** They make up 32% of customers but 64% of defaulted balances, so collections should start there.

**One result surprised me.** Customers who paid in full defaulted slightly more often (12.5%) than those who made minimum payments (11.2%). It isn't what the textbook would predict, but it's what the data shows, so I've reported it as it is.

![Monthly trend](images/02_monthly_trend.png)
![Default by segment](images/01_default_by_segment.png)
![Early warning](images/03_early_warning.png)
![Roll rates](images/04_roll_rates.png)

## The risk score

I built a logistic regression behaviour score, similar to the scores banks use for existing accounts. Its inputs are:

- how late the customer is
- how many months they were late
- their worst delay
- utilization
- the share of each bill they paid
- credit limit
- inactivity

I deliberately left out sex, age, education and marital status. Fair-lending rules restrict them, and behaviour turned out to be the stronger signal anyway.

On five-fold cross-validation the score reaches an AUC of 0.76. On the 30% of customers held out for testing it reaches an AUC of 0.75, a Gini of 0.51 and a KS of 0.40.

The riskiest 20% of customers contain about half of all defaulters. Grouped into tiers:

- **High and Very high tiers:** 25% of customers, but 57% of the defaulters. Predicted and actual default rates line up closely in every tier.
- **Low tier:** 17% of customers, with a default rate of only 7.3%. These are good candidates for a credit-line increase. The Very high tier is where a bank would reduce available credit.

![Model performance](images/07_model_performance.png)
![Risk tiers](images/09_risk_tiers.png)

The cutoff simulator in the dashboard shows the trade-off a bank faces when it chooses a threshold: catch more defaulters, and you also flag more good customers.

![Cutoff simulator](images/dashboard_cutoff_simulator.png)

## The SQL

The analysis is written as one setup query plus ten business questions in `sql/`:

- portfolio KPIs
- default rates by segment
- monthly trends
- a roll-rate matrix
- early-warning signals
- utilization by credit limit
- payment behaviour
- where defaulted balances sit
- model calibration by tier
- an action plan for each tier

Along the way they use CTEs, window functions (including `LEAD()` for the roll rates), `FILTER` aggregates and `CASE` banding.

## Running it

```bash
git clone https://github.com/khushu-cs/credit-card-default-risk-analytics.git
cd credit-card-default-risk-analytics
pip install -r requirements.txt

python src/clean_data.py
python src/train_model.py
python src/run_sql.py
python src/make_charts.py
python src/build_dashboard.py
```

The notebook in `notebooks/analysis.ipynb` walks through the whole thing, from the raw file to the risk score. The `powerbi/` folder has the data and a short guide for building the same views in Power BI.

## Limitations

- **Short history.** Six months is short: there's no long-term trend, seasonality or account age.
- **No transaction data.** There's no transaction or fraud data; banks don't publish it.
- **Interpreted codes.** I interpreted the undocumented repayment codes the usual way, but the source never defines them.
- **An odd group.** 866 customers had no bills at all for six months, yet 37% of them are marked as defaulting. In a real job, I'd take that to the data owner before trusting it.
- **Different setting.** This is Taiwan in 2005, so default levels are far higher than in a typical US portfolio today. The patterns and methods carry over; the levels don't.

Khushi Patel, Data Analyst. [LinkedIn](https://www.linkedin.com/in/khushi-patel-458190285) | [GitHub](https://github.com/khushu-cs)
