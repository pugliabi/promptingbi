---
title: "Stop Handing Out Chat. Hand Out Assistants."
date: 2026-12-15T09:00:00Z
permalink: "2026/12/15/hand-out-assistants-not-chat"
description: "An AI license and an open chat box get you vacation planning. Give each team an assistant built on work it already does, running on shared context."
featured: /images/2026/12/hand-out-assistants-not-chat-banner.jpg
draft: false
tags:
  - adoption
  - ai-agents
  - copilot
  - agent-skills
  - context-engineering
  - data-culture
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 1
  partTitle: "Hand Out Assistants, Not Chat"
# Editor-only (not rendered). Primary source is Tommy's own turns on a private Dec 10 client call
# (anonymized; raw transcript stays out of this repo) plus his Dec 15 walk-the-areas answers.
source:
  episode: 582
  title: "What is Shadow AI?"
  notion: "https://app.notion.com/p/406e74c69c1880728dfaea83d4a3ca59"
  transcript: "transcripts/ep-582.txt"
---

"We gave everyone Copilot."

I hear some version of that from almost every organization I talk to about AI right now. Sometimes it's Copilot, sometimes it's an enterprise Claude or ChatGPT subscription. The licenses went out, maybe a few trainings went with them, and the rest is up to the people who got them.

Honestly, that's cool. It's a real investment, and plenty of people are getting something out of it. Some of them are planning their vacations with it.

Then renewal comes around, and someone asks the question nobody prepared for: why would we spend this again next year?

Here's where I land. **The enablement plan that works sits between the open chat box and the full lockdown, and it's the assistant.** It's built on a work stream a team already runs, it's handed to the team instead of one person, and it runs on context the company owns.

![A wide open chat bubble on the left with loose dots drifting out of it. From its right edge three flowing lines narrow into three solid assistant nodes, each wired to its own work document and then to a finished report card with a small bar chart](/images/2026/12/hand-out-assistants-not-chat-banner.jpg)

## What the open-ended rollout produces

A year after the licenses go out, leadership asks one question: is this saving us anything?

Usage numbers can't answer it. Somebody can open the chat every day and still do their job exactly the way they did it last year. So when I look at an open-ended rollout, I ask two things.

**Is it going into the work streams people already run?** The weekly reconciliation, or the file that lands in someone's inbox every Monday. That's where time comes back.

**Or is it adding work on top?** Another tab to check, and drafts nobody asked for. That's more work with a nicer interface.

If you can't tell which one is happening, you can't measure success, and you won't have an answer when the budget question comes. "People like it" is not a reason to renew.

## Open chat is a starting point

I won't pretend there's a best practice here. I don't think there is one yet, and both ends have real pros and cons.

Open chat opens a lot of doors. People try things, find what helps, and some of those experiments turn into real ideas. That's the demo and prototype end of [AI P2P](/2026/12/09/creating-agents-prototype-to-product/), and every good agent starts there. On its own, though, open chat runs straight back into the first problem: you can't say what it's worth.

Go too far the other way, where nobody gets anything until a central team builds it, and you get the opposite problem. People hear what other teams are doing. They see what their friends' companies allow. They'll demand agents and chatbots, and if you make them wait, they'll go get them on their own. I wrote about that side in [Amnesty, Then Champions](/2026/12/11/amnesty-then-champions/), part 4 of this series.

So the question I keep asking is: **is there an in-between?**

![Three zones left to right. On the left, a large open chat bubble surrounded by scattered people linked by dotted lines that go nowhere. On the right, a locked gate with a line of people waiting and dotted paths escaping around it. In the center, a small group connected to one solid assistant node that turns a spreadsheet into a finished report](/images/2026/12/hand-out-assistants-not-chat-in-between.jpg)

## Call it an assistant

I think there is, and the word matters.

"Agent" sounds like automation. To a lot of people outside IT, "we're going to automate your task" sounds like the first line of a conversation about their job. "We're going to give you a new assistant" sounds like help.

Most teams are asking for help, especially the ones that aren't tech-savvy. They want something that already knows their workflow. Think about the person who says, "Every Monday I get an Excel file, I have to do X, Y, and Z to it, and then I send it to this person." That's an assistant: part agent, scoped to one job they already do, sitting inside a work stream they already run.

We've done this before. When I rolled out Power BI to a sales team, adoption started when sales leadership told every rep: if you want to know your quota, you go to this report. Not the Excel file you built yourself. If you have a problem with it, message Tommy. That was the beginning of adoption, because the report was attached to something they already had to do.

An assistant does the same thing for AI. It shows up inside work the team already does.

It also gives you the in-between. Teams get assistants built for them and a way to request the next one. How you decide which requests go first is where this series goes next.

