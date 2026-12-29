---
name: consent-aware-tracking
description: Reviews how analytics and ad tags behave before and after a visitor's cookie consent choice, maps each tag to a consent purpose, tests accept, reject and withdraw, and documents what the data loses when people decline, so reports stay honest and the privacy owner can check the setup. Use when someone asks "do my tags respect the cookie banner", "consent mode setup", "analytics dropped after the cookie banner", "which tags need consent", "GDPR tracking check", "tags firing before consent", or is adding a consent tool.
license: MIT
---

# Cookie Consent Tracking Check: Do Analytics and Ad Tags Respect the Banner

Privacy and consent rules for analytics and advertising cookies differ by country and region, and they change. This skill does not decide what the law requires; that is for the user's privacy owner or legal adviser. It does the technical and analytical work around their decision: an inventory of tags, a test that each tag follows the consent choice, and a clear note on how consent affects the numbers.

## First questions

- Which countries or regions do visitors come from, and where is the business based? The rules that apply depend on both. Tell the user to confirm the requirements with the official regulator guidance for their region or with a qualified adviser.
- Who in the business owns privacy decisions? The agent works from that person's written policy.
- Which consent tool or banner is used, and which consent categories it offers (for example: necessary, analytics, advertising, personalisation).
- Which tags, pixels and scripts load on the site and apps, and through what: directly in code, through a tag manager, through a server-side container.

## Tag inventory

List every tag. Many sites have pixels nobody remembers adding.

```text
tag / vendor        | purpose            | consent category required (per policy) | loads via      | fires before consent? | sets cookies or IDs? | owner
analytics tool      | site analytics     | analytics                              | tag manager    | ?                     | ?                    | marketing
ad pixel A          | conversion, audiences | advertising                         | tag manager    | ?                     | ?                    | paid media
chat widget         | support            | per policy                             | site code      | ?                     | ?                    | support
```

To find tags, open the site in a fresh private window, open the developer tools network panel, and load several page types without touching the banner. Every request to a third-party domain is a candidate. Repeat with "accept all" and "reject all". Also read the tag manager container for tags that only fire on certain pages or events.

## Behaviour test

For each consent state (no choice yet, accept all, reject all, each category on its own if the banner allows) record:

- which requests go out,
- which cookies and local storage keys are set (developer tools, application or storage panel),
- whether any identifier, email hash or user ID is sent.

Compare with the policy column. Any tag that fires or sets identifiers before the category it needs is granted is a finding. Some tools have a mode that sends limited signals without cookies when consent is refused; whether that is acceptable is a policy and legal question, so report what is sent and let the privacy owner decide.

If the banner is shown only in some regions or changes by region, ask the user how it is targeted and test each version the policy covers. Also check that withdrawing consent later works: after changing to "reject", tags stop firing on the next page.

## What consent does to the numbers

Explain this to the people who read the reports, because it changes how they should read them:

- Visitors who decline may not appear in analytics at all, or appear only as modelled estimates if the tool offers modelling. Find out which, from the tool's documentation and settings.
- The share who decline usually differs by country, device and banner design, so channel and country comparisons can be skewed.
- Conversion rates can look higher or lower depending on whether declined visitors are missing from the visits, the conversions, or both.
- A banner redesign or a new consent tool can change the reported traffic overnight. Put a note on dashboards with the change date.

Where the business has a trusted server-side count (orders, signups), compare it with analytics over time. The ratio gives a rough sense of coverage. Keep it as a trend; do not use it to "correct" individual reports without the user agreeing a method.

## Things not to do

- Do not suggest ways to track people who declined, to fingerprint devices, or to hide tags from the consent tool.
- Do not quote legal requirements, fines or deadlines from memory.
- Do not send personal data such as emails to ad platforms unless the privacy owner has approved it and the platform's terms allow it.

## Output

A tag inventory, the test results per consent state with evidence, a list of findings for the privacy owner, and a short note for report readers on data coverage. The agent does not change the tag manager, the banner settings or site code without the user's OK, and suggests that changes go through the privacy owner first.
