---
name: self-reported-attribution
description: Designs a "how did you hear about us" question for signup or checkout, codes the answers into channels, and compares them with click-based attribution to find channels that tracking misses, such as podcasts, word of mouth, dark social and communities. Use when someone asks "should we add how did you hear about us", "self-reported attribution", "dark social", "our podcast doesn't show in analytics", "survey new customers about source", "HDYHAU question", or wants a second view next to tracked attribution.
license: MIT
---

# Self-Reported Attribution: The "How Did You Hear About Us" Question

Tracking sees clicks. Customers remember what made them pay attention. Asking new customers where they heard about the business catches channels that leave no click trail: a podcast mention, a friend, a private group chat, a talk at an event. The answers are messy and biased in their own way, so they work best next to tracked data, not instead of it.

## Where and when to ask

- Ask at a moment most new customers pass: the signup form, checkout, or the first onboarding screen. Asking only in a later email gets fewer and more selective answers.
- Ask once per customer. Store the answer with the customer ID and the date.
- Keep it to one question, optional or required by the user's choice. Required questions get more answers but more "other" and random picks; optional ones get fewer but more thoughtful answers. Note which you used, since it changes the data.
- Check with the privacy owner how the answer may be stored and used; it is customer data like any other.

## Writing the question

Wording: "How did you first hear about us?" asks for the first touch. "What made you sign up today?" asks for the trigger. Pick one, and keep it fixed so results compare over time.

Answer format, two options:

- **Open text.** Richer, catches channels you did not think of, but needs coding. Best at the start.
- **Fixed list plus "Other (please say)".** Easier to report. Build the list from what open answers showed. Randomise the order of options if the form tool allows, because the first options get picked more, but keep "Other" fixed at the end.

A starting list to adapt with the user:

```text
Search engine
Friend, colleague or family
Social media post (not an ad)
Social media ad
Podcast or video
Newsletter or blog
Online community or forum
Event or talk
Review or comparison site
Other (please say): ____
```

## Coding open answers

Make a code book: each code, its definition, and examples. Then code every answer, including "Other".

```text
code               definition                                   examples
word_of_mouth      a named person told them                      "my coworker", "friend recommended"
podcast            any podcast or audio show                     "heard you on <show>"
community          forum, group, chat, social group              "a group I'm in", "a forum thread"
search             typed a search                                "searched for invoicing tool"
unclear            cannot tell                                    "internet", "online", "don't remember"
```

Where possible, have two people code the same sample and compare. Where they disagree, tighten the definitions. If an agent codes the answers, a person should still review a sample, and every code should be traceable to the original text.

## Compare with tracked attribution

Put the two views side by side for the same new customers and the same period:

```text
Hypothetical, share of new customers
channel            self-reported    tracked (first touch)
search                  22%              41%
word of mouth           25%               -
podcast                 12%               -
social (organic+ad)     18%              14%
direct / unclear        10%              38%
other                   13%               7%
```

How to read it:

- Channels high in self-reported but absent in tracking (word of mouth, podcasts) are the ones tracking misses. People who hear about you this way often search for the name or type the address, so they show up as search or direct.
- Search can be the route rather than the reason. Someone told by a friend may still find the site by searching.
- Self-reports are also biased: people forget, pick the first option, or name the most recent thing. Treat the numbers as directional, not exact.
- Compare like with like. If only 40% of customers answered, compute the tracked column for those same customers, not for everyone, and say what share answered. Customers who skip the question may differ from those who answer.

## Using the result

Use it to decide what to test, not as a final verdict. If podcasts look large in self-reports but cannot be tracked, a test such as a unique offer code or a holdout by region gives firmer evidence. Report both views in the dashboard notes so leaders see the whole picture.

## Ask before acting

Adding a question to signup or checkout changes a live form and can affect conversion. The agent drafts the question, the list and the code book. It does not edit forms, publish surveys or email customers without the user's OK.
