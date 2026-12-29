---
name: analytics-event-qa
description: Tests that analytics events fire once, at the right moment, with the right properties, before and after a release, using the browser network panel, the tag manager preview, the tool's debug view and a written test script with expected results. Use when someone asks "is my tracking working", "events not showing up", "conversions doubled", "purchase event firing twice", "QA our analytics", "test GA4 events", "check the tag manager setup", "debug analytics tracking", or has just shipped tracking changes.
license: MIT
---

# Analytics Event QA: Test That Tracking Fires Correctly

Most bad marketing data is not caused by a wrong analysis. It is caused by an event that fires twice, fires on page load instead of on success, or carries an empty value. This skill tests tracking the way a careful QA engineer tests a feature: with a script, expected results, and evidence.

## What to have before testing

- The tracking plan, or at least the list of events that should exist, with triggers and properties. If there is none, write a short one with the user first; testing against memory misses things.
- A test environment or a way to mark test traffic (a test user ID, an internal IP filter, a debug flag). Testing in production without a filter adds fake conversions to real reports.
- Access to the tool's live or debug view, and to the browser developer tools.
- For mobile apps: a debug build and the platform's way to view outgoing analytics calls.

## Three places to look

Check each event in all three, because each can lie on its own.

1. **The network request.** In the browser developer tools, open the network panel, filter by the analytics domain or collection endpoint, and perform the action. Confirm one request per action, and read the payload: event name, each property, and the IDs.
2. **The tag manager preview,** if one is used. It shows which trigger fired which tag, and why other tags did not. This is where duplicate firing usually shows up.
3. **The analytics debug or real-time view.** Confirms the tool received and parsed the event. Some tools process data with a delay, so standard reports can lag for hours; do not treat an empty standard report as proof of failure on the same day.

## Test script

Write one row per case, including the unhappy paths.

```text
#  | steps                                         | expected event       | expected properties                  | result | evidence
1  | open /signup, focus email field               | signup_started       | method=email                         |        |
2  | submit form with valid data                   | signup_completed x1  | method=email, plan_name=free         |        |
3  | submit with taken email                       | signup_failed        | error_code=email_taken               |        |
4  | refresh the thank-you page                    | no new signup event  |                                      |        |
5  | press back, then forward                      | no new signup event  |                                      |        |
6  | complete purchase with test card              | purchase x1          | value, currency, transaction_id      |        |
7  | decline consent, repeat case 2                | per consent rules    | as the privacy owner specified       |        |
```

Cases 4 and 5 catch the most common revenue bug: a purchase event placed on the confirmation page, which fires every time the page loads.

## What to check in each event

- **Count.** Exactly one per action. Two requests a few milliseconds apart usually means two tags or two code paths.
- **Timing.** Fires on success, not on click. A form click that fails validation should not send `completed`.
- **Names.** Exact match to the plan, including case. `Signup_Completed` and `signup_completed` are two events.
- **Values.** No `undefined`, `null`, `[object Object]` or empty strings. Numbers are numbers, not strings with currency symbols.
- **Money.** Value and currency present; value in the unit the plan says (a value of 4990 where 49.90 was expected inflates revenue a hundred times); tax and shipping handled as the plan says; a test order of a known amount shows that exact amount.
- **IDs.** A transaction or order ID on purchase events, so the tool or the warehouse can drop duplicates.
- **Personal data.** No email, phone, name or address in URLs, page titles or properties. Search the payload for "@" and for its encoded form "%40" as a quick check, and look at the page URL and referrer that the tool sends with every hit, because form fields sent by GET end up there.
- **Consent.** Behaviour before and after the consent choice matches what the user's privacy owner decided. The rules differ by country; the agent checks the behaviour against the user's written policy, not against its own legal opinion.

## After release

Repeat the key cases in production with test traffic marked. Then, a day or two later, compare the new event counts to a related number the business already trusts, such as orders in the shop admin or signups in the database. A gap of a few percent can be normal (ad blockers, consent refusals); a gap of half or a doubling means a bug. Ask the user what gap they consider acceptable and write it down.

## Reporting results

Fill the result and evidence columns (screenshot names, payload snippets with personal data removed). List failures first, each with the event, what happened, what was expected, and the likely cause. The agent may suggest fixes to tags or code, but it does not publish a tag manager container, change analytics settings or merge code without the user's OK.
