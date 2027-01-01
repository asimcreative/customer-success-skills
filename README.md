# Customer Success Skills: 17 agent skills for customer success managers: onboarding plans, health scores, QBRs, renewals, churn analysis and NRR

**Customer Success Skills is a free, open-source collection of 17 agent skills for customer success managers (CSMs): customer onboarding plans, success plans, customer health scores, QBRs, renewal reviews, churn analysis, churn interviews, NRR and GRR calculations and upsell conversations. Each skill is a SKILL.md file that teaches an AI agent what to ask first, the order of work, the traps and the checks for one real customer success task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/customer-success-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/customer-success-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/customer-success-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/customer-success-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/customer-success-skills --skill onboarding-plan-builder
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/customer-success-skills
/plugin install customer-success-skills@customer-success-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [account-segmentation-coverage](skills/account-segmentation-coverage/SKILL.md) | Sorts a customer base into service tiers such as high-touch, low-touch and digital or pooled coverage, sets what each tier gets and how often, sizes CSM books of business from the work each tier needs, and checks that no valuable or risky account falls through. |
| [at-risk-account-save-plan](skills/at-risk-account-save-plan/SKILL.md) | Diagnoses why a customer account is at risk of churning or downgrading and builds a save plan with the real cause, the people to involve, a recovery path with dated checkpoints and an honest call on whether the account can be saved. |
| [business-review-prep](skills/business-review-prep/SKILL.md) | Prepares a quarterly or executive business review that a senior customer will want to attend, built around their goals, value shown in their own numbers, honest issues, the plan for next period and a clear ask. |
| [churn-interview-guide](skills/churn-interview-guide/SKILL.md) | Plans and runs an interview with a customer who cancelled or downgraded, to learn the real sequence of events behind the decision rather than the polite reason on the cancellation form, and writes up findings the product and CS teams can use. |
| [churn-reason-analysis](skills/churn-reason-analysis/SKILL.md) | Analyses why customers cancel or downgrade across a set of accounts, by cleaning cancellation records, coding reasons into one set of categories, weighting by revenue, splitting by segment and tenure, and separating causes the team can change from those it cannot. |
| [customer-escalation-management](skills/customer-escalation-management/SKILL.md) | Runs a customer escalation from a CS seat, when a serious problem has reached senior people on either side, by naming one owner, writing a clear problem statement, coordinating support, product and engineering, sending regular updates and closing with a review. |
| [customer-feedback-loop](skills/customer-feedback-loop/SKILL.md) | Closes the loop on customer survey feedback such as NPS, CSAT or relationship surveys, by sorting responses, replying to each group in the right way and time, routing themes to product and support, and telling customers what changed. |
| [expansion-conversation-planner](skills/expansion-conversation-planner/SKILL.md) | Plans an expansion or upsell conversation with an existing customer, starting from evidence of a new need, checking the account is healthy enough to ask, finding the buyer for the new budget, and agreeing a hand-off with sales so the customer is not pitched twice. |
| [health-score-design](skills/health-score-design/SKILL.md) | Designs or audits a customer health score, choosing signals that really come before churn or growth, setting weights and thresholds from the team's own history, and testing whether red accounts churn more than green ones. |
| [kickoff-meeting-agenda](skills/kickoff-meeting-agenda/SKILL.md) | Prepares and runs a customer kickoff meeting after signing, with an agenda, the attendee list, the questions to confirm goals and scope, the decisions that must leave the room, and a follow-up recap. |
| [onboarding-plan-builder](skills/onboarding-plan-builder/SKILL.md) | Builds a customer onboarding plan from contract to first value, with phases, milestones, owners on both sides, dependencies, dates worked backwards from a go-live, and a weekly status format that shows slippage early. |
| [product-adoption-review](skills/product-adoption-review/SKILL.md) | Reviews how a customer account is really using the product, finds the gap between licensed and active use, ties low adoption to causes, and picks a small set of adoption plays with a way to measure each. |
| [renewal-readiness-review](skills/renewal-readiness-review/SKILL.md) | Reviews an upcoming customer renewal well before the date, checking contract terms and notice periods, value delivered, the decision makers, risks and the likely price, then builds a dated renewal plan and an honest forecast. |
| [retention-metrics-calculator](skills/retention-metrics-calculator/SKILL.md) | Calculates customer retention metrics correctly from account and revenue data, including logo churn, gross revenue retention, net revenue retention, monthly to annual conversion and cohort retention, with the definition written next to each number so results can be compared. |
| [sales-to-cs-handoff](skills/sales-to-cs-handoff/SKILL.md) | Runs the handover of a newly signed customer from the sales rep to the customer success manager, so the CSM learns what was promised, why the customer bought, who matters and what could go wrong before the first call. |
| [stakeholder-mapping](skills/stakeholder-mapping/SKILL.md) | Maps the people in a customer account by role, influence and stance, finds where the account depends on one person, and plans how to meet more of them, including what to do when a champion leaves or a new executive arrives. |
| [success-plan-outcomes](skills/success-plan-outcomes/SKILL.md) | Writes a customer success plan around the business outcomes the customer bought for, with a baseline, a target, how the number is measured, the steps on both sides and review dates, so value can be shown at renewal. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| A new customer just signed. What goes in the onboarding plan and who does what? | [onboarding-plan-builder](skills/onboarding-plan-builder/SKILL.md) |
| Our health score said green and the customer cancelled anyway. | [health-score-design](skills/health-score-design/SKILL.md) |
| A big customer just told me they might not renew. What do I do this week? | [at-risk-account-save-plan](skills/at-risk-account-save-plan/SKILL.md) |
| I have a QBR next week and the sponsor keeps skipping them. | [business-review-prep](skills/business-review-prep/SKILL.md) |
| Everyone says customers leave because of price. I don't believe it. | [churn-reason-analysis](skills/churn-reason-analysis/SKILL.md) |
| Finance and CS give different churn numbers. How do I calculate NRR and GRR properly? | [retention-metrics-calculator](skills/retention-metrics-calculator/SKILL.md) |

