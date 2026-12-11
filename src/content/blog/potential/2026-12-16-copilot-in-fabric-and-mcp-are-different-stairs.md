---
title: "Copilot in Fabric and MCP Are Different Stairs"
date: 2026-12-16T09:00:00Z
permalink: "2026/12/16/copilot-in-fabric-and-mcp-are-different-stairs"
description: "Getting good at Copilot in Fabric doesn't teach you MCP, local tools, or editing a model with an agent. They're separate staircases. Pick the right one first."
draft: true
tags:
  - copilot
  - mcp
  - microsoft-fabric
  - ai-agents
  - adoption
series:
  id: power-bi-pro-ai-learning-path
  title: "The Power BI Pro's AI Learning Path"
  part: 2
  partTitle: "Different Stairs"
source:
  episode: 522
  title: "Improving Your AI Skills for Fabric"
  notion: "https://app.notion.com/p/345e74c69c188090948eca8f430e0f7a"
  transcript: "transcripts/ep-522.txt"
---

Notion row: https://app.notion.com/p/3c8e74c69c1881759be6cae77b035ced (Idea) · Angle map: `angles/series-power-bi-pro-ai-learning-path-angles.md`, angle B

## Hook

A lot of Fabric AI plans put Copilot in Fabric on step one and MCP a few steps up. I think they're different sets of stairs. If you're a Fabric developer and you want AI working on your models, start with an MCP, even a local one.

## Outline

1. **The usual plan.** Copilot in Fabric first, then MCP and agents later, all on one staircase.
2. **What Copilot in Fabric teaches.** Prompting inside a harness built for beginners. MCP authentication, local tools and agent edits to a model are all outside it.
3. **Different stairs.** Skills carry from ChatGPT to Claude Code. Very little carries from Copilot in Fabric to MCP today. If Copilot is all you know and someone says "you can get to MCP," you won't know where to start.
4. **The first stair for a Fabric developer.** If you build models or Fabric solutions every day and you're new to AI, take the MCP stair. Local is fine. Part 1 covers IT doing the install.
5. **Two paths.** Learning AI in general and learning AI for Fabric are separate tracks that share one base: knowing how to prompt. Copilot still suits report consumers and light builders.
6. **What would change my mind.** The Copilot harness keeps getting better. Name the feature that would make it a real first step.
7. **Takeaways.**

## Sources (Tommy-attributed)

- ep 522 L165 (TOMMY, "Honestly, Mike…"): "for the Fabric developer… if you want to start, you kind of need the MCP even if it's the local one."
- ep 522 L167 (TOMMY, same turn): "If you are a Fabric developer and want to start directly using AI with your models with Fabric, you need an MCP. I don't know. Is that too much of a hot take?"
- ep 522 L171–175 (TOMMY, confirmed by Tommy Dec 11): "going from Copilot and Fabric to MCPs is not a stepping stone. They're… different set of stairs" and "if I only had… experience using Copilot and Fabric and then someone told me, 'You can get to MCP.' I don't know what I'm doing."
- ep 522 L189 (TOMMY, same turn as "Mike, I actually already put in our backlog"): "There is a pathway to learning AI and there is a different pathway to learning AI here around Fabric too… there is still a foundation… it really does start with that ability to prompt."

## Flagged (not Tommy)

- ep 522 L167–169 (MIKE): "you've already jumped from beginner mode to intermediate mode… Fabric's trying to be this onboarding ramp." Use it as the opposing view, unnamed.
- ep 522 L177 (MIKE): send heavy developers straight to VS Code and the modeling MCP.
- ep 542 L38 (MIKE): Copilot in web modeling uses the modeling MCP. Context for section 6.
- ep 552 L104–106 (MIKE): a knowledge gap between the new tools.

## Suggested internal links

- [The Context Harness and the Execution Harness: Two Harnesses, One Loop](/2026/09/25/context-harness-execution-harness/): harness vocabulary
- [Don't Spend Fable on the Schema](/2026/10/28/dont-spend-fable-on-the-schema/): matching the tool to the job
- [Fabric Is Best as a Backend](/2026/10/05/fabric-is-best-as-a-backend/)
- [A Data Agent Should Be a Sub-Agent](/2026/09/23/a-data-agent-should-be-a-sub-agent/)

## Image concepts (Step 6)

Files go in `public/images/2026/12/`. Add the style suffix from `references/image-style.md`.

- **Banner** `copilot-in-fabric-and-mcp-are-different-stairs-banner.png` (16:9): two separate staircases side by side. The left one ends at a small chat bubble. The right one climbs through a connector node to a semantic model and a dashboard.
- **Diagram** `copilot-in-fabric-and-mcp-are-different-stairs-no-bridge.png` (4:3), section 3: two stair sections with a gap between them, and dotted lines that stop before the gap.
- **Diagram** `copilot-in-fabric-and-mcp-are-different-stairs-two-paths.png` (4:3), section 5: one path that splits into two lanes. One lane ends at a consumer dashboard, the other at a model with ERD cards and code brackets.

## Open questions for Tommy

1. Does the take still hold now that Copilot in web modeling runs on the modeling MCP?
2. Add a short "which stair for which role" table (consumer, report builder, model developer, Fabric engineer)?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - The usual plan: where have you seen a team put Copilot on step one?
   - What Copilot teaches: what's the one thing it can't teach a Fabric developer?
   - Different stairs: is there a client example where Copilot-only experience didn't carry over?
   - The first stair: what's the first job you'd give a Fabric developer on the MCP stair?
   - Changing your mind: what feature would make Copilot a real first step?
2. **Step 5, draft.** 1,200 to 1,800 words. Tommy-attributed lines only, no em dashes, no podcast tells.
3. **Step 6, images.** Generate the banner and diagrams above and add them with alt text.
4. **Step 7, Notion.** Move the row to Drafting and add the body and both toggles.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** Probably none, since there's no code. Skip it unless the role table becomes an artifact.
7. **Step 10, close the loop.** Move the file to `published/2026-12/`, set `draft: false`, and update the URL and date in Notion.
