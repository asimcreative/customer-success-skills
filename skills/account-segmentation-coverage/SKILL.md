---
name: account-segmentation-coverage
description: Sorts a customer base into service tiers such as high-touch, low-touch and digital or pooled coverage, sets what each tier gets and how often, sizes CSM books of business from the work each tier needs, and checks that no valuable or risky account falls through. Use when someone asks "how to segment customers for customer success", "tech touch vs high touch", "how many accounts per CSM", "CSM book of business", "CSM capacity planning", "digital customer success program", "pooled CSM model", "customer success coverage model", or is redesigning how the team covers accounts.
license: MIT
---

# Customer Segmentation and CSM Coverage Model

No team can give every customer a dedicated person. A coverage model decides who gets what, so that effort goes where it changes outcomes and nobody is forgotten. This skill builds tiers from the user's own data, defines what each tier receives, and sizes the workload so CSMs are not quietly carrying impossible books.

## Gather the inputs

Ask the user for an account list with:

- Recurring revenue per account and its trend.
- Plan or product, company size, industry, region.
- Growth potential: room to expand, as the user's team judges it.
- Complexity: number of integrations, users, teams, custom terms.
- Current health and renewal date.
- Current CSM, if any.

Also ask how many CSMs there are, their hours available for customer work after internal meetings, and what tools exist for digital programs (in-app messages, email journeys, webinars, community).

## Choose the segmentation basis

Revenue alone is the usual starting point, but it misses accounts that are small today with large potential, and large accounts that run themselves. Use a small matrix:

```text
                     Low complexity          High complexity
High value/potential Tier 2: assigned, lighter  Tier 1: assigned, high touch
Low value/potential  Tier 4: digital program    Tier 3: pooled team
```

Set the thresholds from the user's data, for example by looking at where revenue clusters, not from figures copied from another company. Add rules for exceptions: strategic logos, new accounts in onboarding, accounts in a save plan. Exceptions should be few and reviewed each quarter.

## Define what each tier gets

Write it as a service menu, so customers in the same tier get the same experience and CSMs know what is expected.

```text
| Tier | Owner | Onboarding | Regular contact | Business review | Renewal handling |
|------|-------|------------|-----------------|-----------------|------------------|
| 1 | Named CSM | Hands-on, dedicated plan | Every 2 to 4 weeks | Each quarter | CSM-led, months ahead |
| 2 | Named CSM | Guided, templated plan | Monthly or as triggered | Twice a year | CSM-led |
| 3 | Pooled team | Webinar plus office hours | When triggered by signals | On request | Team queue |
| 4 | Digital | In-app and email journey | Automated, signal-based | None | Automated reminders, human on risk |
```

The cadences above are a hypothetical example for the user to change. The point is that each tier is written down.

## Size the books

Estimate hours, do not copy a ratio.

1. For each tier, list the recurring activities and the hours each takes per account per year: check-ins, business reviews, renewal work, internal prep, escalations.
2. Multiply by the number of accounts in that tier.
3. Compare with the hours CSMs really have. Remove time for training, internal meetings, admin and leave.

```text
Example (hypothetical)
Tier 1: 30 hours per account per year x 40 accounts   = 1,200 hours
Tier 2: 10 hours per account per year x 150 accounts  = 1,500 hours
Available per CSM: about 1,100 customer hours a year
CSMs needed for tiers 1 and 2: 2,700 / 1,100 = about 2.5
```

Round up, not down: about 2.5 means three people, or a lighter menu for two and a half. Tiers 3 and 4 still need pooled hours for triggered work on top of this. If the hours do not fit, the options are more people, a lighter service menu, or moving accounts down a tier. Show the user the trade-off instead of choosing for them.

## Make digital coverage real

The lowest tier is not "no coverage". It needs:

- Signals that trigger human help: usage drop, payment failure, a high-value expansion signal, a low survey score.
- A named team that handles those triggers, with a response time.
- Content that answers the common questions in onboarding and renewal.
- A report showing retention for the tier, so its results are visible.

## Check the model

- Every account has an owner or a program; none is in no tier.
- High-value accounts with high churn risk are not sitting in the digital tier.
- Accounts move between tiers by rule, at set review points, not by request.
- Retention by tier is tracked. If a tier retains much worse, the service menu for it may be too thin.

## Changing coverage for customers

Moving an account from a named CSM to a pooled team is a change customers notice. Plan a short message explaining who to contact now and what stays the same. The agent drafts tiers, menus, sizing and messages; it never reassigns accounts in the CRM or emails customers about changes without the user's explicit OK.
