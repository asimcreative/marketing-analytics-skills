---
name: cohort-retention-analysis
description: Groups customers by when and through which channel or campaign they were acquired, then tracks retention, repeat purchase and gross profit per cohort over time, so channel quality is judged on what customers do after the first sale and on CAC payback. Use when someone asks "which channel brings customers who stay", "cohort analysis", "retention by acquisition source", "are discount customers worse", "LTV by channel", "CAC payback by channel", or wants to judge campaigns on more than first-order cost.
license: MIT
---

# Cohort Retention Analysis by Acquisition Channel: Repeat Rate, LTV and Payback

A channel that brings cheap first orders can still be a poor channel if those customers never come back. Cohort analysis groups customers who started at the same time, or through the same source, and follows them forward. It is the honest way to compare acquisition quality, and it is easy to get wrong in ways that flatter the newest cohorts.

## Define the cohort and the outcome

Agree each of these with the user and write it at the top of the analysis.

- **Cohort key.** Usually the month of first purchase or signup. Optionally split by acquisition channel, campaign, first product or first-order discount.
- **Where acquisition source comes from.** The first-touch or last-touch channel recorded at signup, a self-reported answer, or the campaign code used. Each gives a different picture; say which.
- **Outcome.** One of: still active (subscription), made another purchase, cumulative revenue, cumulative gross profit. Gross profit is the best basis for spending decisions if finance can supply margins.
- **Period.** Week or month since the cohort started. Period 0 is the start.
- **Active rule.** For subscriptions, "paid in this period". For shops, "ordered at least once in this period" or "ordered at least once by this period" (cumulative). These curves look very different. Pick one.

## Build the table

Rows are cohorts, columns are periods since start, cells are the share of the starting customers who meet the outcome rule, or the average revenue per starting customer.

```text
Hypothetical: share of customers who ordered again by month N (cumulative)
cohort     start   M1     M2     M3     M6
2026-01     800   12%    18%    22%    29%
2026-02     760   11%    17%    21%     -
2026-03     900    9%    14%     -      -
```

The blanks are not zeros. Those cohorts are too young. Averaging the columns without handling blanks makes recent periods look better or worse depending on mix.

## Split by channel

Repeat the table with the cohort split by acquisition channel. Then compare at a fixed age, for example "share who reordered by month 3" or "gross profit per customer by month 6". Put acquisition cost next to it:

```text
Hypothetical, month-6 view
channel        customers   CAC    gross profit per customer by M6
paid social        420      55               48
search             380      70               92
referral           150      20               85
discount site      300      30               22
```

Here paid social looks cheap on CAC (55) but has earned only 48 of gross profit per customer by month 6, so it has not paid back; the discount site is further behind (30 against 22). Search costs more (70) and has paid back (92). Referral pays back fastest, but on the smallest count. Small channels need care: 150 customers can swing a lot from one month to the next. Show counts and avoid ranking channels whose difference is within normal variation.

## Traps

- **Survivor bias in "average customer value".** Averaging only customers who are still active ignores those who left. Always divide by the starting count.
- **Mixing calendar months and cohort age.** A spike in December lifts every cohort's cell for that calendar month, at a different age for each. Read diagonals to see calendar effects.
- **Changing channel definitions.** If the tracking or UTM convention changed mid-year, older cohorts may be assigned differently. Note the date.
- **Refunds and chargebacks.** Remove them from revenue or the early months look too good.
- **Discount cohorts.** Customers acquired with a big first-order discount often behave differently. Split by first-order discount when the business uses heavy promotions.
- **Projected LTV.** If the user wants lifetime value beyond the observed months, any projection is an estimate based on assumptions. Show the observed part and the projected part separately, and state the assumption.

## Reading the result

Answer in this order: which channels produce customers who return or pay back, by when, at what acquisition cost, and how confident we are given the counts. Then suggest decisions as options, not orders: shift some budget, change the offer used to acquire, or keep collecting data for two more months before deciding.

## Data and permission

Cohort work usually needs customer-level data from the billing system or the data warehouse. Ask the user for an export with internal IDs only, not names or emails. The agent reads and analyses; it does not write back to the customer database, create audiences in ad platforms or move budget without the user's OK.
