---
name: kpi-definition-sheet
description: Writes precise definitions for marketing metrics such as CAC, ROAS, ROI, conversion rate, cost per lead, MQL, LTV and payback period, with the formula, data source, inclusions, time rules and edge cases, so two people computing the same metric get the same number. Use when someone asks "how do we calculate CAC", "what counts as a lead", "ROAS vs ROI", "break-even ROAS", "blended CAC vs paid CAC", "our numbers don't match between teams", "define our KPIs", or is setting marketing targets.
license: MIT
---

# Marketing KPI Definitions: CAC, ROAS, ROI, LTV and Payback Formulas

When marketing and finance argue about a number, they are usually computing two different things under one name. "Conversion rate" can mean orders per session, orders per user, or trials per signup. A definition sheet ends that argument before it starts. This skill writes one entry per metric, with every choice that changes the result made explicit and signed off by an owner.

## The fields of an entry

```text
Name:            the exact label used in reports
Question:        what this tells us, in one sentence
Formula:         numerator / denominator, in words and in field names
Numerator:       what is counted, from which source table or tool
Denominator:     what is counted, from which source
Includes:        channels, products, regions, customer types inside scope
Excludes:        refunds, internal accounts, test orders, existing customers...
Time rule:       which date assigns an item to a period (order date, payment date, lead created date); time zone
Window:          for anything that links two events, the allowed gap
Grain:           daily / weekly / monthly; whether it may be summed across periods
Direction:       is higher better or lower better
Owner:           who decides changes to this definition
Version / date:  when this version took effect
```

## Metrics that are often defined badly

Use these as prompts. The user decides each choice; the agent's job is to make sure the choice is written down.

**Conversion rate.** Pick the unit (sessions, users, visitors who reached a page) and the event. Rates computed on sessions and on users are not comparable. Say which.

**Cost per lead.** What is a lead: any form fill, a form fill with a work email, a lead accepted by sales? Duplicates within how many days count once? Is spam removed before counting?

**Customer acquisition cost (CAC).** Decide what costs are in. Paid media only gives a "paid CAC". Adding salaries, tools and agency fees gives a "fully loaded CAC". Both are useful; they must have different names. Decide whether the denominator is all new customers or only those from paid channels. Dividing paid spend by all new customers, including organic and referral, makes paid look cheaper than it is.

**Return on ad spend (ROAS).** Revenue attributed to ads divided by ad spend. Write which revenue (gross, after discounts, after refunds, after tax), which attribution model and window, and whose attribution (the ad platform's or the analytics tool's). ROAS is not profit. A ROAS above 1 can still lose money once product costs, shipping and fees are counted.

**Return on investment (ROI).** Gross profit earned from the activity, minus the cost of the activity, divided by that cost. Needs a margin figure from finance. Do not call ROAS "ROI".

**Payback period.** Months until gross profit from a cohort of new customers covers the cost of acquiring them. Needs a retention or revenue-per-month curve per cohort, and a margin, not revenue alone.

**MQL, SQL and similar stages.** Write the exact rule (score threshold, fields required, who accepts it) and the date the rule began. Lead stage rules change often; a chart that spans a rule change needs a note on it.

**Lifetime value (LTV).** Say whether it is revenue or gross profit, over what horizon, and whether it is measured from real cohorts or projected by a formula. A projected value should be labelled as an estimate.

## Edge cases to settle

- Refunds and cancellations: removed from the period they happened in, or from the period of the original sale?
- Currency: converted at which rate, on which date?
- Free trials that convert later: counted when they start or when they pay?
- Partial periods: is the current month shown, and labelled?
- Ratios across periods: never average weekly rates to get a monthly rate. Recompute from monthly numerator and denominator.

## Worked example

Hypothetical numbers. In a month, paid media spend is 20,000. New paying customers are 250, of whom 160 came through paid channels by the agreed attribution rule. Salaries and tools for the acquisition team are 15,000.

- Paid CAC = 20,000 / 160 = 125.
- Blended paid-spend CAC = 20,000 / 250 = 80. This mixes in organic customers; label it clearly or leave it out.
- Fully loaded CAC = (20,000 + 15,000) / 250 = 140.

Three correct numbers, three different names. Reports that only say "CAC" are where the confusion starts.

A second hypothetical, for ROAS and ROI. Spend is 10,000 and attributed revenue is 30,000, so ROAS = 30,000 / 10,000 = 3. If gross margin after product, shipping and payment costs is 30%, gross profit is 9,000, and ROI = (9,000 - 10,000) / 10,000 = -10%. The campaign loses money at a ROAS of 3. Break-even ROAS is 1 divided by the margin: 1 / 0.30 ≈ 3.33. Ask finance for the margin; do not assume one.

## Getting sign-off

Draft the sheet, then send each entry to its owner for approval through the user. The agent does not change definitions in shared reports or data models without the user's OK, because a silent change breaks comparisons with every past period. When a definition does change, keep the old version in the sheet with its end date.
