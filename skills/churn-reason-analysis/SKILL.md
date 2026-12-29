---
name: churn-reason-analysis
description: Analyses why customers cancel or downgrade across a set of accounts, by cleaning cancellation records, coding reasons into one set of categories, weighting by revenue, splitting by segment and tenure, and separating causes the team can change from those it cannot. Use when someone asks "why are customers churning", "churn analysis", "categorise cancellation reasons", "churn by cohort", "churn report for leadership", "churn root cause analysis", "voluntary vs involuntary churn", "reasons for customer churn", or has a list of lost accounts and reasons and wants patterns.
license: MIT
---

# Churn Reason Analysis: Why Customers Cancel

Churn reports often show a pie chart of dropdown reasons, with "price" and "other" taking most of it. That tells the team nothing it can act on. This skill turns raw cancellation records into a coded, weighted view of causes, split by the segments that matter, with a short list of fixes worth trying.

## Gather the records

Ask the user for one row per lost or downgraded account in the period, with:

- Account ID, segment (size, industry, region, plan), start date and end date.
- Revenue lost (full churn or the amount of the downgrade) for the same period length, such as annual recurring revenue.
- Reason from the cancellation form or CRM field, and any free-text comment.
- CSM notes, last health score before the decision, and churn interview notes if any.
- Whether the account was ever flagged at risk, and when.

Also ask for the total accounts and revenue at the start of the period, by segment, so rates can be computed rather than only counts.

## Code the reasons

Use one fixed set of categories. A workable starting set:

```text
Controllable by the vendor
  Never reached value        onboarding stalled, outcome never met
  Value not visible          value existed but buyer did not see it
  Product gap                missing feature or integration
  Product quality            bugs, reliability, performance
  Service                    support or CS experience
  Price for value            price felt high relative to value received

Partly controllable
  Champion or sponsor left
  Competitor chosen

Involuntary (no decision to leave)
  Payment failed             card expired or declined, never recovered

Not controllable
  Business closed or acquired
  Budget cut across the company
  Need went away (project ended, process changed)
```

Read the comment and notes for each row, not just the dropdown. Assign one primary category and at most one contributing category. Write a short evidence note. Keep involuntary churn apart from the rest: it is fixed by billing retries, card update reminders and dunning emails, not by CS work, and mixing it in hides both problems. Where there is too little information, mark "unknown" rather than guessing; a high unknown share is itself a finding about data quality.

If two people code the same records, compare a sample to check they agree, and settle differences before counting.

## Count by revenue and by logo

Report both. Ten small accounts leaving for one reason and one large account leaving for another tell different stories.

```text
Primary cause          Logos   Share   Revenue lost   Share
Never reached value       14    35%        120,000     30%
Champion left              6    15%        110,000     27.5%
Product gap                8    20%         70,000     17.5%
...
```

Numbers above are hypothetical: 40 lost logos and 400,000 of lost revenue in total, so each share is the row divided by that total.

## Split to find where it happens

Churn rarely spreads evenly. Split the coded data by:

- **Tenure at churn.** Losses in the first year usually point to sales fit or onboarding. Later losses point to value over time, sponsor change or competition.
- **Segment.** Small accounts may churn for different reasons than large ones and need a different model of coverage.
- **Acquisition source or sales rep.** Repeated early churn from one channel may mean poor fit at the sale.
- **Plan or product.**
- **Flagged before churn or not.** If many losses were never flagged, the health score or the coverage model missed them.

For rates, divide by the number of accounts in that segment at the start of the period. A segment with many losses may simply be the biggest one.

## Turn findings into action

For the top two or three controllable causes, write:

- The pattern, with numbers.
- The earliest point it could have been seen (for example, "key feature unused by day 60").
- One change to try, with an owner and how its effect will be measured.

Uncontrollable causes still matter. They help forecasting and may suggest product or contract changes (for example, easier downgrade paths so a budget cut leads to a smaller account instead of a lost one).

## Traps

- **Taking the dropdown at face value.** Read the notes. "Price" with a comment about never using the product is "never reached value".
- **Small numbers.** With a dozen churned accounts, one large account moves every share. Say how many records each figure rests on.
- **Survivor-only views.** Comparing churned accounts with nothing tells you little. Where possible, compare the same signals in retained accounts.
- **Blame.** The aim is to fix systems, not to grade individual CSMs. Keep names of CSMs out of the leadership summary unless the user asks.

## Ask before acting

The agent cleans, codes and summarises data the user provides. It asks before writing back to the CRM, changing reason fields or sharing the report beyond the people the user names.
