---
name: incrementality-test-design
description: Designs a holdout, geo or on/off test that measures how many extra conversions a channel or campaign really causes, with a written hypothesis, control group, test length, the smallest effect it can detect, and a readout that turns lift into cost per incremental conversion. Use when someone asks "is this channel actually working", "incrementality test", "lift test", "holdout group", "geo test", "conversion lift study", "would we get these sales anyway", or wants proof before raising or cutting ad spend.
license: MIT
---

# Incrementality Testing: Holdout and Geo Lift Test Design

Incrementality is the difference between what happened with a marketing activity and what would have happened without it. Attribution cannot measure that; a controlled test can. This skill plans a test that a sceptical finance lead would accept, and is honest when the user's volume is too small for any test to give a clear answer.

## The question in one sentence

Write it before anything else, with the user:

> "If we pause <channel or campaign> for <group> during <period>, how many fewer <conversions> do we get, compared with a similar group where it keeps running?"

If the user cannot name the conversion, the group and the period, the test is not ready.

## Choose the design

- **User-level holdout.** A random share of the audience is kept from seeing the activity: an email list, a retargeting audience, push notifications. Best when the platform supports a true random holdout. Check that the held-out people really receive nothing, including from other campaigns that target the same list.
- **Geo test.** Regions are split into test and control; the activity runs only in test regions. Works for broad media where users cannot be split. Regions must be similar in past trends, and sales must be measurable by region. People travel and see ads across borders, which shrinks the measured effect.
- **On/off over time.** The activity is paused for a period and compared with before and after. The weakest design, because seasonality, news and other campaigns change at the same time. Use only when nothing else is possible, and say so in the readout.
- **Platform lift studies.** Some ad platforms offer built-in lift measurement. They can be useful, but they are run and reported by the seller of the ads. Ask the user to read the method and treat the result as one input.

## Size and length

A test that is too small will say "no clear effect" whatever the truth is. Before launch, estimate what it can detect.

Collect from the user: the conversions per week in the groups, how much that number moves week to week, and the smallest lift they would act on. Then reason with them:

- The control group must be large enough that its own weekly noise is smaller than the effect they care about. If weekly conversions in a region jump around by 20% on their own, a 5% lift will not show in a short test.
- Longer tests reduce noise but add risk of outside events. Let the length come from the size estimate and the purchase delay, not from habit, and cover full weeks so weekday patterns balance.
- For user-level tests, a standard sample size calculation for two proportions applies. Use a trusted calculator or a statistics library and show the inputs. Do not invent a sample size.
- Include the delay between exposure and conversion. If people take ten days to buy, a two-week test sees little.

If the numbers show the test cannot detect the effect the user cares about, say so. Options: test a bigger change (full pause instead of a 20% cut), pool more regions, run longer, or accept that this channel cannot be measured this way right now.

## Plan sheet

```text
Hypothesis:        Pausing retargeting for a random 20% of site visitors reduces purchases by at least X%.
Design:            user-level holdout, random assignment by the ad platform audience split
Primary metric:    purchases per person in 21 days, from the order database (not the ad platform)
Guardrail metrics: revenue per person, unsubscribe rate
Groups:            80% exposed, 20% held out
Start / end:       <dates>, full weeks
Minimum effect:    the smallest lift that changes the budget decision: <agreed with user>
Readout:           difference in purchases per person, with an interval, and cost per extra purchase
Stop rules:        stop early only for a broken setup, not because results look good or bad
Owner:             <name>
```

## Traps that ruin tests

- **Peeking and stopping when it looks good.** Decide the length first and keep it.
- **Contaminated control.** Other campaigns, sales teams or partners still reach the control group.
- **Measuring with the platform's attributed conversions.** Use an outcome both groups share, from a source outside the platform.
- **Changing the creative or budget mid-test.**
- **Testing during an unusual period** such as a major sale, a product launch or a price change, unless that is the subject.

## Reading the result

Report the measured difference with its uncertainty range, not only a single number. Convert it into cost per incremental conversion: spend in the test group divided by the extra conversions. Compare that with the cost per conversion the platform reports; the gap shows how much the platform was crediting sales that would have happened anyway.

```text
Hypothetical readout
exposed group     80,000 people   purchase rate 2.5%
held-out group    20,000 people   purchase rate 2.2%
lift              0.3 points per person
extra purchases   0.003 x 80,000 = 240 in the exposed group
spend             12,000 in the exposed group
cost per incremental purchase   12,000 / 240 = 50
platform-reported conversions   900, so platform cost per conversion = 12,000 / 900 ≈ 13.3
share of reported conversions that were incremental   240 / 900 ≈ 27%
95% interval for extra purchases   about 56 to 424, so cost per incremental purchase is roughly 28 to 214
```

The interval matters as much as the point: here the channel clearly adds sales, but the true cost per extra purchase could be anywhere from about 28 to over 200. Recompute every figure with a statistics library on the real counts before reporting. If the range includes zero, say "we could not show an effect at this size", not "the channel does nothing".

## Ask before acting

Pausing a channel, splitting audiences and changing budgets cost money and can lose sales. The agent writes the plan and the readout. It changes no campaign, audience or budget without the user's explicit OK, and suggests the user tell the people whose numbers will move during the test.
