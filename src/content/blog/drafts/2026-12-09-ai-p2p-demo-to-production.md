---
title: "AI P2P: Every Agent Needs a Track From Demo to Production"
date: 2026-12-09T09:00:00Z
permalink: "2026/12/09/ai-p2p-demo-to-production"
description: "Agents are easy to demo and hard to trust. AI P2P is the four-stage track I use to take one from demo to prototype to pilot to production."
featured: /images/2026/12/ai-p2p-demo-to-production-banner.jpg
draft: true
tags:
  - ai-agents
  - governance
  - adoption
  - business-intelligence
  - microsoft-fabric
  - semantic-models
# Editor-only: EMP episode that inspired the post (not rendered on site)
source:
  episode: 583
  title: "When Leadership Builds - Part 1"
  notion: "https://app.notion.com/p/406e74c69c1880aca144ee6da9dbe4c6"
  transcript: "transcripts/ep-583.txt"
---

Building an agent that looks great in a meeting takes an afternoon now. Somebody shares their screen, types a question, and the agent answers with a clean chart and a confident paragraph. The room nods. Somebody asks, "Can we roll this out to the sales team?"

That's the moment I slow down. If you asked me to roll that agent out today and have everyone trust it, my honest answer would be: we can pilot it, but I'm not going any farther than that yet.

That isn't me being anti-agent. I build them every week. It's that the demo answered one question, *is this possible?*, and the room heard an answer to a different one, *is this ready?*

A while back I started calling the fix **AI P2P: AI prototype to production**. I first used it for the [prototypes leadership builds without the BI team](/2026/11/16/no-flat-ground/), the path that gets those apps back onto governed data. The longer I use the name, the more I think it applies to every agent we build, including our own.

My position: **AI P2P is a track, not a ticket.** Every agent moves through four stages: demo, prototype, pilot, production. Each stage proves exactly one thing, and nothing moves to the next stage until it passes that stage's gate.

![An agent figure on the left moving right along a flowing line through four gates in a row. The first gate is a faint dotted outline and each one after it is more solid, ending in a bold frame. Past the last gate sit two data table cards and a rising bar chart](/images/2026/12/ai-p2p-demo-to-production-banner.jpg)

## Why agents need a track at all

For reports, we already know what the end of the road looks like. Something gets promoted, then certified, and anyone who opens it can verify the number. That track took us the better part of 10 years to build, and it's the reason people trust what we publish.

Agents don't have that track yet. What they have is speed. I'll admit it: when an agent writes the code behind something I asked for, I'm usually not reading every line. I'm assuming it followed best practices. Building is fast now. Knowing whether it's right is still on us, and nothing about the agent forces that step.

So people skip stages. The demo goes straight to a Teams channel. The prototype that works on my laptop becomes "the sales agent." Nobody decided that. It just happened, because nothing told it to stop.

A track tells it to stop. More importantly, it tells you what has to be true before it moves.

## Stage 1: The demo proves it's possible

A demo is a sales tool, and that's fine. I build demos constantly. When a prospect describes a Fabric problem, I'd rather build it out quickly and show them than send a slide deck. The real value of these tools isn't the bar chart they draw. It's how much they compress the time between an idea and something you can look at.

But a demo is built to look right, and agents are very good at looking right. The layout is aligned, the colors match, the answer reads well. Then you click on something and the number underneath is screwy.

**What it proves:** the idea can work.
**Who it's for:** the room.
**The gate:** somebody names a real person and a real workflow that would use it. "The sales team" doesn't count. "Regional managers, every Monday, checking pipeline against target" does. If nobody can say that, the demo did its job and it stays a demo. That's not a failure. Plenty of demos should never go any farther.

## Stage 2: The prototype proves it's useful to one person

The prototype is the agent working for its builder. Usually that's me, on my own data, for something I need to see right now.

That's exactly why it works. I have agents that kick off when I change the status of a meeting. I know that, because I built it. Somebody else changing that status wouldn't know they just triggered an agent. It works for the individual, and none of it is written down. The prototype runs on what I know.

Hand that prototype to someone else and it falls apart. Not because the agent changed, but because they don't know what I know.

**What it proves:** the agent saves one person real time on a real task.
**Who it's for:** the builder.
**The gate:** write down everything only you know. The instructions, the data it reads, the terms it uses, the things it must never do. If you can't put that on a page, the agent isn't ready for a second user. If you can, you've written most of its [instructions](/2026/09/23/a-data-agent-should-be-a-sub-agent/) already.

![A person working at a desk on the left with a small agent node beside them. Three thought bubbles float above the lines running right, carrying what the builder knows into a second agent node and a written document tucked into a folder on the right](/images/2026/12/ai-p2p-demo-to-production-tacit.jpg)

## Stage 3: The pilot proves it holds up with real questions

This is the stage people skip, and it's the one that matters most.

When an agent answers a question, three things go in. There are the instructions I wrote. There's the data source, which hopefully we prepped. And there's the user's question, the known unknown. I only control one of those three. A demo hides that, because the person typing the questions is the person who built it.

