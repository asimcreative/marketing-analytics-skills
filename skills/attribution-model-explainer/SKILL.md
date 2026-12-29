---
name: attribution-model-explainer
description: Explains what an attribution model (last click, first click, linear, time decay, position based, data-driven) can and cannot say about which channel caused a sale, compares models on the user's own data, and writes the limits plainly for decision makers. Use when someone asks "which channel gets credit", "last click vs data driven attribution", "multi-touch attribution", "why do ad platforms all claim the same sale", "is our attribution right", "marketing attribution model comparison", or wants to move budget based on attributed conversions.
license: MIT
---

# Marketing Attribution Models Explained: Last Click, First Click and Data-Driven

Attribution splits the credit for a conversion across the touchpoints a tool saw before it. That is all it does. It does not measure whether a channel caused the sale, and it cannot see touches the tool never recorded. This skill helps a user pick a model for a purpose, compare models on their data, and explain the limits before anyone moves budget.

## The common models in one line each

- **Last click:** all credit to the final tracked touch before the conversion. Favours channels that catch people already deciding, such as brand search and email.
- **First click:** all credit to the first tracked touch. Favours channels that introduce people, but the "first" touch is only the first one the tool saw.
- **Linear:** equal credit to every tracked touch.
- **Time decay:** more credit to touches closer to the conversion.
- **Position based:** fixed shares to the first and last touch, the rest spread across the middle. The exact split depends on the tool.
- **Data driven:** the tool estimates credit from patterns in converting and non-converting paths. It is still based on correlation in the tool's own data, and the method is usually not fully visible to the user.

Which models a tool offers, and its default, change over time. Check the current documentation before telling the user what their tool does.

## What no attribution model sees

Say these plainly every time, because they decide how much trust the numbers deserve:

- **Untracked touches.** Word of mouth, podcasts, offline events, a colleague's recommendation, a screenshot in a group chat. Many of these appear as direct or organic.
- **Cross-device journeys** where the person is not logged in.
- **Consent refusals and blockers.** Visits without consent may not be tracked, or may be modelled by the tool.
- **View-through effects** of ads seen but not clicked, unless the platform reports them, and then only inside that platform.
- **Lookback limits.** Touches older than the tool's window are dropped.
- **Cause.** A person who was going to buy anyway still produces a path. Attribution gives credit to that path. Only an experiment, such as a holdout, can show what would have happened without the channel. See the incrementality-test-design skill.

## Why the platforms add up to more than the sales

Each ad platform counts conversions it can link to its own ads, using its own window and often counting views. Two platforms can both claim the same order. Summing platform-reported conversions almost always gives more than the real order count. Use one neutral source (the analytics tool or the order database) for the total, and treat platform numbers as each platform's own view.

## Compare models on the user's data

1. Export conversions by channel under two or three models for the same period and the same conversion event.
2. Check that each model's column adds up to the same total number of conversions. Models only move credit around; if the totals differ, the exports used different events, dates or filters, and the comparison is not valid yet.
3. Lay them side by side with the share of total each channel gets.
4. Look at which channels move most between models. A channel that is large under first click and small under last click introduces people but rarely closes. Cutting it on last-click numbers may hurt later sales.
5. Note channels that are stable across models. Their relative size is less sensitive to the choice.

```text
channel        last click   first click   linear    (hypothetical shares)
brand search      38%          12%         24%
paid social       10%          30%         19%
email             22%           6%         15%
organic           20%          32%         27%
other             10%          20%         15%
```

## Picking a model for a purpose

- To judge which channels close: last click is a reasonable view, labelled as such.
- To see which channels start journeys: first click, with the warning about untracked first touches.
- For a single everyday report: one consistent model, named on the report, kept for the whole year so trends compare.
- For big budget moves: no model alone. Combine attribution with an incrementality test, and with the self-reported answers from customers if the user collects them.

## How to word the limits for a manager

Write a short note the user can paste into a report:

```text
These numbers show how our analytics tool shares credit for conversions among
the visits it recorded, using the <model> model and a <N>-day window. They do not
show what would happen if we stopped a channel. Word of mouth, offline activity
and visits without consent are partly or fully missing. Before large budget
changes we test with a holdout.
```

## Ask before acting

The agent may recommend a change of reporting model or a test. It does not change attribution settings in an analytics or ad account, and does not move budget, without the user's OK. Changing the model in some tools restates past data, so the user should know that before agreeing.
