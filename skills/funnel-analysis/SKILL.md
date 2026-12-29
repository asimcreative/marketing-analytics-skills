---
name: funnel-analysis
description: Defines a conversion funnel with exact steps, counting unit and time window, computes step and overall conversion rates, and finds where and for whom people drop off without mistaking noise, traffic mix or tracking gaps for real change. Use when someone asks "where are we losing users", "build a signup funnel", "checkout drop-off", "why is conversion rate down", "funnel report", "funnel drop-off analysis", or wants to compare conversion by channel, device or campaign.
license: MIT
---

# Conversion Funnel Analysis: Find Where Users Drop Off

A funnel is a sequence of steps a person takes toward a goal, with a count at each step. It looks simple, and that is why it is so often wrong. The same data can show 4% or 12% conversion depending on whether you count sessions or people, and how long you let them take. This skill fixes those choices first, then reads the funnel.

## Decide the definition before looking at numbers

Ask the user and write down each choice. Change none of them after seeing results.

- **Goal.** One end event, such as `trial_started` or `purchase`.
- **Steps.** Three to six events, in order. Each must be a real event in the data, not a page you assume people see.
- **Unit.** People (users) or sessions. For a decision that takes days, such as a B2B trial, count people. For a single-visit checkout, sessions can be fine.
- **Order.** Strict (steps must happen in this order) or loose (each step happened at some point). Strict is usually right; loose hides loops.
- **Window.** How long a person has from step one to the goal: 30 minutes, 1 day, 7 days, 30 days. Pick from how long the decision really takes, not from the tool's default.
- **Entry.** Who counts at step one. "All visitors" and "visitors who reached the product page" answer different questions.
- **Exclusions.** Internal staff, test accounts, bots, existing customers if the funnel is for new ones.

## Compute it

For each step, record the count, conversion from the previous step, and conversion from step one.

```text
step                count   from previous   from start
product_viewed      20,000        -           100%
add_to_cart          3,000      15.0%          15.0%
checkout_started     1,800      60.0%           9.0%
payment_submitted    1,100      61.1%           5.5%
purchase             1,000      90.9%           5.0%
```

All numbers here are hypothetical. Read the largest absolute loss, not only the lowest rate: product to cart loses 17,000 people at 15%, while payment to purchase loses 100 at 90.9%. The 100 may still be worth fixing first if they are failed payments, since those people had already decided to buy.

## Is a change real?

Before saying "conversion dropped", check:

1. **Volume.** Small counts swing a lot. A step with 40 people that moves from 50% to 40% is four people. Show counts next to every rate.
2. **Tracking.** Did any event in the funnel change, break or get renamed in the period? Compare each step's raw count to a trusted source (orders in the shop admin, signups in the database). A sudden drop to near zero at one step is almost always a tracking issue.
3. **Mix.** Did traffic sources shift? A big cheap campaign brings many visitors who convert less, so the overall rate falls while every channel is stable. Split by channel before blaming the page.
4. **Calendar.** Compare with the same weekday pattern and season. A window that ends on a holiday is not comparable to an ordinary week.
5. **Incomplete windows.** A 7-day window applied to people who arrived yesterday has not finished. Exclude cohorts whose window is still open, or say clearly that recent numbers will rise.

## Break it down

Split the funnel by one dimension at a time: device, channel, new versus returning, country, landing page, plan. Look for the segment where one step is far below the others. Keep the segment big enough to mean something; ask the user what minimum count they will accept, and grey out segments below it.

## Turn drop-off into causes

The funnel says where people leave, not why. For the step with the biggest problem, suggest ways to learn why:

- Watch a sample of session recordings, if the user has them and consent allows.
- Look at error events at that step (`payment_failed`, form validation errors).
- Run a short on-page question for people who leave.
- Test the step on a real phone on a slow connection.

Then write a hypothesis the user can test: "Mobile users drop at shipping because the cost appears only at this step."

## Report

Lead with the one finding that matters, then the table, then the breakdown that supports it, then data caveats. State the definition choices at the bottom so the next reader can reproduce the numbers. The agent does not change the site or launch tests on its own; it recommends and waits for the user's decision.