A pilot is where you find out what people actually ask. So keep it narrow on purpose. One persona, one workflow. I'm not building a data agent for the organization. I'm building a sales agent for regional managers. Limit what each agent is responsible for, and let orchestration handle the rest.

Then iterate on real questions, not imagined ones. Here's the mistake I see most: the instructions carry one example question, and everyone assumes the agent will generalize. One example is a single record. What the agent needs is closer to a training set. Here are the kinds of questions we'll get, and here's the answer we expect for each.

I keep that as a page next to the agent's instructions, and it grows every week of the pilot:

```markdown
## Pilot question set: Regional sales agent

Persona: regional sales managers, Monday pipeline review
Source of truth: Sales semantic model (certified)

| Question a manager actually asked         | Expected answer comes from                  | Status |
|-------------------------------------------|---------------------------------------------|--------|
| How is my region tracking against target? | Pipeline vs Target card, filtered to region | Pass   |
| Which reps haven't logged activity?       | Activity table, last 7 days                 | Fail: used created date |
| What closed last week in my region?       | Closed Won measure, region filter           | Pass   |

Rule: a Fail gets an instruction fix, then the whole set is re-run.
```

Every row on that page is a question a real user typed. Every Fail becomes an instruction change, and then the whole set runs again, because fixing one answer has a way of breaking another. It isn't glamorous work. It's what turns a demo into something you'd put your name on.

**What it proves:** the agent gives the right answer to the questions real users ask, consistently.
**Who it's for:** one persona.
**The gate:** the question set passes, and the numbers match the certified model. Not most of the time. Every run. An agent that's usually right gets abandoned the first time it's wrong in front of somebody's boss.

![A group of three people on the left with speech bubbles, their questions flowing along lines into an agent figure in the center. On the right, a column of question rows each marked with check circles, the last one still faint, connected below to three data table cards](/images/2026/12/ai-p2p-demo-to-production-pilot.jpg)

## Stage 4: Production proves the organization can trust it

Production isn't "more users." It's a different promise. In production, other people depend on the same consistent output, and that's the point where an agent needs to be governed and managed like any other shared asset.

Three things change.

**It reads from the source of truth.** A pilot can get away with a curated table. A production agent reads from the same certified semantic model as everything else, so its number and the report's number are the same number. If they ever disagree, you have a trust problem, not an agent problem.

**It's built for the people consuming it, not the people building it.** Agents make it so easy to build that we start building for ourselves. Production is where the discipline comes back: does it answer what the persona needs, in the place they already work?

**The last step is always validation.** Not design, not polish. I'll be honest: I don't read every line an agent generates, and I can't validate the code itself every time. What I can validate is the output, against numbers I trust. If a thing is worth someone else's money, it gets a real harness: proper context, the skills it needs, the connection to the model, and a validation step that proves the answer before anyone sees it. I've written about [clicking everything before you ship](/2026/10/16/one-visual-was-never-the-job/), and agents need the same habit.

**What it proves:** the organization can depend on it.
**Who it's for:** everyone the persona represents.
**The gate:** it's on the governed track, with an owner, a source of truth, and a validation step that runs every time it changes.

## The track is a data governance job

Who owns this? For me, data governance. The group that decided what certified means for a report should decide what production means for an agent. And the goal is the same one it's always been: take the prototypes and the random things people build to understand their data, and put them on a track that scales with the data you already have.

That's why I want AI P2P on the data governance track from day one. Not as a gate that says no, but as the path that says *here's how this becomes real*. Build as many prototypes as you want. I'll actively encourage it. The prototype just can't be the end of the road.

## Put your agents on the track this week

1. **List every agent your team has built.** Demos, personal helpers, the one in the Teams channel. All of them.
2. **Label each one with a stage.** Be honest. Most will be demos or prototypes, and at least one will be acting like production without having earned it.
3. **For each prototype, write the page of what only the builder knows.** That page is the gate to a second user.
4. **Pick one agent and run a real pilot.** One persona, one workflow, and a question set built from what they actually ask.
5. **Bring the track to your data governance group.** Ask them to define the production gate for agents the same way they defined certified for reports.

## Takeaways

- A demo proves an agent is possible. It doesn't prove it's ready, and the room usually hears the second thing.
- **AI P2P** is a four-stage track: demo, prototype, pilot, production. Each stage proves one thing and has one gate.
- A prototype runs on what its builder knows. Write that down before anyone else uses it.
- The pilot is the stage people skip. Keep it to one persona and iterate on a question set built from real questions.
- Production means one source of truth, built for the consumer, with validation as the last step every time.
- Data governance owns the track, the same way it owns certified.

**Key takeaway:** this week, label every agent your team has built with its stage, and pick one prototype to put through a real pilot.

My prediction: within a year, "what stage is it in?" will be the first question a BI team asks about any agent, the same way "is it certified?" is the first question about a report. The teams that skip the pilot will learn about their agent's mistakes from a VP. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
