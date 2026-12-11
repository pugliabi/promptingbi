---
title: "Measure Assistants the Way We Sold Power BI"
date: 2027-01-13T09:00:00Z
permalink: "2027/01/13/measure-assistants-like-power-bi"
description: "Power BI got funded on before-and-after math: 20 hours of work down to one. Measure assistants the same way, then roll it up into time and money."
draft: true
tags:
  - ai-enablement
  - adoption
  - power-bi
  - data-culture
  - governance
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 5
  partTitle: "Measure Assistants Like Power BI"
---

<!-- Client-call material is anonymized. The raw transcript lives outside this public repo. -->

Notion row: https://app.notion.com/p/433e74c69c1881a897c5fbf30018622b (Idea) · Angle map: angle D

## Hook

Swap "BI" in for "AI" and half the enablement questions read the same. We already know how to make this case. Say a team spends 20 hours building 18 pivot tables, and a Power BI report gets it down to one hour. That math funded BI. Assistants need the same math.

## Outline

1. **We've done this before.** The BI adoption questions (who uses it, does it help, now what?) are the AI enablement questions.
2. **Before and after.** Hours before, hours after, times how often. That number got BI funded. Keep the example illustrative ("say a team…").
3. **Measure at intake.** Ask "how do we measure the efficiency here?" when a team pitches an assistant (part 3).
4. **Roll it up.** Once a quarter, leadership needs one sentence: AI saved us X hours and Y dollars.
5. **Data people already know how.** If you've been in data a while, you know usage thresholds, promotion and measurement.
6. **Takeaways.**

The 18-pivot-table, 20-hours-to-1 example is Tommy's hypothetical (confirmed Dec 11). Frame it as illustrative, never as a real client result.

## Sources (Tommy-attributed)

- Client call, Tommy (L125): "half of this, more than half, you could sub in BI and AI… we need to measure success… Okay, now what?"
- Client call, Tommy (L163–165): "how do we measure the efficiency here?… 18 pivot tables… took 20 hours, we build a Power BI report, it takes them an hour now. That was part of the growth for why invest in Power BI." (Hypothetical.)
- Client call, Tommy (L471): "how are we going to measure success?"
- Client call, Tommy (L483): "what we do with AI saved us X of time and Y of money."
- ep 582 L166 (TOMMY): "if you've been in data for a while… you are the most set up for what an AI framework looks like."
- ep 551 L156–158 (TOMMY): an audit-log usage threshold and the "grow up story."

## Flagged (confidential)

- Every client-side line on the call.

## Suggested internal links

- [Fabric Is Best as a Backend](/2026/10/05/fabric-is-best-as-a-backend/)
- Part 2 of this series has the threshold (the series nav renders it)

## Image concepts (Step 6)

Files go in `public/images/2027/01/`. Add the style suffix from `references/image-style.md`.

- **Banner** `measure-assistants-like-power-bi-banner.png` (16:9): a stack of spreadsheet sheets on the left passes through an assistant node and comes out as a single sheet, next to a before-and-after bar chart on the right.
- **Diagram** `measure-assistants-like-power-bi-before-after.png` (4:3), section 2: two bars side by side, one tall and one short, with clock markers above each.
- **Diagram** `measure-assistants-like-power-bi-rollup.png` (4:3), section 4: several small assistant nodes, each feeding a small bar, all flowing into one larger summary chart.

## Open questions for Tommy

1. Ship a measurement worksheet or DAX for an "AI savings" rollup as a `/prompts/` artifact?
2. Should time saved be self-reported or measured from logs?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - Done this before: which BI lesson carries over best to AI?
   - Before and after: what's the cleanest before-and-after you've measured?
   - Intake: what should a pitch include so the result can be measured?
   - Roll-up: who reads the quarterly number, and what do they do with it?
   - Data people: why are data teams the right owners for this?
2. **Step 5, draft.** 1,200 to 1,800 words, anonymized, Tommy's lines only.
3. **Step 6, images.** Generate the banner and diagrams above.
4. **Step 7, Notion.** Move the row to Drafting.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** A rollup measure or worksheet, if one ships (`format: dax`).
7. **Step 10, close the loop.** Move the file to `published/2027-01/` and update Notion.
