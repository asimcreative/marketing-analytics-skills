# Marketing Analytics Skills: 17 agent skills for marketing analytics, from UTM links and tracking plans to attribution, A/B tests and dashboards people read

**Marketing Analytics Skills is a free, open-source collection of 17 agent skills for marketing analytics: UTM link building, tracking plans, analytics event QA, ad conversion tracking, funnel and cohort analysis, attribution models, A/B test significance, incrementality tests, marketing mix models and marketing dashboards. Each skill is a SKILL.md file that teaches an AI agent one real analytics job, step by step, with the checks an experienced marketing analyst would run. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/marketing-analytics-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/marketing-analytics-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/marketing-analytics-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/marketing-analytics-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/marketing-analytics-skills --skill utm-link-builder
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/marketing-analytics-skills
/plugin install marketing-analytics-skills@marketing-analytics-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [ab-test-readout](skills/ab-test-readout/SKILL.md) | Reads A/B test results for a landing page, ad, email or signup flow. |
| [ad-conversion-tracking-setup](skills/ad-conversion-tracking-setup/SKILL.md) | Plans which conversions an ad account should count and optimise for, how each is sent (browser pixel or tag, server-side conversions API, offline CRM import), how browser and server duplicates are removed with a shared event ID, and what value each carries, so bidding learns from real outcomes. |
| [analytics-event-qa](skills/analytics-event-qa/SKILL.md) | Tests that analytics events fire once, at the right moment, with the right properties, before and after a release, using the browser network panel, the tag manager preview, the tool's debug view and a written test script with expected results. |
| [attribution-model-explainer](skills/attribution-model-explainer/SKILL.md) | Explains what an attribution model (last click, first click, linear, time decay, position based, data-driven) can and cannot say about which channel caused a sale, compares models on the user's own data, and writes the limits plainly for decision makers. |
| [campaign-performance-report](skills/campaign-performance-report/SKILL.md) | Writes a weekly, monthly or end-of-campaign marketing report that leads with results against the goal and what to do next, backs each claim with numbers and comparisons, separates facts from guesses, and states data caveats. |
| [cohort-retention-analysis](skills/cohort-retention-analysis/SKILL.md) | Groups customers by when and through which channel or campaign they were acquired, then tracks retention, repeat purchase and gross profit per cohort over time, so channel quality is judged on what customers do after the first sale and on CAC payback. |
| [consent-aware-tracking](skills/consent-aware-tracking/SKILL.md) | Reviews how analytics and ad tags behave before and after a visitor's cookie consent choice, maps each tag to a consent purpose, tests accept, reject and withdraw, and documents what the data loses when people decline, so reports stay honest and the privacy owner can check the setup. |
| [data-discrepancy-reconciliation](skills/data-discrepancy-reconciliation/SKILL.md) | Explains and sizes the gaps between ad platform numbers, the analytics tool, and the business's own orders or CRM, by matching definitions, windows, time zones, revenue rules and tracking coverage step by step, then writes which source to use for what. |
| [funnel-analysis](skills/funnel-analysis/SKILL.md) | Defines a conversion funnel with exact steps, counting unit and time window, computes step and overall conversion rates, and finds where and for whom people drop off without mistaking noise, traffic mix or tracking gaps for real change. |
| [incrementality-test-design](skills/incrementality-test-design/SKILL.md) | Designs a holdout, geo or on/off test that measures how many extra conversions a channel or campaign really causes, with a written hypothesis, control group, test length, the smallest effect it can detect, and a readout that turns lift into cost per incremental conversion. |
| [kpi-definition-sheet](skills/kpi-definition-sheet/SKILL.md) | Writes precise definitions for marketing metrics such as CAC, ROAS, ROI, conversion rate, cost per lead, MQL, LTV and payback period, with the formula, data source, inclusions, time rules and edge cases, so two people computing the same metric get the same number. |
| [marketing-dashboard-design](skills/marketing-dashboard-design/SKILL.md) | Designs a marketing dashboard or KPI report around the decisions its readers make, with a small set of defined metrics, targets, comparisons and written notes, laid out so a busy manager reads it in two minutes and trusts it. |
| [marketing-mix-model-review](skills/marketing-mix-model-review/SKILL.md) | Checks whether a business has the data for a marketing mix model, sets up the weekly input table, and reviews any model's results (channel contributions, saturation, adstock carryover, response curves, recommended budget) for the warning signs that make them unsafe to act on. |
| [self-reported-attribution](skills/self-reported-attribution/SKILL.md) | Designs a "how did you hear about us" question for signup or checkout, codes the answers into channels, and compares them with click-based attribution to find channels that tracking misses, such as podcasts, word of mouth, dark social and communities. |
| [tracking-plan-writer](skills/tracking-plan-writer/SKILL.md) | Writes a tracking plan (measurement plan) that lists every analytics event, its exact trigger, its properties, allowed values, owner and the business question it answers, with one naming convention, so tracking stays consistent across web, app and server. |
| [traffic-anomaly-investigation](skills/traffic-anomaly-investigation/SKILL.md) | Investigates a sudden drop or spike in website traffic, leads or conversions by ruling out tracking breaks, bots and calendar effects first, then narrowing by channel, landing page, device and country until the cause is found, with a short incident note at the end. |
| [utm-link-builder](skills/utm-link-builder/SKILL.md) | Builds campaign tracking links with UTM parameters from a written naming convention, matches utm_medium and utm_source to the analytics tool's channel rules, checks links for the mistakes that split one campaign into many rows, and keeps a link register. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Our campaigns show up as direct or unassigned and nobody tags links the same way | [utm-link-builder](skills/utm-link-builder/SKILL.md) |
| We need a list of events to track before the developers start | [tracking-plan-writer](skills/tracking-plan-writer/SKILL.md) |
| Facebook and Google Ads both claim more sales than we actually had | [data-discrepancy-reconciliation](skills/data-discrepancy-reconciliation/SKILL.md) |
| Our A/B test shows 3.4% vs 3%, is that significant or just luck? | [ab-test-readout](skills/ab-test-readout/SKILL.md) |
| Is this channel really bringing sales, or would we get them anyway? | [incrementality-test-design](skills/incrementality-test-design/SKILL.md) |
| Traffic dropped overnight and the boss wants to know why | [traffic-anomaly-investigation](skills/traffic-anomaly-investigation/SKILL.md) |

