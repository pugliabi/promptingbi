---
title: "Measure Assistants the Way We Sold Power BI"
date: 2027-01-11T09:00:00Z
permalink: "2027/01/11/measure-assistants-like-power-bi"
description: "We sold Power BI with one line: it took 20 hours, now it takes one. Assistants need the same math, rolled up into time and money saved."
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
  part: 4
  partTitle: "Measure Assistants Like Power BI"
---

<!-- Client-call material is anonymized. The raw transcript lives outside this public repo. -->

Notion row: https://app.notion.com/p/433e74c69c1881a897c5fbf30018622b (Idea) · Angle map: angle D

## Hook

Half of what we're figuring out about AI enablement, you could swap in "BI" and it would read the same. We already know how to sell this. Power BI won budget with one line: eighteen pivot tables took 20 hours, now the report takes one. Assistants need that same math.

## Outline

1. **We've done this before.** Every BI adoption question (who uses it, does it help, now what?) is the AI enablement question.
2. **The before-and-after line.** Hours before, hours after, times how often. That's the number that got BI funded.
3. **Measure at intake.** Ask "how do we measure the efficiency here?" when the assistant is pitched (part 3), not after it ships.
4. **Roll it up.** "What we do with AI saved us X of time and Y of money" is the sentence leadership needs once a quarter.
5. **Data people are already set up for this.** If you've been in data a while, you already know the framework. Usage thresholds, promotion, measurement.
6. **Takeaways.**

## Sources (Tommy-attributed)

- Client call, Tommy (L125): "half of this, more than half, you could sub in BI and AI… we need to measure success… Okay, now what?"
- Client call, Tommy (L163–165): "how do we measure the efficiency here?… 18 pivot tables… took 20 hours, we build a Power BI report, it takes them an hour now. That was part of the growth for why invest in Power BI."
- Client call, Tommy (L471): "how are we going to measure success?"
- Client call, Tommy (L483): "what we do with AI saved us X of time and Y of money."
- ep 582 L166 (TOMMY): "if you've been in data for a while… you are the most set up for what an AI framework looks like."
- ep 551 L156–158 (TOMMY): an audit-log usage threshold and the "grow up story."

## Flagged (confidential, confirm before use)

- The "18 pivot tables, 20 hours to one" story: is it Tommy's own past project or the client's history? Use it only if it's his, or keep it generic.
- Every client-side line on the call.

## Suggested internal links

- [Fabric Is Best as a Backend](/2026/10/05/fabric-is-best-as-a-backend/)
- Part 2 of this series, for the threshold (the series nav renders it)

## Image concepts (Step 6)

Files go in `public/images/2027/01/`. Append the style suffix from `references/image-style.md`.

- **Banner** `measure-assistants-like-power-bi-banner.png` (16:9): a stack of spreadsheet sheets on the left compresses through an assistant node into a single sheet, next to a before-and-after bar chart on the right.
- **Diagram** `measure-assistants-like-power-bi-before-after.png` (4:3), for section 2: two bars side by side, one tall and one short, with clock markers above each.
- **Diagram** `measure-assistants-like-power-bi-rollup.png` (4:3), for section 4: several small assistant nodes each feeding a small bar, all flowing into one larger summary chart.

## Open questions for Tommy

1. Is the 18-pivot-tables story yours? (See the flagged list.)
2. Should there be a measurement worksheet or DAX for an "AI savings" rollup as a `/prompts/` artifact?
3. Should time saved be self-reported, or measured from logs?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - We've done this before: what BI lesson maps best onto AI?
   - Before and after: what's the cleanest before-and-after you've measured?
   - Measure at intake: what should a pitch include so it's measurable?
   - Roll-up: who reads the quarterly number, and what do they do with it?
   - Data people: why are data teams positioned to own this?
2. **Step 5, draft.** 1,200 to 1,800 words, anonymized, Tommy's lines only.
3. **Step 6, images.** Generate the banner and diagrams above.
4. **Step 7, Notion.** Move the row to Drafting.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** A rollup measure or worksheet, if one ships (`format: dax`).
7. **Step 10, close the loop.** Move the file to `published/2027-01/` and update Notion.
