---
title: "Measure Assistants the Way We Sold Power BI"
date: 2026-12-24T09:00:00Z
permalink: "2026/12/24/measure-assistants-like-power-bi"
description: "Power BI got funded on before-and-after math: hours of manual work down to one. Measure assistants the same way, then roll it up into time and money."
featured: /images/2026/12/measure-assistants-like-power-bi-banner.jpg
draft: true
tags:
  - adoption
  - power-bi
  - business-intelligence
  - data-culture
  - ai-agents
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 5
  partTitle: "Measure Assistants Like Power BI"
# Editor-only (not rendered). Primary source is Tommy's own turns on a private Dec 10 client call
# (anonymized; raw transcript stays out of this repo). ep 582 L164 (face of the data and the business);
# L166 ("most set up") is already spent in Amnesty, Then Champions, so it's linked, not repeated.
source:
  episode: 582
  title: "What is Shadow AI?"
  notion: "https://app.notion.com/p/406e74c69c1880728dfaea83d4a3ca59"
  transcript: "transcripts/ep-582.txt"
---

Swap "AI" in for "BI" in an enablement conversation and most of the questions stay the same. Are people using it? How are they using it? We need to measure success.

And then, once you know people are using it: okay, now what?

We've answered that question before. **Measure every assistant with the same before-and-after math that got Power BI funded, then roll it up into one line leadership can read: AI saved us X hours and Y dollars.**

![On the left, a messy stack of overlapping spreadsheet sheets flows through a single solid assistant node and comes out as one clean sheet, next to a bar chart with one tall bar and one short bar](/images/2026/12/measure-assistants-like-power-bi-banner.jpg)

## We've done this before

Ten years ago, a lot of Power BI work was taking over people's Excel reports.

Say an analyst spends 20 hours a week stitching 18 pivot tables into one report. We build a Power BI report, and now it takes them an hour. That before-and-after was a big part of why companies invested in Power BI. Someone could stand up in a budget meeting and say "20 hours, now 1."

Assistants get the same case, and they reach further. A Power Automate flow creates the PDF. An assistant can take on the steps in between, like reviewing the work and approving it before it goes out. Those hours never showed up in an automation business case.

In [the first post in this series](/2026/12/15/hand-out-assistants-not-chat/), I said usage numbers can't tell you whether AI is saving you anything. This is what can.

## The before-and-after math

Here's the whole calculation, using that same analyst. Say the report runs every week, and their loaded cost is $60 an hour.

| | Before | After |
|---|---|---|
| Hours each run | 20 | 1 |
| Runs per year | 52 | 52 |
| Hours per year | 1,040 | 52 |

That's 988 hours a year back. At $60 an hour, it's about $59,000.

Two things I'd add for assistants that you didn't always need for reports. First, count the rework. If the old process went through four rounds before anyone signed off, and the assistant gets it right in one, that's hours too. Second, count the after number honestly. The hour someone spends checking the assistant's output is part of the after.

Don't round up. The first time someone in finance checks one of these numbers and it holds, every number after it gets easier to believe.

![Two bars on a baseline. On the left, a tall outlined bar with a large clock above it. On the right, a short solid teal bar with a small clock above it, and a curved arrow running from the tall bar down to the short one](/images/2026/12/measure-assistants-like-power-bi-before-after.jpg)

## Get the before number at intake

The question I'd ask about every assistant is: how do we measure the efficiency here? How do we measure success?

Ask it before you build. Once the assistant is live, nobody remembers exactly how long the old way took, and the before number turns into a guess. That's why the pitch form in part 3 of this series asks for hours each time and how often the job runs.

For the before number, I'd take what the team reports in its pitch and check it against one real run of the old process. For the after number, I'd use the assistant's own run history for a month, plus a spot check on how long people spend reviewing what it produces. Self-reported numbers are fine for deciding what to build. For the number that goes to leadership, I want at least one measured run behind it.

## Roll it up

One assistant saving 988 hours is a nice story. Leadership needs the sentence: **what we do with AI saved us X of time and Y of money.**

So once a quarter, put every live assistant on one line:

- What it does, in the team's words.
- Hours saved this quarter, and the dollars at a loaded rate.
- Whether it still clears the bar from part 2 of this series.

A single line might read: "Weekly sales file cleanup. 6 hours down to 1. 65 hours saved this quarter, about $3,900." Nobody needs a chart to understand that.

Then total it. That total is the first line of the update to whoever owns the AI budget. The detail is there for anyone who asks, and the small lines add up faster than people expect. 10 assistants each saving 65 hours a quarter is 650 hours, more than one full-time person's entire quarter.

The roll-up does a second job. It tells you which assistants have stopped earning their spot. If one dropped below the bar two quarters in a row, either the work changed or people stopped using it. Either way, that's a conversation, and it frees up time for the next pitch on the list.

![Five small assistant nodes on the left, each feeding its own small bar. Flowing lines carry all five bars into one larger summary chart with rising bars on the right](/images/2026/12/measure-assistants-like-power-bi-rollup.jpg)

## Data people already know how

None of this is new to anyone who has run a BI program. Our job in BI was always to be the face of the data and the face of the business at the same time. You couldn't build a report and live in the corner. You had to hear the pain points, watch how people used what you built, and prove it was worth it.

That's why I said in [Amnesty, Then Champions](/2026/12/11/amnesty-then-champions/) that people who've been in data a while are the most set up for AI enablement. Measurement is the clearest example. The data team has been setting usage thresholds and promoting the reports that proved themselves for years.

So I'd hand the roll-up to the data team. They already own the numbers leadership trusts. Adding one more set is the easy part.

## How I'd start

1. For every assistant live today, write down the before number: hours each run and runs per year. If nobody recorded it, ask the team and time one run of the old way.
2. Pull the after number from a month of the assistant's runs, including review time.
3. Multiply out to a year, then by a loaded hourly cost.
4. Put each assistant on one line, and total it.
5. Make the before number a required field on every pitch from now on.

Once an assistant proves its number, the next question is who it belongs to. If it lives in one person's account, the hours leave when they do. That's the last post in this series.

## Takeaways

- The questions about AI adoption are the questions we answered for BI. Reuse the answers.
- Measure each assistant with before-and-after hours, times how often the job runs.
- Count rework and review time, and don't round up.
- Capture the before number at intake, before anything gets built.
- Roll it up once a quarter into one sentence: AI saved us X hours and Y dollars.
- Give the roll-up to the data team. They already own the numbers leadership trusts.

**Key takeaway:** pick your best assistant this week and write its before and after hours on one line. If you can't fill in the before column, start capturing it on every new pitch.

My prediction: the AI budget conversations that go smoothly next year will open with one sentence of hours and dollars, the same way the Power BI ones did ten years ago. The ones that open with adoption charts will get the follow-up question. If you're already rolling up AI savings, I'd love to hear how you're counting. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.

<!--
Meta description: Power BI got funded on before-and-after math: hours of manual work down to one. Measure assistants the same way, then roll it up into time and money.

Topic tags: Adoption, Power BI, Business Intelligence, Data Culture, AI Agents
-->
