---
title: "Priority Goes to the Pain: Pick the Five Assistants Worth Building"
date: 2026-12-17T09:00:00Z
permalink: "2026/12/17/priority-goes-to-the-pain"
description: "Your AI team's first requests will be small, like a spell checker. Rank the five biggest pain points this year and build for those first."
featured: /images/2026/12/priority-goes-to-the-pain-banner.jpg
draft: false
tags:
  - adoption
  - ai-agents
  - data-culture
  - governance
  - business-intelligence
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 2
  partTitle: "Priority Goes to the Pain"
# Editor-only (not rendered). Primary source is Tommy's own turns on a private Dec 10 client call
# (anonymized; raw transcript stays out of this repo). ep 551 L152-160 is the managed self-service threshold story.
source:
  episode: 551
  title: "Return of the Composite Model"
  notion: "https://app.notion.com/p/397e74c69c1880c1a136e61002b041b1"
  transcript: "transcripts/ep-551.txt"
---

In [the first post in this series](/2026/12/15/hand-out-assistants-not-chat/), I said to start with one team and one weekly job, and that picking the next team is the hard part. Here's why it's hard. The moment you hand out a useful assistant, the requests start, and a lot of them are small.

"I need something to spell check for me."

That's the kind of request I mean. It's easy to say yes to. It's quick, it's safe, and nobody gets hurt. It's also how an AI team's year disappears.

Here's my position. **Your AI team's time goes to the biggest pain points in the company, ranked, and nothing gets built until it clears a bar.** Five a year is plenty.

![Many small scattered request dots on the left funnel through a narrow gate into five solid assistant nodes, each feeding into a rising bar chart on the right](/images/2026/12/priority-goes-to-the-pain-banner.jpg)

## The spell-check trap

Small requests feel productive. Each one takes a day or two, the person who asked is happy, and you get to say you shipped something.

Do that for a quarter and add it up. You've built a dozen assistants that save a few minutes each, for one person each. Nobody's work stream changed. And when leadership asks what AI did for the company this year, you've got a list of conveniences.

Most of those requests are already covered by the tools people have. A spell checker is a feature someone already ships.

There's a capacity problem too. Nobody on your AI team should spend every day of the year building one-off agents. Somebody has to support the ones you already shipped, and somebody has to go after the work that hurts.

## Ask about pain

When I start with a new client, my understanding of their data is basically zero. Before any number on a dashboard means anything to me, I have to learn their pain points and their thresholds: which numbers matter to them, and what it means when those numbers move.

Assistants work the same way. The question I'd ask every team is: **what are your biggest pain points?**

That question gets you the work that eats people's week. It's the process someone dreads every month, or the review that keeps bouncing back before anyone signs it.

Then come two follow-ups. Do we have an assistant that goes straight at that? And how would we measure it? Hold on to that second question. Measurement gets its own post later in this series.

## Five a year

You can't build for every pain point you hear. So name the five ways your company struggles most this year, and give those your attention first.

Why five? It's small enough that a small AI team can deliver all of them in a year, and big enough to reach more than one department. It also turns a pile of requests into a plan you can show leadership.

To rank them, I'd look at three things for each pain point:

- How many hours it takes each time.
- How often it runs.
- How many rounds of rework it goes through before it's right.

Say a team tells you about a process that takes 25 hours every time, and it gets refined 15 times before anyone signs off. If it runs every month, that's 300 hours a year before you count the rework. That's your first candidate. That one ranks itself.

The rework count matters as much as the hours. Work that gets redone over and over usually means the rules live in someone's head, and rules in someone's head are exactly what you can write into an assistant's instructions.

Who owns the list? I'd have the AI team build the ranking from what the teams report, and have leadership sign it. The signature matters. When someone asks why their request isn't being built, the answer is a list leadership agreed to.

![Five horizontal bars sorted from longest to shortest, each starting with a clock sized to match. The longest bar is solid teal, and a dotted line connects it to a single assistant node](/images/2026/12/priority-goes-to-the-pain-ranked.jpg)

## Set a bar before you build

Ranking gives you the order. You also need a minimum. An assistant has to clear a standard before it gets built: say it has to save 15 hours a month, or produce something the business already knows it needs.

We've done this before. On one of my bigger Power BI projects, business teams built their own composite models and reports on top of our gold semantic models, in workspaces set aside for that. The data team didn't love it, so the handshake involved usage. We watched the audit log. When a business report hit a usage threshold over a set period, we investigated. If a department was clearly relying on it, we brought it into the data team's environment, because it had proven it was essential.

That's [managed self-service](/2026/11/30/managed-self-service-just-left-the-report/), and the rule carries straight over to assistants. Usage and hours earn the build.

The same project taught me a second thing. Once we were investigating, we went after whatever was manual and taking up a lot of people's time. The threshold told us where to look. The manual hours told us what to fix.

![A horizontal teal threshold line across the frame. Below it, many faded gray dots. Above it, four solid dots connect by flowing lines to one assistant node](/images/2026/12/priority-goes-to-the-pain-threshold.jpg)

## Saying no to the team that wants its own

Here's the part people won't like. I wouldn't want just any team building its own Copilot agent outside the list. They can bring me the use case, and I'll listen, and it has to meet the same standard as everything else.

The people already using AI on their own are your best enablement network. I wrote about that in [Amnesty, Then Champions](/2026/12/11/amnesty-then-champions/). Their experiments are how you find the pain in the first place. The list is the decision about what the company builds, supports, and measures.

So when you say no, say it with the list in hand. Their request goes into the intake for the next ranking, with their hours attached. If it beats something on the list, it moves up. If it doesn't, they know exactly why.

Saying no protects your focus. Keeping that team interested takes something else, and that's the next post in this series: how to make teams want what you build and ask for it the right way.

## How I'd run it this quarter

1. Ask every team the same question: what are your biggest pain points this year?
2. For each one, get the hours each time, how often it runs, and how many rounds of rework it takes.
3. Rank them across teams and take the top five. Get leadership to sign the list.
4. Set the bar. Mine would be something like 15 hours a month saved.
5. Build number one first. Log everything else with its hours for the next ranking.

## Takeaways

- Small requests are easy yeses that add up to nothing leadership can see.
- Ask teams about their biggest pain points. That's where the hours are.
- Name five ways the company struggles this year, and rank them by hours and rework.
- Set a bar before anything gets built, the same way managed self-service used usage thresholds.
- Say no with the list in hand, and log every request with its hours for the next ranking.

**Key takeaway:** this week, ask one team for its biggest pain point and how many hours it takes every time it comes around. Write the number down.

My prediction: at next year's budget conversation, the AI teams that can show a ranked list of five, with hours beside each one, will keep their funding. If you're building your list right now, I'd love to hear what made your top five. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.

<!--
Meta description: Your AI team's first requests will be small, like a spell checker. Rank the five biggest pain points this year and build for those first.

Topic tags: Adoption, AI Agents, Data Culture, Governance, Business Intelligence
-->