## Who it is for

For marketers, growth leads, founders, agency staff and analysts who own marketing numbers and need them to be right. You get a tracking plan template, a UTM convention, event QA scripts, funnel and cohort methods, honest notes on what attribution can and cannot say, test designs that measure real lift, and dashboard and report layouts that busy managers actually read. The skills work with any analytics or ad tool, and the agent asks before it changes tags, settings, campaigns or budgets.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the utm-link-builder skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a tracking plan in analytics?

A tracking plan is a shared document that lists every analytics event, the exact moment it fires, its properties and allowed values, and the business question it answers. It keeps web, app and server tracking consistent and gives QA something to test against.

### What should I put in utm_medium?

Use a short fixed list of channel types such as email, social, paid_social, cpc, display, affiliate and referral, all lowercase. Check them against your analytics tool's channel grouping rules, or visits can land in an unassigned or other bucket.

### Why do ad platforms report more conversions than my shop?

Each platform counts the conversions it can link to its own ads, using its own window and often counting ad views, so two platforms can claim the same order. Browser and server events that are not deduplicated can also double counts. Use your own order records for the total.

### Is last-click attribution wrong?

It is not wrong, but it answers a narrow question: which tracked touch came last. It favours channels that close, such as brand search and email, and ignores touches tracking never saw. To learn whether a channel causes extra sales, run an incrementality test.

### What is the difference between ROAS and ROI?

ROAS is attributed revenue divided by ad spend. ROI is the gross profit the activity brought minus its cost, divided by that cost, so it needs your margin. At a 30% margin, a ROAS of 3 still loses money, because break-even ROAS is 1 divided by the margin, about 3.33.

### How long should an A/B test run?

Set the length before launch from a sample size calculation, and cover at least one full week, preferably two, so weekday patterns balance. Do not stop the moment the result looks significant, because repeated peeking raises the chance of a false winner.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/marketing-analytics-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
