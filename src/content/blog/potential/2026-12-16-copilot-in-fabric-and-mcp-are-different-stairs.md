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

Most AI plans for a Fabric team treat Copilot in Fabric as the first step and MCP as where you graduate. It isn't a ramp. If you want AI working on your models, you need an MCP, even a local one, and nothing you learn in the in-product chat gets you there.

## Outline

1. **The assumed ramp.** In-product Copilot looks like the safe first step, with MCP and agents further up the same stairs.
2. **What Copilot in Fabric actually teaches.** Prompting inside a harness built for beginners. It doesn't teach MCP authentication, local tools, or editing a model through an agent.
3. **Different stairs.** The skills don't carry over from one to the other. Going from ChatGPT to Claude Code is continuous. Going from Copilot in Fabric to MCP isn't, at least not today.
4. **Which stair a Fabric developer takes first.** For someone who builds semantic models or Fabric solutions every day but is new to AI: the MCP stair, even if it's the local one (this picks up from part 1's "IT installs it").
5. **Two paths.** There's a general AI learning path and a Fabric-specific one, and they aren't the same. Copilot still has a place for consumers and light builders.
6. **What would flip this take.** The Copilot harness is improving. Say what would have to change for it to become a real ramp.
7. **Takeaways.**

## Sources (Tommy-attributed)

- ep 522 L165 (TOMMY, "Honestly, Mike…"): "for the Fabric developer… if you want to start, you kind of need the MCP even if it's the local one."
- ep 522 L167 (TOMMY, same turn): "If you are a Fabric developer and want to start directly using AI with your models with Fabric, you need an MCP. I don't know. Is that too much of a hot take?"
- ep 522 L189 (TOMMY, same turn as "Mike, I actually already put in our backlog"): "There is a pathway to learning AI and there is a different pathway to learning AI here around Fabric too… there is still a foundation… it really does start with that ability to prompt."

## Flagged (needs confirmation, or not Tommy)

- ep 522 L171–175 (very likely TOMMY but UNCONFIRMED: there's no vocative in the turn, and Mike's next turn says "to your point, Tommy"): "going from Copilot and Fabric to MCPs is not a stepping stone. They're… different set of stairs" and "if I only had… experience using Copilot and Fabric and then someone told me, 'You can get to MCP.' I don't know what I'm doing." This is the title line, so Tommy has to confirm it before it's quoted or paraphrased as his.
- ep 522 L167–169 (MIKE): "you've already jumped from beginner mode to intermediate mode… Fabric's trying to be this onboarding ramp." A foil; don't name him.
- ep 522 L177 (MIKE): push heavy developers straight to VS Code and the modeling MCP.
- ep 542 L38 (MIKE): Copilot in web modeling uses the modeling MCP. Context for the "what would flip this" section.
- ep 552 L104–106 (MIKE): a knowledge gap between the new tools.

## Suggested internal links

- [The Context Harness and the Execution Harness: Two Harnesses, One Loop](/2026/09/25/context-harness-execution-harness/): the harness vocabulary
- [Don't Spend Fable on the Schema](/2026/10/28/dont-spend-fable-on-the-schema/): matching the tool to the job
- [Fabric Is Best as a Backend](/2026/10/05/fabric-is-best-as-a-backend/)
- [A Data Agent Should Be a Sub-Agent](/2026/09/23/a-data-agent-should-be-a-sub-agent/)

## Image concepts (Step 6)

Files go in `public/images/2026/12/`. Append the style suffix from `references/image-style.md`.

- **Banner** `copilot-in-fabric-and-mcp-are-different-stairs-banner.png` (16:9): two separate staircases side by side. The left one ends at a small chat bubble. The right one climbs through a connector node to a semantic model and a dashboard.
- **Diagram** `copilot-in-fabric-and-mcp-are-different-stairs-no-bridge.png` (4:3), for section 3: two stair sections with a visible gap between them, and dotted lines that stop short of crossing it.
- **Diagram** `copilot-in-fabric-and-mcp-are-different-stairs-two-paths.png` (4:3), for section 5: one path splitting into two lanes, one ending at a consumer dashboard and the other at a model with ERD cards and code brackets.

## Open questions for Tommy

1. Confirm that the L171 "different set of stairs" line is yours.
2. Is the take still true now that Copilot in web modeling runs on the modeling MCP?
3. Add a short "which stair for which role" table (consumer, report builder, model developer, Fabric engineer)?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - The assumed ramp: where have you seen a team plan Copilot as step one?
   - What Copilot teaches: what's the one thing it can't teach a Fabric dev?
   - Different stairs: is there a client example where Copilot-only experience didn't transfer?
   - Which stair first: what's the first job you'd hand a Fabric dev on the MCP stair?
   - What would flip it: what feature would make Copilot a real ramp?
2. **Step 5, draft.** 1,200 to 1,800 words. Use only the confirmed Tommy lines, with no em dashes and no podcast tells.
3. **Step 6, images.** Generate the banner and diagrams above, then wire them in with alt text.
4. **Step 7, Notion.** Move the row to Drafting, then add the body and the two toggles.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** Probably none (no code). Skip it unless a role table becomes an artifact.
7. **Step 10, close the loop.** Move the file to `published/2026-12/`, set `draft: false`, and update the Notion URL and date.
