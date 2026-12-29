---
name: customer-feedback-loop
description: Closes the loop on customer survey feedback such as NPS, CSAT or relationship surveys, by sorting responses, replying to each group in the right way and time, routing themes to product and support, and telling customers what changed. Use when someone asks "how to follow up on NPS detractors", "close the loop on survey feedback", "respond to customer survey comments", "NPS follow-up email", "what to do with CSAT results", "how to respond to NPS comments", "reply to a detractor", "closed loop feedback process", or has a batch of survey responses and no plan.
license: MIT
---

# Close the Loop on NPS and CSAT Feedback

A survey score with no follow-up teaches customers that answering is pointless, and the next survey gets fewer replies. The value of a survey is in the comments and in what the team does about them. This skill turns a batch of responses into replies, routed issues and a short report, and makes sure customers hear back.

## Know the survey

Ask the user:

- Which survey: a recommendation question (the 0 to 10 "how likely are you to recommend" scale), a satisfaction score after an interaction, or a longer relationship survey.
- Who answered: admins, end users, executives. A low score from the sponsor matters more for renewal than one from a casual user.
- What promises the survey made, such as "we read every response". Those promises must be kept.
- Who owns each kind of follow-up: CSM, support lead, product manager.

For the 0 to 10 question, the common grouping is 0 to 6 detractors, 7 to 8 passives, 9 to 10 promoters, and the score is the percent of promoters minus the percent of detractors. The result is a whole number from -100 to 100, not a percentage: 50% promoters and 20% detractors gives a score of 30. Passives count in the total but not in the score, so moving a passive to promoter raises it. Use the grouping the user's company uses if it differs.

## Triage the responses

Sort every response into one of these lanes before writing a reply.

```text
Lane                     Trigger                                         Reply within    Owner
Urgent                   Low score plus a serious issue, a sponsor,     1 working day   CSM, with manager
                         or words like cancel, leave, contract
Low score                Score in the detractor range, or negative text  a few days      CSM
Neutral                  Middle scores, or mixed comment                 a week          CSM or tech-touch email
Positive                 High score                                      a week          CSM
Product idea             Any score, feature request in the comment      log, then reply Product, via CSM
Support issue            Any score, describes a broken thing             same as support Support
```

The reply times above are a starting point; agree real ones with the user. One response can sit in two lanes; reply once, then route the rest internally.

## Write the replies

Keep replies personal and short. A detractor reply that reads like a template makes things worse.

- **Low score:** thank them, name the specific issue they raised, say what you will do or ask one question to understand it, offer a call. Do not argue with the score.
- **Neutral:** ask what would make it better. Middle scores often have one fixable thing behind them.
- **Positive:** thank them and, only if the user's company does this and the relationship allows, ask whether they would be open to a case study or a review. Never make that a condition of anything, never offer a reward for a positive review, and follow the review site's own rules on asking for reviews.
- **No comment, low score:** a short note asking what drove the score is fine; one note, not a chase.

Example for a low score with a comment about slow reports:

```text
Hi [name], thank you for the honest score. You mentioned reports taking too long to load. I would like to understand which reports and when, so I can take it to our product team with real detail. Do you have 15 minutes this week? If email is easier, a reply with one example is plenty.
```

## Route the themes

Group comments by theme (onboarding, a feature, reliability, support, price, a specific integration). For each theme, record the count, the revenue of the accounts behind it, and two or three representative quotes. Send product ideas to the product team in the format they accept, with the customer and account named so they can follow up. Send support issues to support as tickets, not as survey notes.

## Tell customers what changed

This is the step most teams skip. When a theme leads to a change (a fix, a new help article, a process change), tell the customers who raised it. A short message, "you told us X, we did Y", earns more trust than the original reply.

## The report

```text
Survey:       [name], [period], [responses] from [accounts], response rate [x]
Score:        [value] (previous [value]), groups [promoters / passives / detractors]
Urgent cases: [count], status of each
Top themes:   [theme] - [count] - [revenue] - [action and owner]
Closed loops: [count of customers told about a change]
```

Report the response rate and the count behind every figure. A score change on a small number of responses may be noise; say so.

## Traps

- **Chasing the score.** Asking customers for a high score, or excluding unhappy users from the survey, ruins the data.
- **Only the number.** Comments are where the actions are.
- **Slow follow-up on urgent cases.** A detractor who hears back in a month has often already started looking elsewhere.
- **Survey fatigue.** Sending surveys too often lowers response rates. Ask the user about the schedule.

## Ask before acting

The agent sorts responses and drafts replies and reports. It never sends replies, creates tickets, or contacts customers without the user's explicit OK, and it respects each customer's contact preferences and the user's consent and anti-spam rules.
