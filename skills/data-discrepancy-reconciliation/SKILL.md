---
name: data-discrepancy-reconciliation
description: Explains and sizes the gaps between ad platform numbers, the analytics tool, and the business's own orders or CRM, by matching definitions, windows, time zones, revenue rules and tracking coverage step by step, then writes which source to use for what. Use when someone asks "why don't ad clicks match sessions", "analytics shows fewer purchases than the shop", "Meta and Google both claim the sale", "numbers don't match", "GA4 vs Shopify revenue difference", "reconcile marketing data", or is asked to defend a number in a meeting.
license: MIT
---

# Why Marketing Numbers Do Not Match: Reconcile Ads, Analytics and Orders

Three systems almost never agree: the ad platform, the analytics tool and the order or CRM database. Some gap is normal because they measure different things. The job is to explain the gap, size each cause, and find the part that is a real bug. This skill works through the causes in the order that usually explains the most.

## Pin down the comparison

Write the two numbers being compared, exactly:

```text
Number A: "Purchases", ad platform X, campaign set Y, 1 to 30 June, as reported in the platform UI
Number B: "purchase" event count, analytics tool, source = X, same dates, report Z
Number C: orders in shop admin, same dates, excluding cancelled and test orders
```

Most disputes end here, because the two people were looking at different date ranges, filters or metrics.

## Causes, in the order to check

**1. Different things counted.** Clicks are not sessions; a click can fail to load the page, and one session can contain many clicks. Platform "conversions" may include views, several conversion actions or every repeat purchase. Analytics may count events, not orders. For revenue, check what each source includes: tax, shipping, discounts, refunds, and which currency and exchange rate. A shop total with tax and an analytics total without it can differ by the tax rate alone.

**2. Time zone and date rules.** The ad account, analytics property and shop may each use a different time zone. The platform may assign a conversion to the date of the click, while the shop uses the order date. Align both before comparing.

**3. Attribution window and model.** The platform counts conversions within its window after a click or view on its own ads. Analytics shares credit by its own model. The shop does not attribute at all.

**4. Tracking coverage.** Consent refusals, blockers, browsers limiting cookies, slow pages closed before the tag loads, and in-app browsers. These reduce analytics counts relative to server records.

**5. Lost parameters.** Redirects that drop UTMs or click IDs make paid visits appear as direct or referral in analytics.

**6. Duplicates.** Purchase tags on a confirmation page that reloads, browser and server events not deduplicated, two tags for the same event. These raise counts.

**7. Bots and invalid clicks.** Platforms filter invalid clicks, often after the fact. Analytics tools filter known bots. Each filters differently.

**8. Late data.** Platforms and analytics can restate recent days for some time. Compare closed periods, not yesterday.

## Size each cause

Build a bridge from one number to the other:

```text
Hypothetical bridge: shop orders to analytics purchases, June
Shop orders (excl. cancelled, test)                 1,000
- orders placed by phone or in store                  -60
- visitors who declined analytics consent (est.)     -110   (method: <how estimated>)
- payment confirmation page closed early (est.)       -20
+ duplicate purchase events on page reload            +35
= expected analytics purchases                        845
Actual analytics purchases                            838
Unexplained                                            -7
```

Every estimate needs a stated method. If a cause cannot be estimated, list it as unexplained rather than inventing a figure. An unexplained gap of a few percent is common; a large or growing one points to a bug worth finding.

## Finding the bug

- Plot the daily ratio between the two sources. A sudden step marks the day something changed; check releases, tag manager publishes and consent banner changes on that day.
- Split the ratio by device, browser and country. A gap on one browser or one app's in-app browser points to a technical cause.
- Match individual records when possible: export order IDs from the shop and transaction IDs from analytics, and look at which orders are missing or doubled.

## Decide which source to use for what

Write this down with the user so the argument does not return:

- Total orders and revenue: the shop or billing system.
- Channel mix and on-site behaviour: the analytics tool, with its coverage noted.
- Optimisation inside one ad platform: that platform's numbers, understood as its own view.
- Budget decisions across channels: a neutral source plus tests, not a sum of platform claims.

## Ask before acting

The agent can investigate read-only. Fixing the cause may mean editing tags, redirects or ad settings; the agent proposes the change and waits for the user's OK before touching any of them.
