---
name: traffic-anomaly-investigation
description: Investigates a sudden drop or spike in website traffic, leads or conversions by ruling out tracking breaks, bots and calendar effects first, then narrowing by channel, landing page, device and country until the cause is found, with a short incident note at the end. Use when someone says "traffic dropped overnight", "conversions fell to zero", "huge spike in direct traffic", "bot traffic spike", "leads are down this week", "what happened to our organic traffic", "sudden drop in GA4 sessions", or is asked to explain a sudden change.
license: MIT
---

# Traffic Drop Investigation: Why Did Traffic, Leads or Conversions Fall

When a key number jumps or falls, people want a cause within the hour. The fastest route is to rule out the boring explanations first: broken tracking, bots and the calendar are common causes and quick to check. This skill works like an incident review: confirm, narrow, find the cause, write it down.

## Confirm the change is real

1. **Same metric, same filters.** Re-pull the number with the exact report and filters, and the comparison period. Many "drops" are a changed date range or an added filter.
2. **Compare with a second source.** If analytics sessions fell 40%, did orders in the shop, signups in the database, or server request logs fall too? If the business records are steady, the problem is in measurement, not in traffic.
3. **Check data freshness.** Recent hours or days may not be processed yet in the analytics tool.
4. **Check the calendar.** Holidays, a long weekend, the end of a sale, a time change, school terms. Compare with the same period last year as well as last week.

## Rule out tracking breaks

Ask the user, or look in change logs, for anything shipped around the start of the change:

- Site release, new theme, new checkout, new single-page app routing.
- Tag manager container published.
- Consent banner added or changed.
- Domain, subdomain or redirect changes; a move to a new URL structure.
- Analytics settings changed: filters, data streams, referral exclusions.

Then test the site now: open key pages in a private window, watch the network panel, and confirm the page view and key events still send. A count falling to near zero on one day is almost always a tag that stopped firing.

## Rule out bots and junk

Spikes are often not people. Signs:

- Traffic from one country, one city or one network that was small before.
- Very short or zero engagement time, one page per session, a single screen resolution.
- Referrals from sites the business does not recognise.
- Form submissions with nonsense or repeated data.

If it looks like bots, report the size and pattern. Filtering or blocking is a change to settings or the site, so it waits for the user's OK.

## Narrow it down

Split the metric one dimension at a time and find where the change sits:

```text
dimension         question
channel           did one channel cause most of the change?
landing page      is it one page or section?
device / browser  only mobile? only one browser or app's in-app browser?
country           one market?
new vs returning  are new visitors missing, or regulars?
campaign          did a campaign end, run out of budget or get paused?
```

Compute each segment's share of the total change, not only its own percentage change. A segment that fell 80% but was 2% of traffic does not explain a 30% drop.

## Common causes by channel

- **Paid:** budget ran out, campaign ended, payment method failed, ads rejected, a bid or targeting change. Ask the user to check the ad account status.
- **Organic search:** pages removed or redirected, a robots or noindex change, a site speed problem, or a search engine update. Check the search engine's own webmaster console for coverage errors and manual actions, and its public announcements for dated updates. Do not attribute a drop to an update without a date that matches.
- **Email:** a send that did not go out, a list change, deliverability problems.
- **Referral:** a big partner link removed or a news mention ended.
- **Direct:** often a symptom of lost UTMs or click IDs, not a channel of its own. A rise in direct alongside a fall in another channel points to a tagging or redirect problem.

## Incident note

When the cause is found, write a short note the team can keep:

```text
What changed:   sessions from paid social fell ~45% from <date>
Impact:         <metric and size>, <dates>
Cause:          redirect on new landing pages dropped query strings, so UTMs were lost
Evidence:       paid clicks steady in the platform; direct traffic rose by a similar amount
Fix:            <what was changed, by whom, when> (pending user approval if not done)
Data note:      reports for <dates> under-count paid social; add an annotation
Prevent:        add redirect check to the release checklist
```

## Ask before acting

Investigation is read-only. Pausing campaigns, editing tags, changing robots rules or blocking traffic all need the user's OK first. Add an annotation in the analytics tool only if the user agrees.
