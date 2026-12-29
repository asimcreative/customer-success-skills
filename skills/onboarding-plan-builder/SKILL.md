---
name: onboarding-plan-builder
description: Builds a customer onboarding plan from contract to first value, with phases, milestones, owners on both sides, dependencies, dates worked backwards from a go-live, and a weekly status format that shows slippage early. Use when someone asks for a "customer onboarding plan", "implementation plan template", "onboarding timeline", "time to value plan", "onboarding checklist for a new client", "SaaS customer onboarding process", "reduce time to value", "go-live plan", or says onboarding keeps dragging and nobody knows what is next.
license: MIT
---

# Customer Onboarding Plan Builder

An onboarding plan answers four questions for both sides: what happens next, who does it, by when, and what it is waiting on. The aim is not a finished setup; it is the first moment the customer gets the result they bought. This skill builds that plan and a way to keep it honest.

## Start from the first value moment

Before listing tasks, define the moment onboarding is for. Ask the user:

- What will the customer be able to do, or see, that they could not before? Example: "The support team answers tickets in the new tool and the old inbox is switched off."
- How will both sides know it happened? A report, a count, a live process, a signed acceptance.
- What date does the customer care about, and why? A budget review, a season, a contract ending with the old vendor.

Write this as one sentence at the top of the plan. Every task below must move toward it. Tasks that do not (nice-to-have settings, extra integrations) go in a later phase.

## Plan structure

Most onboardings fit four phases. Rename them to fit the product.

1. **Set up.** Access, accounts, single sign-on, permissions, data import, core configuration.
2. **Connect.** Integrations with the customer's other systems, test data flowing end to end.
3. **Enable.** Training for admins and end users, internal launch message, help resources.
4. **Go live and confirm value.** Real usage begins, old process retired, first value measured and agreed.

For each task, record:

```text
| # | Task | Owner (name, side) | Depends on | Start | Due | Status |
|---|------|--------------------|------------|-------|-----|--------|
| 1 | Send admin invite | Vendor: CSM | Signed order | Wk 1 | Wk 1 | Done |
| 2 | Approve SSO config | Customer: IT lead | 1 | Wk 1 | Wk 2 | At risk |
```

Owners are people, not teams. "Customer IT" never does anything; "Priya, IT lead" does.

## Working the dates

- Work backwards from the first value date. Put the go-live in, then training, then integration testing, then setup.
- Mark every customer-side task that the vendor cannot do for them. These are where plans slip, so give them buffer.
- Ask how many hours a week the customer's project owner really has. A plan that assumes a full-time admin when the admin has two hours a week is fiction.
- Leave one buffer week before the go-live for things nobody predicted.
- If the dates do not fit, say so to the user now. Shrinking scope for phase one is usually better than promising a date that will be missed.

## Weekly status

A short status each week keeps both sides honest and gives the CSM a record if things go wrong.

```text
Onboarding status, week [n] of [planned total]
Overall: On track / At risk / Off track
First value target: [date]  (changed? from [old date], because [reason])

Done this week:
- ...
Next week:
- ... (owner)
Blocked or at risk:
- [task] waiting on [who] since [date]. Impact: [what moves if not cleared by date]
Decisions needed:
- ...
```

Use "at risk" when a dependency is late but recoverable, and "off track" when the first value date will move unless something changes. Moving a status straight from on track to off track without an at-risk week usually means the status was not honest.

## Traps

- **Training before data.** Users trained on an empty system forget everything by the time it is ready. Train close to go-live, with their own data where possible.
- **Done means configured.** Setup is not value. Do not close onboarding until the first value moment has happened and the customer agrees it did.
- **Silent customer tasks.** If a customer task has had no movement for a week, ask about it directly rather than waiting for the status call.
- **Scope creep in phase one.** New requests are fine; put them in a later phase with the customer's agreement, and write that down.
- **One contact only.** If the project owner leaves or goes on leave, the plan stops. Name a backup on the customer side.
- **Plan lives only with the vendor.** Share it in a place the customer can see and edit, or at least send it every week.

## Escalating a stalled onboarding

When a customer dependency has blocked progress for two status cycles, help the user write a short note to the customer's sponsor. State the goal, the blocker, the impact on the date, and one clear ask. Keep blame out of it. The agent drafts the note; the user decides whether to send it and to whom.

## Closing onboarding

Onboarding is complete when:

- The first value moment happened and was measured.
- The customer's project owner confirmed it in writing (an email is enough).
- Open items are moved to the ongoing success plan with owners.
- The account moves to its normal engagement rhythm.

Ask the user's OK before sending any status update, escalation or closing message, and before changing records in their systems.
