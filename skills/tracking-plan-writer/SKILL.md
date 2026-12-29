---
name: tracking-plan-writer
description: Writes a tracking plan (measurement plan) that lists every analytics event, its exact trigger, its properties, allowed values, owner and the business question it answers, with one naming convention, so tracking stays consistent across web, app and server. Use when someone says "we need a tracking plan", "what events should we track", "event naming convention", "tracking plan template", "our analytics is a mess", "measurement plan", or is about to add analytics to a new product or site.
license: MIT
---

# Tracking Plan Template and Event Naming Convention

A tracking plan is the contract between the people who ask questions and the people who write tracking code. Without one, each developer names events their own way, the same click is sent three times under three names, and nobody trusts the reports. This skill builds the plan from the questions backwards: no event goes in unless someone can say what decision it supports.

## Start from questions, not clicks

Before listing a single event, ask the user for the decisions they want to make in the next six months. Write each as a question with an owner.

- "Which channels bring customers who stay past the first month?" (owner: growth lead)
- "Where in signup do people give up?" (owner: product manager)
- "Does the pricing page help or hurt trial starts?" (owner: marketing lead)

Then, for each question, ask what data would answer it. That list of data points becomes the events and properties. Anything the user wants "just in case" goes on a parking list, not in the plan. Every tracked event costs build time, testing time and, on many tools, money per event.

## Facts to collect first

- Which analytics tool or tools receive the data, and whether a tag manager or a customer data pipeline sits in between. Event and property name limits differ by tool; check the current documentation of each one rather than relying on memory.
- Platforms in scope: website, mobile apps, backend, email tool, payment system.
- Whether users log in, and what stable user ID exists. Without one, the same person on phone and laptop counts as two.
- Which events must come from the server because the browser cannot be trusted for them: payments, refunds, subscription renewals, account deletions.
- Consent rules for the user's markets. What may be collected before consent differs by country; do not guess, point the user to the privacy owner or legal adviser.
- Who will own the plan after it ships. A plan nobody owns is stale within a quarter.

## Naming rules that survive growth

Pick one convention and write it at the top of the plan. A pattern that works well for most teams:

- Events are `object_action` in lowercase snake case, past tense: `signup_completed`, `trial_started`, `invoice_paid`.
- Objects are nouns the business already uses. Actions come from a short fixed list: `viewed`, `clicked`, `submitted`, `started`, `completed`, `failed`, `cancelled`.
- Properties are lowercase snake case nouns: `plan_name`, `billing_period`, `error_code`.
- Never put a value in an event name. `button_clicked` with `button_name: pricing_cta` scales; `pricing_cta_clicked` and forty siblings do not.
- Never put personal data (email, phone, full name, free text typed by the user) in an event or property. Use an internal ID.
- Decide units once: money in the smallest currency unit or in decimals, always with a `currency` property; durations in seconds. Not every currency has two decimals (some have none, some three), so "cents" is not a safe rule; store the minor unit per currency or use decimals. Many analytics and ad tools expect decimals, so if the plan stores minor units, write down where the conversion happens.

## The plan table

Use one row per event. Keep it in a shared spreadsheet or a file in the code repository so changes are reviewed.

```text
event_name        | trigger (exact moment)                        | properties (type, allowed values)                         | platform | source  | question it answers | owner   | status
signup_started    | first field of signup form gets focus         | method (string: email, google, sso)                       | web, ios | client  | Q2                  | PM      | live
signup_completed  | server confirms the account is created        | method, plan_name (string), referral_code_present (bool)  | all      | server  | Q1, Q2              | PM      | planned
trial_started     | trial record created in billing system        | plan_name, trial_days (int)                               | all      | server  | Q3                  | Growth  | planned
invoice_paid      | payment provider confirms success             | amount (int, minor units), currency (ISO 4217), plan_name | server   | server  | Q1                  | Finance | planned
```

The trigger column matters most. "User signs up" is not a trigger. "Server returns 201 for POST /accounts" is. Vague triggers are why web and app numbers never match.

Add a short section under the table for properties sent with every event (user ID, anonymous ID, platform, app version, page path) so they are not repeated in each row.

## Order of work

1. List the questions and owners. Get the user to cut the list to what matters now.
2. Map each question to the events and properties that answer it.
3. Draft the table with exact triggers and allowed values.
4. Mark which events already exist in the current setup, which must be renamed, and which are new. Renaming a live event breaks old reports; plan a transition where both names are sent for a period, or note the break date in the reporting tool.
5. Review the draft with one developer per platform. Ask them: "Can you fire this at exactly this moment, with these values?"
6. Add a version number and a change log at the bottom.

## Traps

- **Tracking page views as events of their own.** Most tools collect page or screen views already; do not create `pricing_page_viewed` unless the tool cannot.
- **Client-side purchase events.** Ad blockers, closed tabs and page reloads cause missing or doubled revenue. Send money events from the server when possible.
- **Free-text properties.** A `reason` field with any text becomes thousands of unique values. Offer fixed choices and an `other` value.
- **One plan per platform.** Web and app teams drift apart. Keep one plan with a platform column.
- **No "failed" events.** If only success is tracked, the funnel cannot show where errors cause drop-off.

## Before handing it over

Check that every event links to at least one question, every property has a type and allowed values, no row contains personal data, and every money event names its currency. The agent writes the plan as a document; it does not change tags, code or analytics settings without the user's OK. Suggest the user run the analytics-event-qa process once the events are built.
