---
name: marketing-dashboard-design
description: Designs a marketing dashboard or KPI report around the decisions its readers make, with a small set of defined metrics, targets, comparisons and written notes, laid out so a busy manager reads it in two minutes and trusts it. Use when someone asks "build a marketing dashboard", "our dashboard nobody uses", "what KPIs should be on the dashboard", "Looker Studio report layout", "weekly marketing dashboard", "marketing dashboard template", or wants to replace a pile of screenshots with one view.
license: MIT
---

# Marketing Dashboard Design: KPIs, Layout and Charts People Actually Read

Most marketing dashboards fail for one of two reasons: they show everything the tools can export, or they show numbers without saying whether those numbers are good. A dashboard people read answers a few questions for a named reader, compares each number with something, and is honest about data gaps. This skill designs that page before anyone opens a dashboard tool.

## Interview the readers

Ask the user who opens it and when. Then ask each reader type:

- What decision do you make weekly or monthly that this should inform?
- What number do you look at first today, and where do you get it?
- What would make you act: a target missed, a sudden change, a channel overspending?
- How do you open it: phone, laptop, a screen in a meeting?

Usually there are two or three reader types (leadership, channel owners, analysts). One page rarely serves all of them. Plan a summary page for leaders and detail pages for owners, each linked from the summary.

## Choose few metrics, each defined

Leadership summary pages work best with roughly five to eight headline numbers. Pick them from the decisions above, for example: spend, new customers, cost per new customer, revenue from new customers, pipeline created, conversion rate of the main funnel.

For every metric write a definition card. The kpi-definition-sheet skill covers this in depth; at minimum:

```text
Metric:      Cost per new customer
Formula:     paid media spend / new paying customers
Source:      spend from ad platforms export; customers from billing database
Includes:    all paid channels; excludes agency fees (decision: <owner>, <date>)
Grain:       weekly, Monday to Sunday, account time zone
Good is:     lower; target <value from user>
Known gaps:  refunds within 14 days not removed until the following week
```

A number with no definition card does not go on the page.

## Every number needs a comparison

A tile that says "Leads: 1,240" tells the reader nothing. Give each headline metric:

- the value for the period,
- the target or plan for the same period, if one exists,
- the change against the previous period and against the same period last year when seasonality matters,
- a small trend line covering enough periods to show normal ups and downs.

Use colour only to signal against target (on track, at risk, off track), and say in words what the colour means. Do not colour a change green just because the number went up: more spend is not good news by itself.

## Layout that reads top to bottom

1. **Header:** title, date range, data freshness ("updated daily at 06:00, last refresh <time>"), and who owns it.
2. **Headline row:** the five to eight metrics with comparison and status.
3. **Main trend:** one chart of the most important metric over time with the target line.
4. **Breakdown:** the same metrics by channel in a table, sorted by spend or by volume, with the total row matching the headline.
5. **Notes:** two or three lines written by a person each period: what changed, why, what is being done. This is the part readers trust most.
6. **Definitions link** and known data issues at the bottom.

## Chart choices

- Line charts for change over time; bar charts to compare channels; tables when readers need exact values.
- No pie charts with more than a few slices; no 3D; no dual axes unless the reader is used to them and both axes are labelled.
- Start bar axes at zero. Line axes can zoom, but label them.
- Same colour for the same channel on every chart.
- Round numbers to what matters: 12.4%, not 12.3871%; 48k, not 48,213, on the summary.

## Trust and freshness

- Show where each number comes from. When an ad platform and the analytics tool disagree, say which one the dashboard uses and why.
- Mark incomplete periods. The current week should be clearly labelled as partial, or excluded.
- Add a filter for internal and test traffic at the data source, not by hand on each chart.
- Set an owner who checks the dashboard after every tracking change.

## Before it goes live

Walk through the page with one real reader and ask them to say out loud what they conclude. If they misread a tile, fix the tile. Then agree how often it is reviewed and when unused tiles are removed. The agent drafts the design and can build it if asked, but it does not share the dashboard, change data source permissions or send scheduled emails without the user's OK.
