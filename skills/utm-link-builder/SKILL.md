---
name: utm-link-builder
description: Builds campaign tracking links with UTM parameters from a written naming convention, matches utm_medium and utm_source to the analytics tool's channel rules, checks links for the mistakes that split one campaign into many rows, and keeps a link register. Use when someone asks "how do I tag this link", "UTM builder", "what should utm_medium be", "UTM naming convention", "our campaigns show up as direct, unassigned or (not set)", "UTM for QR codes", or is launching an email, social, paid or partner campaign.
license: MIT
---

# UTM Link Builder and UTM Naming Convention

UTM parameters are labels added to a link so the analytics tool can tell which campaign sent a visit. They are only useful if everyone writes them the same way. "Facebook", "facebook" and "fb" become three sources in most reports. This skill sets a convention, builds the links, and checks them before they go out.

## The parameters

- `utm_source`: who sent the visit. A site, publisher or list: `newsletter`, `linkedin`, `partner_acme`.
- `utm_medium`: the kind of channel. `email`, `social`, `paid_social`, `cpc`, `display`, `affiliate`, `referral`, `sms`.
- `utm_campaign`: the campaign name, shared across all links in one effort: `2026_q3_summer_sale`.
- `utm_content`: which link or creative inside the campaign: `header_button`, `video_a`.
- `utm_term`: the keyword for search ads; often filled automatically by the ad platform.
- `utm_id`: an optional campaign ID that some tools use to join cost data.

Some analytics tools read more parameters than these. Check the tool's current documentation before adding them.

## Medium values decide the channel

Many analytics tools put a visit into a channel group (Email, Paid Social, Organic Social and so on) by matching `utm_medium` and `utm_source` against rules. If the medium is something the rules do not know, such as `newsletter_blast`, the visit lands in an "unassigned" or "other" bucket. Before choosing medium values:

1. Ask which analytics tool the user has.
2. Open that tool's current default channel definitions, or the user's custom channel group if they have one.
3. Pick medium values that match those rules exactly.
4. Check the source rules too. In some tools a paid medium only lands in a channel such as Paid Social or Paid Search when the source is also a name the tool recognises as a social site or search engine. `utm_source=fb_ads` may not match where `facebook` does.

QR codes are a common trap. "qr" describes the link format, not the channel, and default channel rules usually do not know it. Use the medium of where the code is seen if the tool has one, or add a custom channel rule for print, and record the placement in `utm_content` (for example `qr_flyer_a`).

Write the allowed list into the convention and do not let anyone invent new mediums without updating it.

## Convention template

Agree this with the user and save it where the whole team can find it.

```text
Case: all lowercase
Separator: underscore inside values, never spaces
Allowed utm_medium: email, social, paid_social, cpc, display, affiliate, referral, sms (checked against our channel rules on <date>)
utm_source: platform or partner name from the source list (no abbreviations)
utm_campaign: yyyy_qN_short_name   e.g. 2026_q3_summer_sale
utm_content: placement_variant     e.g. hero_button_a
Owner of this list: <name>
```

## Building a link

Start from the final landing URL, not a redirect. Then add the parameters.

```text
Base:   https://example.com/pricing
Link:   https://example.com/pricing?utm_source=newsletter&utm_medium=email&utm_campaign=2026_q3_summer_sale&utm_content=hero_button
```

Rules while building:

- If the base URL already has a `?`, join with `&`, not a second `?`.
- If the URL has a `#fragment`, the query string must come before the `#`. Anything after `#` is not sent to the server, and many tools will not read UTMs placed there.
- Encode special characters. A space becomes `%20`; an `&` inside a value breaks the link. Better to avoid them by the convention.
- Do not add UTMs to links between pages of the user's own site. In some tools internal UTMs start a new session; in others they replace the source of the visit. Either way the real source is lost. Use an event or a property to track internal promotions instead.
- Paid platforms that add their own click ID can also take UTMs. Ask whether the ad account already appends parameters through a template, so they are not set twice.

## Checks before sending

Run every link through this list:

- It opens the right page, with a 200 response, on mobile and desktop.
- The page keeps the parameters after any redirect. Some redirects drop the query string; test by opening the link and reading the address bar after it loads.
- All values are lowercase and in the allowed lists.
- `utm_campaign` is the same string across every link in the campaign.
- No personal data in any value. An email address in `utm_content` leaks into analytics and sometimes to third parties.
- Shortened links (for print, SMS or social) point to the full tagged URL. Record both.

## Link register

Keep one sheet with a row per link: date, owner, campaign, source, medium, content, full URL, short URL, where it was placed. It lets the team trace a strange row in a report back to a real post or email, and it stops two people creating different links for the same placement.

## Fixing old messy data

When the user's reports are already split by inconsistent tags, do not rewrite history in the analytics tool without their OK. Offer a mapping table (raw value to clean value) they can apply in their reporting layer or spreadsheet, then enforce the convention from today. Note the date the convention began in the report so readers know why rows change.

## Output

Give the user the convention, the built links in a table, the result of each check, and anything that failed. The agent never publishes posts, sends email or edits ad settings with these links; it hands them over for the user to place.
