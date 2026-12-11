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

Notion row: https://app.notion.com/p/3c8e74c69c18813baceed3aa4d7efff3 (Idea) · Angle map: `angles/series-power-bi-pro-ai-learning-path-angles.md`, angle A

## Hook

If you already build in Power BI and you've already used a chatbot, a crawl stage built on chatbot DAX questions has you crawling in a circle. Have IT install the Power BI modeling MCP, and make your first prompt "what can you help me with on this model?"

## Outline

1. **Who this is for.** You build in Power BI and you've used a chatbot. A first step written for a blank slate wastes your time.
2. **Why chatbot crawl goes in a circle.** Ask a chatbot for a RANKX and you get a RANKX that knows nothing about your model. You still have to work out how to apply it. (My chicken piccata line goes here.)
3. **My 2024 crawl.** I used to screenshot the model and ask in a separate chat (link the 2024 post). It worked then. Pasting context into a separate window every session gets old fast.
4. **Crawl, rewritten.** IT pre-installs the modeling MCP, so you install nothing. Your first prompt: "You have this server and I don't know what to do. What can you help me with on this model?"
5. **What IT owns.** The install, which models are in scope, and read-only by default. Link the survey-before-write post for the gate.
6. **Where the series goes.** Part 2 covers Copilot in Fabric and part 3 covers skills. The series nav has the links.
7. **Takeaways.**

## Sources (Tommy-attributed)

- ep 553 L10 (TOMMY; the reply opens "I agree with that one, Tommy"): "If my organization installs for me the Power BI semantic model MCP server, I can get away with doing the crawling… but in a lot more effective way… you can actually start with what can you do? What's possible with this MCP server?"
- ep 553 L10 (TOMMY, same turn): "I think crawling with this, the chat bot, you're just crawling around in a circle. The point of this is to move forward" and "if my organization already has the MCP installed, I don't have to install it."
- ep 553 L10 (TOMMY, same turn): "You're just going to get very high level. Here's a rank X. And then you're like, okay, so how do I actually do it?… okay, how do I cook chicken piccata?"
- ep 553 L10 (TOMMY; he identifies himself as the 2024 author): "Back in 2024, I had an article about diagramming DAX for generative AI… taking like screenshots of my model." Same turn: "I'm not going to start someone off with an MCP" (meaning a true beginner, which this reader isn't).
- ep 569 L19 (TOMMY, "talking, Mike, all about MCPs"): he ran a meetup session on installing the local Power BI semantic modeling MCP.

## Flagged (not Tommy; context only, never write as his)

- ep 553 (MIKE): keeps chat as step one ("most people already crawled without knowing"). If it's used at all, call it "the common advice" and leave the name out.
- ep 557 L117–121 (MIKE): the MCP is hard to find in the VS Code extension store. Only use it as the reason IT should do the install, in Tommy's words.
- ep 542 L38 (MIKE): Copilot in web modeling now uses the modeling MCP. Context for open question 3.
- The external crawl-walk-run article (Megan, datasavvy) is a blog post. Don't frame this post as a reaction piece.

## Suggested internal links

- [Diagramming for DAX with Generative AI](/2024/09/11/diagramming-for-dax-with-generative-ai/): the 2024 crawl
- [Don't Let Your Agent Touch Fabric Until It Reports Back](/2026/08/17/dont-let-your-agent-touch-fabric/): the read-only survey gate
- [From Notion Page to Power BI Model: Inside an MCP Execution Session](/2026/08/05/inside-an-mcp-execution-session/)
- [What Does an Agent Need to Read Your Semantic Model?](/2026/12/04/what-does-an-agent-need-to-read-your-model/): what permissions IT grants
- [Agents Raise the Floor and Lower the Ceiling](/2026/08/28/agents-raise-the-floor-and-lower-the-ceiling/)

## Image concepts (Step 6)

Files go in `public/images/2026/12/`. Add the style suffix from `references/image-style.md` to every prompt, and use `public/images/2026/07/governance-agent-banner.png` as the style reference.

- **Banner** `crawl-is-an-mcp-not-a-chatbot-banner.png` (16:9): on the left, a chat bubble loops in a tight dotted circle. It breaks out along a straight dotted path, through a small connector node, to an ERD table set on the right.
- **Diagram** `crawl-is-an-mcp-not-a-chatbot-circle.png` (4:3), section 2: a generic code-bracket block on one side and a semantic model's table cards on the other, with no line between them.
- **Diagram** `crawl-is-an-mcp-not-a-chatbot-first-question.png` (4:3), section 4: a question bubble connected by one line through a connector node to a semantic model, with small capability nodes branching off the connector.
- **Diagram** `crawl-is-an-mcp-not-a-chatbot-it-installs.png` (4:3), section 5: a central admin node sends identical connector nodes to several workstation silhouettes, each wired to the same model.

## Open questions for Tommy

1. Is IT installing the local Power BI modeling MCP, a remote one, or both? Is Build permission enough for read-only first sessions?
2. Should a "first session on your model" kickoff page go to `/prompts/` with this part, or wait for part 3?
3. Copilot in web modeling now runs on the modeling MCP. Does that change "IT installs it", or is it a footnote?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - Who this is for: report builders, model developers, or both?
   - The circle: what's a generic answer you've seen burn someone on a real model?
   - Your 2024 crawl: what made you stop screenshotting the model?
   - The first question: is there a real moment, at a client or a meetup, where "what can you do?" landed?
   - What IT owns: what's the minimum IT should set up before the first session?
2. **Step 5, draft.** 1,200 to 1,800 words, first person, no em dashes, no podcast tells, and only the Tommy-attributed sources above. End with the meta description and 5 to 8 tags.
3. **Step 6, images.** Generate the banner and diagrams above, set `featured`, and add each diagram with real alt text.
4. **Step 7, Notion.** Move the row to Drafting, then add the article body and the Image Ideas and SEO Notes toggles.
5. **Step 8, repo.** Move this file to `drafts/` and replace the plan with the post.
6. **Step 9, `/prompts/`.** If the kickoff page ships, run `npm run new-prompt "First Session on Your Model" <category-id>`.
7. **Step 10, close the loop.** After Tommy approves, move the file to `published/2026-12/`, set `draft: false`, and fill in Published URL and Publish Date in Notion.
