---
title: "Creating Agents: Prototype to Product (AI P2P)"
date: 2026-12-09T09:00:00Z
permalink: "2026/12/09/creating-agents-prototype-to-product"
description: "An agent demo takes an afternoon. A product takes a track. AI P2P is how I move an agent from demo to prototype to pilot to a real product."
featured: /images/2026/12/creating-agents-prototype-to-product-banner.jpg
draft: false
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

Building an agent that looks great in a meeting takes an afternoon now. Somebody shares their screen, types a question, and the agent comes back with a clean chart and a confident paragraph. The room nods. Then someone asks, "Can we roll this out to the sales team?"

That's where I slow down. If you asked me to roll that agent out today and have everyone trust it, I'd tell you we can pilot it, and I'm not going any farther than that yet.

I build agents every week, and I still slow down here. The demo answered one question: is this possible? The room heard an answer to a harder one: is this ready?

I've been calling the fix **AI P2P: creating agents, prototype to product**. I first used the name for [the apps leadership builds without the BI team](/2026/11/16/no-flat-ground/), and the path that gets them back onto governed data. The more I use it, the more I think it covers every agent we build, our own included. And I've settled on what the second P stands for. It's the product: the thing people depend on.

My position is simple. **AI P2P is a track with four stages: demo, prototype, pilot, product.** Each stage proves one thing. Nothing moves up until it passes that stage's gate.

![An agent figure on the left moving right along a flowing line through four gates in a row. The first gate is a faint dotted outline and each one after it is more solid, ending in a bold frame. Past the last gate sit two data table cards and a rising bar chart](/images/2026/12/creating-agents-prototype-to-product-banner.jpg)

## Why agents need a track

Reports already have one. Something gets promoted, then certified, and anyone who opens it can check the number. That track took us the better part of 10 years to build. It's why people trust what we publish.

Agents don't have that yet. What they have is speed. I'll admit it: when an agent writes the code behind something I asked for, I usually don't read every line. I assume it followed best practices. Building is fast now. Knowing whether the result is right is still my job, and nothing about the agent makes me do it.

So stages get skipped. The demo lands in a Teams channel. The prototype that works on my laptop gets called "the sales agent." Nobody decided that. It just happened, because nothing said stop.

A track says stop. Better, it says what has to be true before the agent moves.

## Stage 1: The demo proves it's possible

A demo is a sales tool, and I'm fine with that. I build them constantly. When a prospect describes a Fabric problem, I'd rather build it out quickly and show them than send a slide deck. [Fabric Task Flow Studio](/2026/08/21/fabric-task-flow-studio/) gets a lot of that work from me. The value of these tools is how much they shrink the time between an idea and something you can look at.

The catch is that a demo is built to look right, and agents are very good at looking right. The layout lines up, the colors match, the answer reads well. Then you click on something and the number underneath is wrong.

The audience for a demo is the room. **Gate:** somebody names a real person and a real workflow that would use it. "The sales team" doesn't count. "Regional managers, every Monday, checking pipeline against target" does. If nobody can say that, the demo has done its job and it stays a demo. Plenty of demos should stop right there, and that's fine. Some ideas belong in a [research garage](/2026/11/04/the-agent-builds-the-app-faster/) and nowhere else.

## Stage 2: The prototype proves it's useful to one person

The prototype is the agent working for whoever built it. Usually that's me, on my own data, for something I need to see right now.

That's exactly why it works. I have agents that kick off when I change the status of a meeting. I know that because I built it. Someone else changing that status would have no idea they just triggered an agent. It works for the individual, and none of it is written down. The prototype runs on what I know.

Hand it to someone else and it falls apart, because the new user doesn't know what I know.

**Gate:** write down everything only you know. The instructions, the data it reads, the terms it uses, the things it must never do. If you can't fit that on a page, the agent isn't ready for a second user. If you can, you've written most of its [instructions](/2026/09/23/a-data-agent-should-be-a-sub-agent/) already, and you've started its [context harness](/2026/09/25/context-harness-execution-harness/).

![A person working at a desk on the left with a small agent node beside them. Three thought bubbles float above the lines running right, carrying what the builder knows into a second agent node and a written document tucked into a folder on the right](/images/2026/12/creating-agents-prototype-to-product-tacit.jpg)

## Stage 3: Iterate in a pilot until it holds up

