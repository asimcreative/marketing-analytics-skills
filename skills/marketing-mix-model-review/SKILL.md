---
name: marketing-mix-model-review
description: Checks whether a business has the data for a marketing mix model, sets up the weekly input table, and reviews any model's results (channel contributions, saturation, adstock carryover, response curves, recommended budget) for the warning signs that make them unsafe to act on. Use when someone asks "should we build a marketing mix model", "MMM", "media mix modelling", "is this MMM result trustworthy", "how to read response curves", "budget optimiser says cut search", or receives a model from a vendor or agency.
license: MIT
---

# Marketing Mix Modeling (MMM): Readiness Check and Results Review

A marketing mix model (MMM) is a statistical model that relates weekly or daily sales to spend in each channel plus other factors such as price, seasonality and promotions. It does not need user-level tracking, which makes it attractive as cookies and consent limit attribution. It also has many ways to produce confident numbers that are wrong. This skill helps the user decide if they are ready for one and how to judge one they already have.

## Is the business ready?

Ask about each point. Several "no" answers mean an MMM is likely to mislead.

- **History.** Enough weekly data to see each season more than once; two or more years is a common recommendation so the model can separate seasonality from media effects. Check the guidance of the modelling tool or method the user plans to use. Less can work but with wider uncertainty.
- **Variation.** Spend in each channel must have gone up and down independently over time. If every channel rose and fell together, the model cannot tell them apart.
- **Spend size.** Channels with tiny spend usually get unreliable estimates. Group them.
- **Outcome.** A trusted weekly sales, orders or leads series from the business's own system, not from an ad platform.
- **Other drivers.** Records of price changes, promotions, stock-outs, distribution changes, product launches, competitor events if known, and big external shocks. Leaving out a real driver pushes its effect onto media that happened to move at the same time.

## Input table

```text
week_start | outcome (orders) | spend_search | spend_social | spend_tv | spend_other | price_index | promo_flag | holiday_flag | stock_issue_flag | notes
2025-01-06 |      ...         |     ...      |     ...      |   ...    |    ...      |    ...      |    0/1     |     0/1      |       0/1        |
```

Spend should be by the week it ran, not the week it was invoiced. Use impressions or other exposure measures for channels where spend is a poor proxy, if the data exists.

## Concepts to explain to the user

- **Carryover (adstock).** Some media keep working after the spend stops; the model spreads each week's effect forward.
- **Saturation.** Each extra unit of spend in a channel brings less than the last. The response curve shows this.
- **Baseline.** Sales the model says would happen with no media at all. A very large or very small baseline is worth questioning.
- **Contribution and ROI by channel.** The model's estimate of sales due to each channel, and that divided by spend. Each comes with uncertainty.

## Warning signs in a result

Go through these with any model, whoever built it:

- No uncertainty shown. Each channel's contribution should have a range. If ranges are wide and overlap, the ranking of channels is not settled.
- Results that change a lot when a few weeks are removed or the model is refit with a small change. Ask for a stability check.
- Poor fit on weeks held out from training. A model that only fits the data it learned from has not shown it can predict.
- A channel with near-zero spend history getting a large ROI.
- Carryover or saturation settings that look implausible for the channel, such as search effects lasting months.
- Budget recommendations far outside the range of spend ever observed. The model has no evidence there; the curve is extrapolated.
- Contributions that match the vendor's own channel suspiciously well. Ask who built it and with what assumptions.

## Calibrate with experiments

The strongest models are checked against incrementality tests. If a geo or holdout test measured a channel's lift, compare it with the model's estimate for the same period. Large disagreement means one of them is wrong; the test is usually the firmer evidence. Some modelling approaches let tests inform the model directly. Plan tests for the channels with the biggest spend and the widest uncertainty.

## Turning it into decisions

Treat budget recommendations as hypotheses. A careful path:

1. Move budget in steps within the observed spend range.
2. Run a test on the channel the model says to cut or grow most.
3. Refit the model after the change with the new data.
4. Keep attribution and self-reported data as cross-checks.

## Ask before acting

The agent can prepare data, review a model and explain it. Building a model may involve sending business data to a third party; confirm the user is allowed to share it. The agent does not move budget or change campaigns on the model's recommendation without the user's explicit OK, and it reminds the user that a model is an estimate, not a measurement.