## Who it is for

For customer success managers, account managers, onboarding specialists, founders who handle their own customers, and CS leaders who design the team's playbooks. You get skills that turn a sales handoff into a plan, measure value in the customer's own numbers, build a health score you can test against real churn, prepare renewals months ahead, learn honestly from lost customers and raise expansion only when the account is ready. The agent drafts and analyses; it asks before it sends a message, changes a record or offers terms to a customer.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the onboarding-plan-builder skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a customer health score and how do you build one?

A customer health score combines signals such as product use, outcomes reached, relationships, support issues and payment history into one rating that predicts whether an account will renew, shrink or grow. Build it from signals you can measure, then test it on past renewals: red accounts should have churned clearly more than green ones, or the score needs work.

### How do you calculate net revenue retention (NRR)?

NRR = (starting recurring revenue + expansion - churned revenue - contraction) / starting recurring revenue, using only customers who were there at the start of the period. Gross revenue retention (GRR) is the same without expansion, so GRR can never exceed 100% while NRR can. New customers are left out of both.

### How do you reduce customer churn?

Find the real causes first by coding cancellation reasons from notes and interviews, not the dropdown, and weighting them by revenue. Most controllable churn traces back to customers who never reached first value, value the buyer never saw, or a single champion who left, so the fixes are a sharper onboarding plan, regular value reviews and contact with more people in each account.

### What should a QBR cover in customer success?

A quarterly business review should cover the customer's goals, results against them in their own numbers, what helped and what did not, goals for the next period, a plan with owners, and the decisions you need from them. Usage charts belong only where they explain a result.

### How many accounts should a customer success manager handle?

There is no single right number, because it depends on account size, complexity and what each tier is promised. Estimate the hours each tier needs per account per year, multiply by the number of accounts and compare with the hours your CSMs really have for customer work.

### What questions should you ask in a churn interview?

Walk through the decision in time order: what they hoped for when buying, what worked, when they first had doubts and what happened then, what alternatives they looked at, who decided, and what one change would have made them stay. Do not defend the product or pitch during the call.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/customer-success-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