## It works great for Tommy

Here's the part I've been arguing for a while, and I'll be upfront that it's still theory.

There are micro agents and macro agents. My micro agents work great. One writes my morning brief from my consulting workspace. Another drafts my weekly status updates, and a third reads a meeting's notes and proposes what should change on the project page. When I use a skill or an agent I built, it works great for Tommy.

I can't hand that same agent to a team and expect the same result. It runs on what I know: how my workspace is organized and which status change kicks off what. Someone else would skip a step without knowing it existed. That's stage two of [AI P2P](/2026/12/09/creating-agents-prototype-to-product/): useful to one person, and it breaks when anyone else uses it.

That's the macro problem. Once you distribute agents across an organization, how do you save time when you don't control what people are doing with them? You can't, as long as every agent lives in one person's account and one person's head.

![Two panels split by a dotted line. On the left, one solid figure at a laptop with short, tidy connections to a single agent node and three documents. On the right, the same agent node copied across five people spread far apart, with long tangled dotted lines, broken connections, and scattered documents](/images/2026/12/hand-out-assistants-not-chat-micro-macro.jpg)

## What a team assistant runs on

The assistant fixes that by moving the context out of one person's head and into a place the team shares. Here's the setup I'd use for a small data team:

- One shared workspace for the team's projects, meetings, and milestones.
- Instructions written down where everyone can read them.
- Skills from a shared library, with a router that picks the right one, synced to every member so the output stays consistent as the skills change.
- Scoped access, so the agent sees only what you grant it.
- An approval step before the agent writes anything. No agent touches production.

If someone on the team already built a few agents of their own, start by turning those into the team's agents. Then measure the setup by whether each person can find, update, and hand off work without help, including when someone's out.

My morning brief runs on my workspace. A team assistant runs on the team's.

![Four people on the left, each connected to their own assistant node. All four nodes draw from one shared bookshelf and folder in the center. From the bookshelf, one line passes through a shield with a check mark and continues to two data table cards and a report with a bar chart](/images/2026/12/hand-out-assistants-not-chat-shared-context.jpg)

Building on shared context is getting easier. On December 7, OpenAI, Notion, Microsoft, and NVIDIA published an open letter called [Interoperable Context](https://interoperable-context.org/letter). The idea is that your instructions, skills, knowledge base, and documents should work across whatever agents you choose, through standards like MCP, AGENTS.md, and Agent Skills. One line in it describes the setup above: "A marketing or support team can run several agents from the same knowledge base, using the same skills."

So the assistant you hand out this year doesn't have to be the one you use next year. Build the context once, in a place the company owns, and swap the tool on top when something better shows up.

It also answers the ownership question I keep coming back to. A personal subscription is a fine temporary solution. But who owns the prompts a team member wrote on their own account? If they leave, you lose all of it. An assistant running on shared context stays when they go. I went deeper on that in [Agentic Distributed Wisdom](/2026/09/30/distribute-the-wisdom/).

## How I'd start

To try this, you need one team and one work stream.

1. Pick a team and a job they already do every week. The Monday file is a good one.
2. Write down how long that job takes today. Without that number, you're back to "people like it."
3. Build the context first: instructions, the skill it needs, what it's allowed to read, and an approval step before it writes anything. Put all of it in the team's shared space.
4. Hand it to the team and call it an assistant. Keep open chat available for exploring.
5. Check it against the job. Did it take time out of the work stream they already run, or did it add a new one?

Then do it for the next team. Picking which team goes next is the hard part, and it's the next post in this series.

## Takeaways

- License counts tell you who has access. Time saved on work people already do tells you whether to renew.
- Ask whether AI is going into work streams people already run or adding work on top. Only the first one earns a renewal.
- Open chat opens doors, and a full lockdown creates demand you can't control. The assistant sits between them.
- Call it an assistant. "We're going to give you a new assistant" lands better than "we're going to automate your task."
- Micro agents work great for the person who built them. A team assistant needs shared instructions, shared skills, scoped access, and approval before any write.
- Own the context. If it's interoperable, you can swap the assistant on top and keep everything it runs on.

**Key takeaway:** this week, find one person on one team who gets the same file every Monday. Ask them what they do to it. That's your first assistant.

My prediction: a year from now, the AI license renewals that get approved without a fight will be the ones with assistants tied to work people already do. The ones backed by a usage dashboard will be negotiating. If you're working through this at your company, I'd love to hear how you're handing it out. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.

<!--
Meta description: An AI license and an open chat box get you vacation planning. Give each team an assistant built on work it already does, running on shared context.

Topic tags: Adoption, AI Agents, Copilot, Agent Skills, Context Engineering, Data Culture
-->
