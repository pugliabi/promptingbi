---
title: "Three Fabric Gifts I Built for Mike Carlo (and for You)"
date: 2026-12-28T09:00:00Z
permalink: "2026/12/28/three-fabric-gifts"
description: "42 agent skills for Fabric and Power BI, a monthly active agents tracker for your tenant, and an app that builds custom visuals from a sentence or a sketch."
featured: /images/2026/12/three-fabric-gifts-banner.jpg
draft: false
# The skill excerpts below live in full in the dicarlo-skill-pack repo.
promptsExempt: true
tags:
  - power-bi
  - microsoft-fabric
  - agent-skills
  - ai-agents
  - data-visualization
  - governance
source:
  episode: 592
  title: "Fabric Secret Santa!"
  notion: "https://app.notion.com/p/409e74c69c1880578bfaca8f5e00fd0a"
  youtube: "https://www.youtube.com/watch?v=TRoO3cZegEU"
  transcript: "transcripts/ep-592.txt"
---

Every December, my friend [Mike Carlo](https://www.linkedin.com/in/michaelcarlo/) and I do a Fabric Secret Santa on the Explicit Measures podcast. We each bring three gifts, built around whatever the other one has been complaining about all year.

For years those gifts were wishes. Wouldn't it be cool if Fabric could do this? We'd describe the thing, and that was the gift.

This year we made a rule: build something real. I built Mike three things, and all three are public on GitHub for you to try:

1. **[DiCarlo Skill Pack](https://github.com/pugliabi/dicarlo-skill-pack)**: 42 agent skills for Fabric and Power BI, every one of them based on something Mike has said.
2. **[Agent Ops for Fabric](https://github.com/pugliabi/fabric-agent-ops)**: a count of the AI agents working in your tenant, and what each one is doing.
3. **[Power BI Visual Forge](https://github.com/pugliabi/powerbi-visual-forge)**: an app that builds a real custom visual from a sentence, a picture, or a sketch.

That's the order I gave them in. I saved my favorite for last.

![Three open gift boxes growing in size from left to right: the first holds document cards, the second holds connected robot nodes and a line chart, and the third, solid teal, opens into a bar chart, a dot plot, and a radar chart](/images/2026/12/three-fabric-gifts-banner.jpg)

## Gift one: the DiCarlo Skill Pack

If you've talked to Mike for more than ten minutes, you've heard his greatest hits. Don't ask the data, build the report. Command line first. Stop copying all of production into test. He's right, and I have the transcripts to prove how often he says it.

So I took a year of Mike's opinions and turned them into **skills**. I've said plenty about why [skills are the new theme files](/2026/07/23/agent-skills-are-the-new-theme-files/). A skill is a folder of instructions an agent reads when the job calls for it. Strong opinions fit right in.

![A solid teal podcast microphone sends speech bubbles along dotted lines into a grid of six document cards, each with its own small icon](/images/2026/12/three-fabric-gifts-skill-pack.jpg)

There are 42 of them, in seven sections: reports and visuals, semantic models, Fabric as a backend, data engineering, governance, working with agents, and two just for the show. The README lists what each skill does, one thing you could type to set it off, and the episodes where the idea came from.

Why 42? It's the answer to everything. Obviously.

### The ones I'd open first

**`dont-ask-build`** is my favorite, because it's the most Mike thing in the pack. Ask an agent "what were sales last month?" and most of them hand you a number. This one points you to the report that already answers it, or builds the measure and visual that will. Here's how the skill opens:

```markdown
# Don't ask, build

An agent that answers "what were sales last month?" with a number has
produced something nobody can test, reuse or trust tomorrow. Ask again
next week and it reasons from scratch and may say something different.
The better answer is a thing: a report page or a measure that holds the
answer, that someone can check, and that is still there next time.

So the agent's job is to build the system that answers, not to be the answer.
```

**`report-grill-me`** interviews a report's owner, one question at a time. Why does this exist? Who opens it on Monday? What do they do when that card drops? It's based on Matt Pocock's grill-me, which I [wrote about in September](/2026/09/21/a-skill-md-is-not-wisdom/), pointed at Power BI. You end up with a brief and a small skill saved next to the report, so the next agent doesn't start cold.

**`representative-slice`** is for your test lakehouse, which doesn't need to be a full copy of prod. A full copy is expensive, and it puts sensitive data in front of people who shouldn't have it. This skill builds a smaller copy: a recent window, every related row, the awkward edge cases kept on purpose, and the sensitive fields masked. It also writes down what it did:

```yaml
window: 2024-01-01 to 2025-12-31 on fact_orders.order_date
dimensions:
  dim_product: full
  dim_customer: referenced by sliced facts
edge_cases:
  - 40 orders with null ship_date
  - customer with the most orders, all history
masked: [dim_customer.name, dim_customer.email, fact_orders.note]
```

**`dataflow-to-notebook`** converts a Dataflow Gen2 into a notebook, runs both, and compares the output. Mike took one look and went straight to self-service: let the business user build the dataflow and get it working their way, then have an agent turn it into a notebook your team can maintain. I love that.

**`form-to-fabric`** and **`webhook-inbox`** are for anyone who's bought into [Fabric as a backend](/2026/10/05/fabric-is-best-as-a-backend/). One puts a public form in front of a Fabric SQL database. The other gives your third-party tools one place to send events, with signature checks, duplicate handling, and replay. If Fabric can't take the call directly, the skill tells the agent to use a small relay outside Fabric and say so.

**`flyout-menus`** builds slide-out filter panels from bookmarks, right in your PBIP files. If you've ever named a bookmark "Bookmark 14 final," this one's for you.

Then there are two that have nothing to do with Fabric, and I'd install them anyway:

- **`session-harvester`** asks what you learned at the end of a session and proposes changes to your skills. I'm bringing this one into my Notion setup.
- **`skill-test-bed`** gives a skill test cases, then runs them with the skill and without it. You find out whether the skill helped.

### Did I test them?

Some of them. 25 of the 42 have been through a full round so far, each case run with the skill and without it. On its main conversion case, `dataflow-to-notebook` passed 6 of 6 checks, against 2 of 6 for the same agent without the skill. `session-harvester` showed no lift at all when you ask for a harvest outright, so that one needs a harder test.

I wrote the checks myself, each case ran once, and nothing ran against a live tenant. All of it is in the [test results](https://github.com/pugliabi/dicarlo-skill-pack/blob/main/docs/test-results.md), including the skills that didn't help. The other 17 have test cases waiting to be run.

Install one:

```bash
npx skills add pugliabi/dicarlo-skill-pack --skill dont-ask-build
```

You can swap in `--all`, but I wouldn't start there. Your agent reads every installed skill's description at the start of every session, and 42 new ones can crowd out the skills you already rely on. Pick three.

## Gift two: Agent Ops for Fabric

Microsoft measures everything by monthly active users. Excel, Word, Power BI, all of it. This year Mike started asking about **monthly active agents**.

Agents may already be building notebooks and reading semantic models in your tenant. Do you know how many, or which ones? I'd bet most admins don't.

Mike came up with the metric. I built him the thing that measures it.

<figure>
  <video controls preload="metadata" playsinline poster="/images/2026/12/three-fabric-gifts-agent-ops-tour-poster.jpg" style="width:100%;height:auto;border-radius:6px" aria-label="Captioned, silent tour of Agent Ops for Fabric: what monthly active agents means, the guided install, and each tab of the app">
    <source src="/images/2026/12/three-fabric-gifts-agent-ops-tour.mp4" type="video/mp4" />
  </video>
  <figcaption>The full tour, under two minutes. Captions, no sound. All the data is invented.</figcaption>
</figure>

### What it does

Agent Ops reads the activity log your tenant already keeps, works out which identities look like agents, and counts the ones you confirm. A guided setup deploys everything into a workspace you choose: a lakehouse, two notebooks, a daily pipeline, a small SQL database, a semantic model, a Power BI report, and a Fabric app. Your data stays in your tenant, and no AI model gets called. The suggestions are fixed rules.

![Architecture diagram: the tenant activity log feeds a load notebook, a lakehouse, and a semantic model, which feeds a Power BI report and the Agent Ops Fabric app, while labels saved in the app go to a SQL database that a transform notebook reads](/images/2026/12/three-fabric-gifts-agent-ops-how-it-works.png)

The first tab has your monthly, weekly, and daily active agents. Below that is what those agents **did**. Every event becomes looked, built, ran, or wrote data, against a semantic model, a lakehouse, a report, and so on. "Four agents looked at a semantic model and one built one" tells me a lot more than "we use AI."

![The Active agents tab showing 6 monthly active agents, 6 weekly, and 5 daily, a trend line, a table of surfaces by action, and agents by workspace](/images/2026/12/three-fabric-gifts-agent-ops-active-agents.png)

**Total usage** answers how much. An agent counts once however busy it is, so six active agents could mean six events or eight thousand. **Agent detail** does the same for one agent, which is where you go when one of them looks a little rogue.

![The Total usage tab showing 8,583 events from 6 agents over 30 days, with stacked columns by workload and a table of what agents did in each one](/images/2026/12/three-fabric-gifts-agent-ops-total-usage.png)

### You decide what counts as an agent

The tool suggests, and a person confirms. `sp-claude-marketing` reading and building definitions at random hours? Probably an agent. A service principal that fires at the same time every night and never builds anything? That's a schedule.

![The Review identities tab listing three identities with a suggested label, the evidence behind it, and a form for label, name, owner, and tool](/images/2026/12/three-fabric-gifts-agent-ops-review-identities.png)

Your count starts at **zero** until you label something. That's intentional. Labels apply to the history it already loaded, so you don't have to wait a month for a real number.

There's one catch. If an agent runs under your own sign-in and doesn't identify itself, it looks like you. Two tools sharing one service principal look like one agent. So give every agent its own identity. You should be doing that anyway.

### Install it

You'll need Python 3.11 or later, a workspace on a Fabric capacity, and permission to read the tenant's activity log. Add Node 22 if you want the app; without it you still get the report.

```bash
git clone https://github.com/pugliabi/fabric-agent-ops.git
cd fabric-agent-ops
python install.py
```

It asks its questions up front, and then the install takes about five minutes. There's a full command line as well, because Mike won't use a tool without one. That's `cli-first` from gift one, so the gifts snap together like Legos.

## Gift three: Power BI Visual Forge

This is the one I'm most proud of.

Mike is the visuals guy. For as long as I've known him he's been finding a way to get the visual he wants into Power BI, and it has always been the long way around. I couldn't build him another theme. What if he could just **ask** for a visual? Or draw it? Or paste a picture of one he liked?

That's Visual Forge. You describe a visual, it builds you a real `.pbiviz` file, and you import that into any Power BI report. You don't write any code.

<figure>
  <video controls preload="metadata" playsinline poster="/images/2026/12/three-fabric-gifts-visual-forge-tour-poster.jpg" style="width:100%;height:auto;border-radius:6px" aria-label="Tour of Power BI Visual Forge from installing it, through one sentence, to a finished custom visual">
    <source src="/images/2026/12/three-fabric-gifts-visual-forge-tour.mp4" type="video/mp4" />
  </video>
  <figcaption>From install to a finished visual, with Claude Code doing the AI steps. The waiting is sped up, and each wait shows its real seconds.</figcaption>
</figure>

### Start with a sentence

List the fields your visual takes, then say what you want. "A lollipop chart of sales by product, biggest first." You can paste a picture of a chart instead.

![Typing a request for a lollipop chart into the Ask panel and waiting while Claude Code makes the layouts](/images/2026/12/three-fabric-gifts-visual-forge-ask.gif)

It comes back with two or three working layouts and asks if you meant one of these. I love this step. Ask for a lollipop chart and you get that, one with a target line, and one with the gap to target. Pick the closest one and change anything you want from there.

![Three proposed lollipop charts side by side: a plain ranking, a ranking with target lines, and a ranking with the difference from target](/images/2026/12/three-fabric-gifts-visual-forge-candidates.png)

### Or skip the AI and draw it

Pick a shape, drag it on the canvas, press **Use this layout**. Sketching, editing, testing, and building all work with no agent at all.

![Sketching a line chart and a title on the canvas, then turning the sketch into a working layout](/images/2026/12/three-fabric-gifts-visual-forge-sketch.gif)

### Refine is the secret sauce

With most AI tools you get a first draft, then spend twenty minutes typing "no, a little to the left."

Refining here is like working clay: you push it around until it's close, then it goes in the oven. In Visual Forge you can grab a piece and move it yourself, then press **Refine from my moves**, and the assistant lines up everything else around what you placed. It leaves your pieces where you put them.

![Resizing the lollipop chart by hand, then letting the assistant finish the layout around it](/images/2026/12/three-fabric-gifts-visual-forge-refine-moves.gif)

If you're not sure what's wrong, there are two more buttons. **Refine with questions** asks you three to five questions about the visual and makes all the changes at once. **Check how it looks** has the agent look at a picture of your visual, including at half size, in a dark report, and in high contrast, and tell you what to fix.

![The assistant's review noting that products are sorted alphabetically and target lines cover the dots, with each fix offered as a button](/images/2026/12/three-fabric-gifts-visual-forge-review.png)

It caught two problems in that one: the sort order was wrong, and the target lines were covering the dots.

### It knows its charts

I gave it a lot of data visualization theory. There are guides with standards and a tested layout for 14 kinds of chart, from bullet and bump to variance and waterfall. It'll make the chart you asked for, and it'll tell you when a different one suits your data better.

![A gallery of the fourteen chart types with guides: bullet, bump, distribution, dumbbell, heatmap, line, lollipop, pareto, part to whole, scatter, slope, small multiples, variance, and waterfall](/images/2026/12/three-fabric-gifts-visual-forge-chart-gallery.png)

You can ask for others, too. Once I got past the cool bar charts, I went after the visuals I've missed. A **radar chart**. A **correlation plot**, which was one of my favorites back when it meant an R script. With R and Python visuals on their way out, I wanted a way to keep the ones I love, and both of them came out great.

### Test it, then build it

**Test** drops your visual into a pretend report beside a bar chart and a slicer. Click a mark and the other visuals filter, the way they will in Power BI.

![The Test view with Helmets selected in the lollipop chart and the bar chart beside it filtered to match](/images/2026/12/three-fabric-gifts-visual-forge-test-report.png)

Then **Build the visual** packages it with Microsoft's own tools, in about ten seconds after the first time. Download it, open a test report in Desktop, or publish one to a workspace. For me, start to finish has been about five to ten minutes a visual.

### What to know before you install it

- It's **Windows only** right now, and needs Node 22.18 or newer.
- It uses the coding agent you already have. Claude Code works. Codex works once you set a model your account can use. I haven't been able to confirm GitHub Copilot yet.
- A visual gets at most 30,000 rows, and its big numbers add up those rows. Don't use them for ratios or distinct counts. Use a card.
- You move whole pieces by hand. For something inside a chart, like a legend, use the properties or ask.
- If the agent writes custom drawing code, read it before you share the visual.

Download the repo, and from that folder run:

```bash
npm run install-app
```

Then open **Visual Forge** from the Start menu. It's not perfect, and I have a list of refinements I want to make. But Mike had it forked before we were done talking about it, and I'm calling that a good gift.

## Where I'd start

Pick the one that matches your problem:

1. **You already work with an agent.** Install `dont-ask-build` and ask it a question you'd normally ask in chat.
2. **You run a tenant.** Install Agent Ops, label your service principals, and bring your first MAA number to your next governance meeting.
3. **You've got a visual you've always wanted.** Open Visual Forge and describe it in one sentence.

## Takeaways

- **A strong opinion makes a good skill.** If someone on your team repeats the same advice every week, write it down where an agent can read it.
- **Test your skills with and without.** Some of mine helped a lot. At least one showed no lift, and I only know that because I checked.
- **Count your agents.** Monthly active users can't tell you what's building things in your tenant.
- **Give every agent its own identity.** You can't measure or govern what's hiding behind your login.
- **You can build a custom visual without being a developer.** Describe it or draw it.

**Key takeaway:** pick one of the three, install it this week, and tell me what breaks.

A year ago every one of these would have been a "wouldn't it be cool if." I didn't type the code for them. I talked, a LOT, and I knew what I wanted. My prediction: next year the hard part of Secret Santa will be listening closely enough to know what to build.

If you try one, open an issue on the repo or send me a screenshot. I want to see what comes out of the Forge. You can [hear Mike open all three](https://www.youtube.com/watch?v=TRoO3cZegEU) (and hear what he built for me, which includes [a Warcraft-style game about defending your Fabric tenant](https://mikecarlo.github.io/fabCraft/)), and subscribe at PromptingBI for more.

<!--
Meta description: 42 agent skills for Fabric and Power BI, a monthly active agents tracker for your tenant, and an app that builds custom visuals from a sentence or a sketch.

Topic tags: Power BI, Microsoft Fabric, Agent Skills, AI Agents, Data Visualization, Governance

Title alternative: "I Turned a Year of Mike Carlo's Opinions Into 42 Agent Skills (and Two More Fabric Gifts)"
-->
