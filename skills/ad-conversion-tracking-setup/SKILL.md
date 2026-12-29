---
name: ad-conversion-tracking-setup
description: Plans which conversions an ad account should count and optimise for, how each is sent (browser pixel or tag, server-side conversions API, offline CRM import), how browser and server duplicates are removed with a shared event ID, and what value each carries, so bidding learns from real outcomes. Use when someone asks "set up conversion tracking", "which conversion should we optimise for", "conversions API setup", "offline conversion import", "ads report more conversions than we have", "duplicate conversions", "pixel and server events double counting", or is launching a new ad account.
license: MIT
---

# Ad Conversion Tracking Setup: Pixel, Server Events and Deduplication

Ad platforms bid toward whatever the account calls a conversion. If that is a page view, the platform finds people who view pages. If it counts each purchase twice, the platform thinks every campaign works twice as well as it does. This skill chooses the right conversions, plans how each is sent and deduplicated, and checks the result against the business's own records.

## Choose what counts

Ask the user what a valuable outcome is for the business, then sort candidate conversions into three groups:

- **Primary:** the outcome the account should optimise for. Usually one, sometimes two: purchase, qualified lead, trial that became paid.
- **Secondary:** useful signals reported but not used for bidding: add to cart, form started, video watched.
- **Not tracked in the ad account:** internal or noisy events that would confuse bidding.

Trade-off to explain: the most valuable outcome (a closed deal) may be rare and slow, giving the platform too little data to learn from. A nearer step (a qualified lead) gives more volume. Many platforms publish guidance on the minimum conversions per week they need for automated bidding; ask the user to check the current guidance for their platform rather than quoting a number.

## How each conversion is sent

- **Browser tag or pixel.** Easy, but loses data to blockers, consent refusals and browser privacy limits.
- **Server-side event.** The business's server sends the event to the platform's API. More complete and harder to block, but needs developer work and must still respect consent.
- **Offline or CRM import.** For outcomes that happen later (a sales call, a signed contract), upload them with the click ID captured at the first visit, or with other matching keys the platform supports.

Many setups use browser and server together. That is where duplicates come from.

## Deduplication

When the same conversion arrives from browser and server, the platform needs a shared key to count it once. Typically this is an event ID or transaction ID sent with both, plus the same event name. Plan:

1. Generate one ID per real conversion (the order number works well) at the moment it happens.
2. Send it in the browser event and the server event.
3. Confirm in the platform's event diagnostics that duplicates are being merged.

Without this, reported conversions can be close to double.

## Values

Send a value with each primary conversion if the business optimises for revenue or profit. Decide:

- Gross order value, value after discounts, or margin. Margin is best for decisions but may be sensitive; the user decides what to share with an ad platform.
- Currency code on every event.
- The unit. Most ad platforms expect the value in normal currency units (49.90), not in cents (4990). A value sent in cents makes revenue and ROAS look 100 times larger, and value-based bidding then chases the wrong orders. Check the current event reference for each platform.
- For leads, an agreed estimated value per lead stage, written in the KPI sheet and reviewed when close rates change.

## Capture identifiers at the first visit

For offline imports, the click ID from the landing URL must be stored with the lead or order. Plan where it is saved (a hidden form field, a first-party cookie, the CRM record) and how long it is kept. Check the platform's current limit on how old a click may be at upload.

Matching with hashed emails or phone numbers is possible on some platforms. It needs a clear basis in the privacy policy and the user's consent setup. Flag it for the privacy owner; do not set it up by default.

## Settings to confirm in the account

- The conversion window and whether view-through conversions are counted.
- Whether each conversion counts every occurrence or one per click (one per click is usual for leads, every occurrence for purchases).
- Which conversions are marked primary for bidding.
- The attribution model the platform uses for its own reporting.

Names and locations of these settings differ by platform and change. Read the current help pages for the user's platform.

## Check against reality

Before trusting live data, send test events with the platform's test or debug mode and confirm they appear with the right name, value, currency and event ID, then make sure test conversions are not counted in reporting. After a week, compare primary conversions in each ad account with the business's own count for the same period (orders, qualified leads in the CRM). Expect the platforms to report somewhat differently because of windows and attribution. Investigate if a platform reports more conversions than the business had in total, or if the gap jumps after a change.

## Ask before acting

Changing primary conversions can restart the bidding system's learning on many platforms and shift spend sharply for days. The agent writes the plan, the event specification and the checks. It does not create, edit or remove conversions, upload customer data, or change bidding without the user's explicit OK.
