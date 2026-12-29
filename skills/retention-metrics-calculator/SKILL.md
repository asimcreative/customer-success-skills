---
name: retention-metrics-calculator
description: Calculates customer retention metrics correctly from account and revenue data, including logo churn, gross revenue retention, net revenue retention, monthly to annual conversion and cohort retention, with the definition written next to each number so results can be compared. Use when someone asks "how to calculate NRR", "gross vs net revenue retention", "churn rate formula", "GRR calculation", "monthly to annual churn", "cohort retention table", "net dollar retention", "revenue churn vs logo churn", "convert monthly churn to annual", or gets different churn numbers from different people.
license: MIT
---

# Retention Metrics Calculator: Churn Rate, GRR and NRR

Two teams can report different churn numbers for the same period and both be correct, because they used different definitions. This skill computes the standard retention measures, states the definition used for each, and checks the inputs for the mistakes that make retention look better or worse than it is.

## Agree the definitions first

Ask the user, and write the answers at the top of the output:

- **Revenue base:** annual recurring revenue (ARR), monthly recurring revenue (MRR), or contract value? Use recurring revenue only; exclude one-time fees such as setup or services.
- **Period:** month, quarter or year.
- **Starting group:** accounts that were customers at the start of the period. New customers who joined during the period are excluded from retention measures.
- **What counts as churn:** contract ended, not renewed, cancelled, or non-paying past a cut-off. Decide how paused or delinquent accounts are treated.
- **Price changes and currency:** do price increases count as expansion? Are foreign currency accounts converted at a fixed rate to avoid exchange rate noise?
- **Reactivations:** a customer who leaves and returns in the same period, counted as retained or as churn plus new?

Different companies choose differently. Consistency over time matters more than matching another company's choice.

## The formulas

```text
Logo churn rate        = customers lost in period / customers at start
Logo retention         = 1 - logo churn rate

Gross revenue retention (GRR)
  = (starting recurring revenue - churned revenue - contraction) / starting recurring revenue

Net revenue retention (NRR)
  = (starting recurring revenue + expansion - churned revenue - contraction) / starting recurring revenue
```

All four use only the accounts in the starting group. Expansion and contraction are changes in recurring revenue from those accounts during the period. GRR cannot exceed 100%; NRR can.

## Worked example

All figures are hypothetical.

Start of year: 200 customers, ARR 1,000,000. During the year, from those same 200 customers:

- 14 customers left, with ARR of 60,000.
- Some customers downgraded, removing 20,000 ARR.
- Some customers expanded, adding 130,000 ARR.
- New customers signed during the year are ignored here.

```text
Logo churn   = 14 / 200                                       = 7.0%
GRR          = (1,000,000 - 60,000 - 20,000) / 1,000,000       = 92.0%
NRR          = (1,000,000 + 130,000 - 60,000 - 20,000) / 1,000,000 = 105.0%
```

Note the logo churn (7%) and the revenue churn (60,000 / 1,000,000 = 6% of ARR) differ because the lost customers were smaller than average: 60,000 / 14 is about 4,286 each, against an average of 5,000. Gross revenue churn including downgrades is 1 - GRR = 8%.

## Monthly and annual

Monthly rates do not multiply by twelve. Churn compounds, because each month's losses come from a smaller base.

```text
annual retention = (1 - monthly churn) ^ 12
```

With a hypothetical 2% monthly logo churn: 0.98 ^ 12 = about 0.785, so about 78.5% of customers remain after a year, an annual churn of about 21.5%, not 24%. Going the other way: monthly churn = 1 - (annual retention) ^ (1/12).

This works for a steady rate. If churn is seasonal or concentrated at annual renewal dates, monthly rates mislead. For annual contracts, measure retention on the accounts that reached their renewal date in the period instead.

## Cohort view

A period number mixes young and old accounts. A cohort table shows how each starting group retains over time.

```text
Cohort (start quarter)  Start ARR   After 4Q   After 8Q
Q1                         100,000    96%        104%
Q2                         120,000    90%        97%
```

Hypothetical. Each cell is the cohort's recurring revenue at that age divided by its starting revenue. Because it includes expansion it is a net figure and can pass 100%, as the Q1 cohort does at 8 quarters; build a second table without expansion for the gross view. Read across a row for one cohort's path, and down a column to see whether newer cohorts do better or worse at the same age.

## Input checks

Before reporting, check:

- The starting customer count and revenue match the finance team's numbers for that date.
- No new customers leaked into expansion.
- A customer who moved from monthly to annual billing was not counted as churn and new.
- Mergers of two customer accounts were not counted as one churn.
- Credits, refunds and one-time items are excluded from recurring revenue.
- Free or trial accounts are excluded, or reported separately.
- An annual NRR is computed on the year-start group over twelve months. It is not the average or the sum of twelve monthly NRR figures, and multiplying monthly figures gives a different number again. Say which method was used.
- Expansion and churn in the same account are netted to one change per account, not counted twice.

## Present the result

Give each metric with its definition, the period, the starting count and revenue, and the number of records behind it. If the result will be compared with an earlier report, check the earlier definitions match; if they do not, show both or restate the old figure.

## Ask before acting

The agent calculates from data the user provides and shows every step. It does not change records in billing, finance or CRM systems, and asks before sharing figures outside the group the user names. Board or investor reporting should be confirmed with the finance team before use.
