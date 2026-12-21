# Young customers barely use credit cards. A new card for ages 18-25 lifted spend per transaction by 6.7% in a trial

## Business problem

AtliQo Bank plans to launch a new credit card. Two questions come first:

1. **Who should the first campaign target?** Which customer group is the best market that the bank is not yet serving well?
2. **Does the card work?** In a small trial, do customers with the new card spend more per transaction than customers with the old card?

The metric that matters: **average transaction amount**.

## Executive summary

- **Target customers aged 18-25.** They are 24.6% of the 1,000 customers.
- **The trial worked.** The new-card group averaged USD 235.98 per day, against USD 221.18 for the old-card group. That is 6.7% higher, and luck is an unlikely explanation (p = 0.003).
- **Why this group:** they pay by credit card in only 7.5% of their transactions. The other age groups do so in about 35%.
- **Their credit limit is small:** USD 1,130 on average, against USD 20,491 and USD 41,601 for the other groups. A first card has room to grow here.
- **Caution:** the trial is small. Treat the result as a good sign, not final proof.

## Insights

### 1. The youngest customers are the least served, and the gap is big

Customers aged 18-25 have an average annual income of USD 37,091, a credit limit of USD 1,130 and a credit score of 484. The 26-48 group has USD 145,533, USD 20,491 and 597. The 49-65 group has USD 260,005, USD 41,601 and 701.
**Why it matters:** few lenders give this group a real credit line. A card built for first-time borrowers faces little competition inside this customer base.

![Credit limit by age group](images/3_credit_limit.png)

*So what: the 18-25 group's limit is about 5% of the next group's. There is room to grow.*

### 2. They shop online a lot, but not with credit cards

Only 7.5% of their transactions use a credit card, against 34.5% (ages 26-48) and 34.9% (ages 49-65). They mostly pay with PhonePe (41.3%) and GPay (27.7%). Their top categories are Fashion & Apparel, Electronics and Beauty & Personal Care.
**Why it matters:** the spending is already there. The card only has to win the payment. A card with rewards on these categories fits how they shop.

![Credit card share of transactions](images/2_credit_card_share.png)

*So what: credit cards are used 4 to 5 times less often by this group.*

## The trial

The test group got the new card. The control group kept the old one. Over 62 days (10 Sep to 10 Nov 2023), the test group's daily average was higher. The test is a one-sided two-sample z-test: z = 2.75, p = 0.003, below the 0.05 cut-off. So we reject "the new card makes no difference". The size of the difference, about 0.49 standard deviations, is above the 0.4 the business wanted to detect.

![Daily average transaction, control vs test](images/4_ab_test.png)
*So what: the new-card line sits above the old-card line on 44 of 62 days, but it also swings more from day to day.*

## Recommendations

| Action | Owner | Expected impact | Metric to track |
| --- | --- | --- | --- |
| Launch the card to customers aged 18-25 first | Growth / marketing team | A higher average transaction amount, as in the trial (my expectation, not measured at scale) | Average transaction amount per customer |
| Repeat the trial with the planned 100 customers per group before a full launch | Analytics lead | We learn whether the 6.7% lift holds with more customers (my expectation, not measured) | Size of the difference and p-value (below 0.05 means luck is unlikely) |
| Offer rewards on Fashion & Apparel, Electronics and Beauty & Personal Care | Product team | More credit-card use in the categories this group already buys (my expectation, not measured) | Share of transactions paid by credit card (now 7.5%) |
| Start new young customers on a small credit limit and raise it step by step | Credit risk team | Fewer customers borrowing more than they can repay (my expectation, not measured) | Average credit utilisation (debt as a share of the limit) |

## Caveats

- **The data is synthetic.** The bank, customers and transactions are made up, so the numbers show a method, not the real world.
- **The trial is small.** It had 40 customers per group, fewer than the 100 that the sample-size calculation asked for. The test uses 62 daily averages per group, not single customers.
- **My cleaning choices change the numbers.** For example, 25,000 very large transactions (5%) were replaced with the average of their product category. Missing values were filled with the median or the most common value.

## Repository contents

| File | What it is |
| --- | --- |
| `atliqo_bank_credit_card_analysis.ipynb` | The full analysis, step by step |
| `data/avg_transactions_after_campaign.csv` | Trial results, 62 days (small file, included) |
| `images/` | Charts used in this README |

The three large tables (`customers`, `credit_profiles`, `transactions`, about 500,000 transaction rows) are not in this repository because of their size.

## Appendix: technical details

- **Tools:** Python (pandas, NumPy, seaborn, matplotlib, SciPy, statsmodels), MySQL, SQLAlchemy, Jupyter.
- **Data source:** a MySQL database `e_master_card` with the tables `customers` (1,000 rows), `credit_profiles` (1,000 rows, 996 unique customers) and `transactions` (500,000 rows).
- **Cleaning:**
  - Customers: 50 missing incomes filled with the median income of the occupation. Incomes below 100 and ages below 15 or above 80 replaced with the occupation median. Ages grouped into 18-25, 26-48 and 49-65.
  - Credit profiles: duplicates removed (keep last row). 65 missing credit limits filled with the most common limit in the credit-score range. Debt above the limit capped at the limit (20 rows).
  - Transactions: 4,941 missing platforms filled with the most common one (Amazon). 4,734 zero amounts (all Amazon, Electronics, Credit Card) replaced with the group median of 554. 25,000 amounts above an upper limit of 1,107 (Q3 plus 2 times the IQR) replaced with the product-category average.
- **Sample size:** power analysis with `statsmodels` (alpha 0.05, power 0.8, effect size 0.4) gives 99.08 customers per group, rounded to 100.
- **Test:** two-sample, one-tailed z-test (`alternative='larger'`), test group minus control group. z = 2.748, p = 0.0030, critical z = 1.645.
