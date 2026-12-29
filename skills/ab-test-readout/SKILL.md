---
name: ab-test-readout
description: Reads A/B test results for a landing page, ad, email or signup flow. It checks sample ratio mismatch, test length and peeking, computes the lift with a confidence interval and p-value from a statistics library, and writes a ship, keep or rerun decision in plain words. Use when someone asks "is this A/B test significant", "which variant won", "can we stop the test early", "split test results", "email subject line test results", "conversion went from 3% to 3.4%, is that real", or shares visitors and conversions per variant.
license: MIT
---

# A/B Test Results: Significance Check and Ship Decision

A test result is a claim that one version beats another. Before agreeing, check that the test was set up so the claim can be true, that the numbers are big enough, and that nobody chose the stopping point after seeing a winner. This skill does that check and writes a decision a non-statistician can follow.

## Ask for these

- What was tested, and what single primary metric was chosen before launch. If several metrics were checked and the "winner" is whichever moved, treat the result as a lead for a new test, not a finding.
- Visitors (or recipients) and conversions for each variant.
- Start and end dates, and whether the end date was planned.
- How users were split: by user, by session, by email address. Whether the split was random and the planned ratio (often 50/50).
- Whether anything else changed during the test: price, traffic sources, a site release.

## Health checks before the result

**Sample ratio.** If the plan was 50/50 and the counts are 10,000 against 9,100, something is wrong: a redirect losing users, a bot filter acting on one variant, a tracking bug. A chi-square goodness-of-fit test of the counts against the planned split shows whether the gap is larger than chance. Here the expected count is 9,550 per arm, so chi-square = 2 x 450² / 9,550 ≈ 42.4 with 1 degree of freedom, far beyond chance. Many teams use a strict threshold for this check (for example p below 0.001) because it runs on large counts. A clear mismatch means the result cannot be trusted, however good it looks: find the cause before reading the metric.

**Length.** Cover at least one full week, preferably two, so weekday and weekend visitors are both in it. Shorter tests overweight whoever visits on those days.

**Peeking.** If someone checked daily and stopped the moment it looked significant, the real false positive rate is far above the stated one. Ask whether the end was decided in advance. If not, say the result is weaker than it looks, or use a method designed for continuous monitoring (sequential tests), which some tools offer.

**Novelty.** A new design can win in week one because it is new. If the effect shrinks week by week, wait.

## Compute the difference

For conversion rates, report:

- the rate in each variant,
- the absolute difference (percentage points) and the relative difference,
- a confidence interval for the difference,
- the p-value if the user's team uses one, with the threshold they chose before the test.

Use a statistics library or a trusted calculator for the interval and p-value, and show the inputs. Do not eyeball significance.

```text
Hypothetical numbers
variant   visitors   conversions   rate
A          12,000        360       3.00%
B          12,000        408       3.40%
absolute difference: +0.40 points   relative: +13.3%
```

With these counts, a two-proportion test gives a 95% interval of roughly -0.05 to +0.85 points, which includes zero, and a two-sided p-value of about 0.08. Recompute with a library before reporting; the point here is the shape of the answer, not the decimals. A result like this is a likely gain whose size is uncertain, and it does not pass a 0.05 threshold.

## Write the decision

Use one of these, with the reason:

- **Ship B.** The interval is clearly above zero, health checks pass, and the gain is worth the cost of the change.
- **Keep A.** The interval is clearly below zero, or the change has costs the gain does not cover.
- **No clear difference.** The interval covers both a meaningful gain and a meaningful loss. Say what sample size would be needed to tell, if the user wants to continue. "No clear difference" is not "they are the same".
- **Result not valid.** A health check failed. Fix and rerun.

## Traps in reading

- **Many variants or many segments.** Testing ten segments at 0.05 will often produce one "significant" segment by chance. Treat segment wins as ideas for the next test.
- **Revenue per visitor.** Heavily skewed by a few large orders, and most visitors spend zero, so the median is usually zero and tells you nothing. One big buyer can flip the result. Rerun the comparison with the top orders capped at an agreed value (for example the 99th percentile), check that conversion rate and average order value point the same way, and use a bootstrap interval rather than a test that assumes normal data.
- **Email opens.** Privacy features in some mail apps record opens automatically, so open rate is a weak metric for subject line tests. Prefer clicks or conversions.
- **Wrong unit.** If users were split by session, the same person may have seen both versions.

## Before acting

The agent writes the readout and the decision. It does not stop the test, change traffic allocation or publish the winning version without the user's OK, because each of those changes what real customers see.
