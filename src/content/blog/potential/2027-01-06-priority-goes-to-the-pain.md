---
title: "Priority Goes to the Pain: Pick the Five Assistants Worth Building"
date: 2027-01-06T09:00:00Z
permalink: "2027/01/06/priority-goes-to-the-pain"
description: "Find the five biggest pain points in the company and give them the AI team's attention first. The spell checker can wait."
draft: true
tags:
  - ai-enablement
  - adoption
  - data-culture
  - ai-agents
  - governance
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 2
  partTitle: "Priority Goes to the Pain"
---

<!-- Client-call material is anonymized. The raw transcript lives outside this public repo. -->

Notion row: https://app.notion.com/p/433e74c69c1881a698dbc1f53ceb34a2 (Idea) · Angle map: angle B

## Hook

The first assistant request your AI team gets will be a spell checker. Skip it. Ask your teams for the five ways they struggle most this year. Say one task takes 25 hours and gets refined 15 times: that's your first candidate.

## Outline

1. **The spell-check trap.** Small, safe requests use up the AI team's time and prove nothing.
2. **Ask for pain points.** "What are your biggest pain points?" gets better answers than "what would you like AI to do?"
3. **The five-a-year list.** Name the five biggest struggles across teams this year. Rank them by hours spent and how often the work gets redone.
4. **Set a threshold.** An assistant has to clear a bar before it gets built, say 15 hours saved. It's the same rule as moving a self-service report into the data team's environment once usage proves it.
5. **Saying no.** A team doesn't get to build its own Copilot agent outside the list. Part 3 covers keeping their interest.
6. **Takeaways.**

The 25-hour, 15-refinement and 15-hour numbers are Tommy's illustrative examples. Present them as "say a team has…", never as a real client result.

## Sources (Tommy-attributed)

- Client call, Tommy (L163): "what are your biggest pain points?… how do we measure the efficiency here?"
- Client call, Tommy (L169): "rather than… I need something to spell check… things that are actually really pain points because it saves 20 hours."
- Client call, Tommy (L471–473): "first create and promote agents and assistants… take the biggest pain points… This one takes 25 hours, and we have to refine it 15 times. This is our first candidate." (Hypothetical, confirmed by Tommy Dec 11.)
- Client call, Tommy (L481): "let's identify the number five ways this year that our team struggles."
- Client call, Tommy (L483): "focusing on the biggest pressure points… I wouldn't want just a random team to build their own co-pilot agent… it has to save 15 hours."
- ep 545 L126 (TOMMY): "you have to prioritize what you're going to do."
- ep 551 L156–158 (TOMMY, "to your point, Mike"): an audit-log usage threshold, "grow up story for data and adoption… bring this into the data teams environment."
- ep 564 L69 (TOMMY): pain points and thresholds.

## Flagged (not Tommy, or confidential)

- Every client-side line on the call, including their teams, workflows and any numbers they gave.
- ep 562 L141–145 (MIKE) and ep 552 L112–114 (MIKE): prioritization and governance commentary.
- ep 575 L87 (UNATTRIBUTED).

## Suggested internal links

- [Agents Raise the Floor and Lower the Ceiling](/2026/08/28/agents-raise-the-floor-and-lower-the-ceiling/)
- Part 5 of this series has the measurement math (the series nav renders it, so don't link it by hand)

## Image concepts (Step 6)

Files go in `public/images/2027/01/`. Add the style suffix from `references/image-style.md`.

- **Banner** `priority-goes-to-the-pain-banner.png` (16:9): many small request dots on the left funnel through a gate into five darker assistant nodes that feed a rising bar chart on the right.
- **Diagram** `priority-goes-to-the-pain-ranked.png` (4:3), section 3: five horizontal bars of different lengths with the longest one darker, and small clock markers sized to match.
- **Diagram** `priority-goes-to-the-pain-threshold.png` (4:3), section 4: a horizontal threshold line. Dots below it fade out and dots above it connect to an assistant node.

## Open questions for Tommy

1. Do you want a pain-point intake template as a `/prompts/` artifact?
2. Who owns the five-a-year list: the AI team, the data team, or leadership?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - Spell-check trap: what's the smallest request you've seen eat a team's time?
   - Pain points: how do you phrase the question to a team?
   - Five a year: why five?
   - Threshold: what number would you set, and why that number?
   - Saying no: how do you turn a team down and keep them interested?
2. **Step 5, draft.** 1,200 to 1,800 words. Tommy's lines only, anonymized, no em dashes.
3. **Step 6, images.** Generate the banner and diagrams above.
4. **Step 7, Notion.** Move the row to Drafting.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** If the intake template ships, run `npm run new-prompt "Assistant Pain-Point Intake" <category-id>`.
7. **Step 10, close the loop.** Move the file to `published/2027-01/` and update Notion.