This is the stage people skip, and it matters most.

Three things go into every answer an agent gives. There are the instructions I wrote. There's the data source, which hopefully we prepped. And there's the user's question, the known unknown. I control one of the three. A demo hides that, because the person typing the questions is the person who built it.

A pilot is where you find out what people actually ask, so I keep it narrow on purpose. One persona, one workflow. I'm not building a data agent for the organization. I'm building a sales agent for regional managers. Each agent gets a small job, and orchestration handles the rest.

Then iterate on real questions. The mistake I see most often is instructions with one example question and an assumption that the agent will generalize. One example is a single record. The agent needs something closer to a training set: the kinds of questions we'll get, and the answer we expect for each.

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

Every row is a question a real user typed. Every Fail becomes an instruction change, and then the whole set runs again, because fixing one answer can break another. It's slow, boring work, and it's the part that lets you put your name on the agent.

The full template is in the prompts library if you want to copy it.

**Gate:** the question set passes every run, and the numbers match the certified model. An agent that's usually right gets dropped the first time it's wrong in front of somebody's boss.

![A group of three people on the left with speech bubbles, their questions flowing along lines into an agent figure in the center. On the right, a column of question rows each marked with check circles, the last one still faint, connected below to three data table cards](/images/2026/12/creating-agents-prototype-to-product-pilot.jpg)

## Stage 4: The product earns the organization's trust

A product is something other people depend on for the same consistent output. That's when an agent needs to be governed and managed like any other shared asset, the same rule I use for [team skills](/2026/07/23/agent-skills-are-the-new-theme-files/).

Three things change at this stage.

It reads from the source of truth. A pilot can get away with a curated table. A product reads from the same certified semantic model as everything else, so the agent's number and the report's number are the same number. If you're not sure what access that takes, I broke down [what an agent needs to read your model](/2026/12/04/what-does-an-agent-need-to-read-your-model/).

It's built for the people using it. Agents make building so easy that we start building for ourselves. The product stage is where that discipline comes back: does it answer what the persona needs, in the place they already work?

And the last step is always validation. Design and polish come before it. I can't check every line of code an agent writes, but I can check the output against numbers I trust. If it's worth someone else's money, it gets a real harness: proper context, the skills it needs, the connection to the model, and a validation step that proves the answer before anyone sees it. I've written about [clicking everything before you ship](/2026/10/16/one-visual-was-never-the-job/), and agents need the same habit. So do the [asserts that gate an agent's Fabric work](/2026/08/17/dont-let-your-agent-touch-fabric/).

**Gate:** it's on the governed track, with an owner, a source of truth, and a validation step that runs every time it changes.

## Who owns the track

For me, data governance owns it. The group that decided what certified means for a report should decide what product means for an agent. The goal hasn't changed: take the prototypes and the random things people build to understand their data, and put them on a track that grows with the data you already have.

That's why I want AI P2P on the data governance track from day one. Build as many prototypes as you want. I'll actively encourage it. The track is how one of them becomes something the organization runs on, and the prototype can't be the end of the road.

## Put your agents on the track this week

1. **List every agent your team has built.** Demos, personal helpers, the one in the Teams channel. All of them.
2. **Label each one with a stage.** Be honest. Most will be demos or prototypes, and at least one will be acting like a product without having earned it.
3. **For each prototype, write the page of what only the builder knows.** That page is the gate to a second user.
4. **Pick one agent and run a real pilot.** One persona, one workflow, and a question set built from what they actually ask.
5. **Take the track to your data governance group.** Ask them to define the product gate for agents the way they defined certified for reports.

## Takeaways

- A demo proves an agent is possible. The room usually hears "ready."
- **AI P2P** is a four-stage track: demo, prototype, pilot, product. Each stage proves one thing and has one gate.
- A prototype runs on what its builder knows. Write that down before anyone else uses it.
- The pilot is the stage people skip. Keep it to one persona and iterate on a question set built from real questions.
- A product reads from one source of truth, is built for the people using it, and ends with validation every time.
- Data governance owns the track, the same way it owns certified.

**Key takeaway:** this week, label every agent your team has built with its stage, and pick one prototype to put through a real pilot.

My prediction: within a year, "what stage is it in?" will be the first question a BI team asks about any agent, the same way "is it certified?" is the first question about a report. The teams that skip the pilot will hear about their agent's mistakes from a VP. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
