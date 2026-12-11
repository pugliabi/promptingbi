---
title: "Crawl Is an MCP, Not a Chatbot"
date: 2026-12-14T09:00:00Z
permalink: "2026/12/14/crawl-is-an-mcp-not-a-chatbot"
description: "For people who already live in Power BI, chatbot DAX trivia is crawling in a circle. Have IT install the modeling MCP and start by asking what it can do."
draft: true
tags:
  - mcp
  - ai-agents
  - power-bi
  - semantic-models
  - adoption
series:
  id: power-bi-pro-ai-learning-path
  title: "The Power BI Pro's AI Learning Path"
  part: 1
  partTitle: "Crawl Is an MCP"
source:
  episode: 553
  title: "Crawl, Walk, Run with AI in PBI"
  notion: "https://app.notion.com/p/397e74c69c1880f09a01c1cecd18859b"
  transcript: "transcripts/ep-553.txt"
---

## Hook

Every crawl-walk-run guide for AI in Power BI starts with a chatbot and ends with skills plus MCP. For people who already build in Power BI and have already used a chatbot, that order has them crawling in a circle. One install from IT fixes it: give them the modeling MCP and make their first question "what can you help me with on this model?"

## Outline

1. **The audience isn't a blank slate.** Power BI pros already use the tool and have already chatted with an AI. Planning their first step as if neither were true wastes it.
2. **Why chatbot crawl is a circle.** Generic DAX answers (rolling 12 months, a RANKX) aren't about *this* model. It's a recipe from someone else's kitchen (the chicken piccata line). You get the pattern, not the measure, and you still can't do it.
3. **What I did in 2024, and why I've outgrown it as step one.** Screenshot the model, ask in a separate chat. That *was* crawl (link the 2024 DAX diagramming post). Dumping instructions into a separate harness every time is the tedium that comes next.
4. **Crawl, rewritten.** IT pre-installs the Power BI modeling MCP. The user doesn't install anything, and their first prompt is "you have this server, I don't know what to do, what can you help me with on this model?" Now they're moving.
5. **What IT owns to make this the default.** The install, the policy, which models are in scope, and read-first as the default posture. Point to the survey-before-write gate rather than re-teaching it.
6. **Where this series goes next.** Part 2: in-product Copilot isn't the ramp to this. Part 3: skills belong in the walk, not the run.
7. **Takeaways.**

Candidate artifact for `/prompts/`: a "first session on your model" kickoff page a user runs once the MCP is installed (from idea 2 in the Project's AI enablement ideas doc).

## Sources

- ep 553 L10 (TOMMY): "If my organization installs for me the Power BI semantic model MCP server, I can get away with doing the crawling just like Megan's talking about here, but in a lot more effective way… you can actually start with what can you do? What's possible with this MCP server?"
- ep 553 L10 (TOMMY): "I think crawling with this, the chat bot, you're just crawling around in a circle. The point of this is to move forward…" and "if my organization already has the MCP installed, I don't have to install it. To me, that seems more like a good place to [crawl]." The reply opens "I agree with that one, Tommy" (per ep 553 angles file).
- ep 553 L10 (TOMMY): "You're just going to get very high level. Here's a rank X. And then you're like, okay, so how do I actually do it?… okay, how do I cook chicken piccata?"
- ep 553 L10 (TOMMY): "Back in 2024, I had an article about diagramming DAX for generative AI… taking like screenshots of my model, asking questions about, hey, I want to build these measures."
- ep 553 L10 (TOMMY): "I'm not going to start someone off with an MCP." This is the nuance: not as a blank-slate first step. The audience here isn't blank.
- ep 557 L117–121 (MIKE, "if Tommy, do you use…"): the modeling MCP is hard to find and mislabeled in the VS Code extension store. Use it as the case for IT doing the install, not the user.
- ep 569 L19 (TOMMY, "talking, Mike, all about MCPs"): the meetup session on installing the local Power BI semantic modeling MCP. Possible proof that this crawl is teachable in a room.
- Foil, ep 553 angles file (MIKE): still wants chat as step one because "most people already crawled without knowing." Use it as the counterargument.
- Foil, Megan's datasavvy crawl-walk-run piece (the post ep 553 reacts to). Link it if Tommy is fine naming it.

## Suggested internal links

- [Diagramming for DAX with Generative AI](/2024/09/11/diagramming-for-dax-with-generative-ai/): the 2024 crawl
- [Don't Let Your Agent Touch Fabric Until It Reports Back](/2026/08/17/dont-let-your-agent-touch-fabric/): the read-only survey gate (don't re-teach it)
- [From Notion Page to Power BI Model: Inside an MCP Execution Session](/2026/08/05/inside-an-mcp-execution-session/): what a full MCP session looks like later
- [What Does an Agent Need to Read Your Semantic Model?](/2026/12/04/what-does-an-agent-need-to-read-your-model/): which permissions IT grants
- [Agents Raise the Floor and Lower the Ceiling](/2026/08/28/agents-raise-the-floor-and-lower-the-ceiling/): the fundamentals caveat

## Open questions for Tommy

1. Name Megan and link her post as the foil, or keep it as "most crawl-walk-run guides"?
2. Which MCP does IT install: the local Power BI modeling MCP, a remote one, or both? And for read-only first sessions, is Build permission enough?
3. Do you have a real first-session story, from a client or the meetup, where "what can you do?" landed?
4. Ship the "first session on your model" kickoff artifact with this part, or hold it for part 3?
5. Since ep 553, Copilot in web modeling uses the modeling MCP under the hood (ep 542 L38, Mike). Does that change "IT installs it", or is it a footnote?
