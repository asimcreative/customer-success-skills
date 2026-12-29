---
name: health-score-design
description: Designs or audits a customer health score, choosing signals that really come before churn or growth, setting weights and thresholds from the team's own history, and testing whether red accounts churn more than green ones. Use when someone asks "how to build a customer health score", "health score formula", "which metrics predict churn", "our health score is always green", "red yellow green account scoring", "customer health score template", "churn prediction signals", "health score metrics", or wants to rebuild a score nobody trusts.
license: MIT
---

# Customer Health Score Design and Testing

A health score is a forecast: it claims that accounts marked red are more likely to leave or shrink than accounts marked green. Most scores are never tested against that claim, so they drift into a colour that reflects how the CSM feels. This skill builds a score from signals the user can measure and then checks it against what really happened to past accounts.

## Decide what the score predicts

Ask the user to pick one target, because a score that tries to predict everything predicts nothing.

- Logo churn at renewal (the customer leaves).
- Gross revenue loss (churn plus downgrades).
- Expansion (the customer buys more).

Most teams start with churn or downgrade at renewal. Write down the prediction window too: "risk of not renewing at the next renewal date" or "risk of downgrade within 90 days".

## Candidate signals

List what the user can actually pull, per account, with dates. Group them so one kind of signal does not dominate.

```text
Group             Example signals                                  Source to confirm
Product use       active users / licensed seats, key feature used,  product analytics
                  logins trend over last 8 weeks
Outcomes          success plan checkpoint met or missed             success plan
Relationship      champion still in role, exec sponsor met in 6 mo, CRM, CSM notes
                  number of engaged contacts
Support           open high-priority tickets, ticket trend,         help desk
                  reopened tickets
Commercial        overdue invoices, discount at risk, budget cut    billing, CSM notes
                  mentioned
Sentiment         survey score, tone in last business review        survey tool, notes
```

Prefer trends to snapshots. Usage falling from 80 active users to 40 says more than a single reading of 40.

Be careful with signals the CSM enters by hand. They are useful but biased; keep them to one part of the score and say so.

## Test signals against history

Before setting weights, check which signals separated renewed accounts from churned ones in the past. Ask the user for a list of accounts that reached a renewal date in a past period, with the outcome and the signal values from a few months before renewal.

For each signal, compare the churn rate in accounts where the signal was bad versus good:

```text
Signal: active seat share below half, measured 90 days before renewal
                         Accounts   Churned   Churn rate
Signal bad                   40        12        30%
Signal good                 160        16        10%
```

These numbers are hypothetical: 12 / 40 = 30% and 16 / 160 = 10%. Use the signal values as they were at that point in time, not today's. A churned account's usage today is zero, so reading current values makes every usage signal look perfect. A signal is worth keeping when the bad group churns clearly more than the good group, and the group is big enough to trust. With only a handful of churned accounts, treat every finding as a hint, not a rule, and tell the user that.

Two more checks keep the history honest. First, compare within segments: small accounts may both use less and churn more, so a usage signal can look strong across the whole book and add nothing inside a segment. Second, set aside losses the score could never predict, such as a customer acquired by a company with its own tool, and count them separately, or they blur every signal.

Watch for signals that are really the outcome in disguise, such as "customer asked for cancellation terms". They predict perfectly but arrive too late to act on. Keep them as alerts, outside the score.

## Build the score

Keep it simple enough that a CSM can explain any account's score in one sentence.

1. Turn each signal into points: for example 0 (bad), 1 (watch), 2 (good), with thresholds taken from the history check.
2. Weight groups by how well they separated outcomes. If the history is thin, start with equal weights and say so.
3. Sum to a score, then map to colours with cut-offs the team agrees. Aim for red to be a minority of accounts. If half the book is red, the colour has stopped meaning anything.
4. Add overrides for known events: champion left, acquisition, the customer's own layoffs. An override should name who set it and expire on a date.

Show the formula in plain words next to every score: "Red because seat use fell below half and the champion left in March."

## Check the score keeps working

- Each quarter, compare predicted colour with outcomes for accounts that reached renewal. Red should churn clearly more than green. If it does not, the score needs work.
- Track how often red accounts were acted on. A score nobody acts on is decoration.
- Watch for segments where the score fails, such as very small accounts with little usage data. Use a different, simpler rule for them rather than forcing one model.
- Record every change to the formula with the date, so trends across the change are not misread.

## Traps

- **Everything green.** Thresholds set by guesswork are usually too gentle. Use the history.
- **Too many inputs.** Twenty signals hide which ones matter and make the score impossible to explain.
- **Usage counts without context.** Logins do not equal value. Prefer the action that delivers the outcome (reports sent, tickets resolved in the tool).
- **Score as a target.** If CSMs are judged on keeping accounts green, the hand-entered signals turn green. Judge on retention, not on colour.

## Before changing anything

The agent can compute signal tables, propose weights and draft the definition. It never edits scores, fields or automations in the user's CRM or customer success platform without the user's explicit OK, and it asks before sharing account data outside the tools the user named.
