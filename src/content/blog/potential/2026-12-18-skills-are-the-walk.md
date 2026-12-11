---
title: "Skills Are the Walk, Not the Finish Line"
date: 2026-12-18T09:00:00Z
permalink: "2026/12/18/skills-are-the-walk"
description: "Most AI learning paths save skills for the run stage. Wait that long and you walk into a wall. Put skills in the walk, before the IDE."
draft: true
tags:
  - agent-skills
  - ai-agents
  - power-bi
  - claude
  - adoption
series:
  id: power-bi-pro-ai-learning-path
  title: "The Power BI Pro's AI Learning Path"
  part: 3
  partTitle: "Skills Are the Walk"
source:
  episode: 553
  title: "Crawl, Walk, Run with AI in PBI"
  notion: "https://app.notion.com/p/397e74c69c1880f09a01c1cecd18859b"
  transcript: "transcripts/ep-553.txt"
---

Notion row: https://app.notion.com/p/3c8e74c69c1881659baff49d315c4632 (Idea) · The Idea row "Don't Collect TMDL as a Cover Charge" becomes section 3 · Angle map: angles C and D

## Hook

Most AI learning paths put skills and MCP in the run stage. I'd move them up. If you aren't comfortable with skills by the walk stage, you're going to walk into a wall.

## Outline

1. **Where the guides put skills.** At the end. Until you get there, you re-explain yourself to the agent every session.
2. **When you're ready for a skill.** You notice you're saying the same things over and over. A skill is that memory and process written down.
3. **The TMDL cover charge.** Going from chatbot DAX questions straight to "get VS Code, now PBIP, welcome to TMDL" breaks your momentum. The walk is a desktop harness with the modeling MCP and one skill. The IDE comes in the run.
4. **Your first skill.** Pick the thing you typed three times this week, write it down, and call it next session.
5. **Teams: protect the time.** Give people a few garage hours a week for skills. Link the distributed wisdom post for sharing them.
6. **The whole path.** Crawl: ask the installed MCP what it can do. Take the MCP stair. Walk: skills plus MCP. Run: files, diffs and a shared skill library.
7. **Takeaways.**

## Sources (Tommy-attributed)

- ep 553 L10 (TOMMY, "at this stage, Mike"): "I really think at this stage, Mike, it's really required that you also get a handle on skills. I don't think you're going to do well walking or you're going to walk into a wall… [the article] really clearly calls out that skills and MCP servers are the run stage."
- ep 553 L10 (TOMMY, confirmed by Tommy Dec 11): "You find that I'm saying the same things over and over again. And that's where skills pick up… Skills are memories and process documented."
- ep 553 L10 (TOMMY, "So for me, Mike, I wouldn't recommend going from DAX questions to…"): "now we're going to get VS Code. Oh, by the way, now you have to get to something called PBIP. Welcome to [TMDL]… I think that really breaks up your… motion."
- ep 538 L179 (TOMMY): "I would encourage my team 3 hours a week or 4 hours a week to experiment with skills… we're calling it garage skills."
- ep 538 L85 (TOMMY, "Mike, I'm envisioning"): teams bring skill ideas to their weekly stand-up and pitch them.

## Flagged (not Tommy, or unattributable)

- ep 553 L10 (UNATTRIBUTED): "your AI has its hands tied behind its back until you get an MCP server" and the "create table" tool example. Shared vocabulary only, restated in Tommy's words.
- ep 553 L10 (UNATTRIBUTED): the "tipping point" line about skills being open-sourced.
- ep 553 L10 (MIKE): "70, maybe up to 80% of the output… harness."
- ep 552 L114 (MIKE): no good way to distribute skills yet.
- ep 542 ~L128–130 (MIKE): "learning is… time in seat."

## Suggested internal links

- [Agent Skills Give the Power BI Pro Room to Think](/2026/10/07/agent-skills-give-the-power-bi-pro-room-to-think/)
- [A skill.md Is Not Wisdom. So Make the Agent Grill You.](/2026/09/21/a-skill-md-is-not-wisdom/)
- [Agentic Distributed Wisdom](/2026/09/30/distribute-the-wisdom/): link it instead of re-teaching it
- [Agent Skills Are the New Theme Files](/2026/07/23/agent-skills-are-the-new-theme-files/)
- [Stop Re-Prompting](/2026/07/20/stop-re-prompting-second-brain-agent-instructions/)
- [Why I Built Skill Vault](/2026/10/08/why-i-built-skill-vault/): optional

## Image concepts (Step 6)

Files go in `public/images/2026/12/`. Add the style suffix from `references/image-style.md`.

- **Banner** `skills-are-the-walk-banner.png` (16:9): a walking path on the left picks up a small skills document halfway and carries it through a connector node to a finished dashboard on the right.
- **Diagram** `skills-are-the-walk-wall.png` (4:3), section 1: a dotted path that runs into a solid wall, with an unused skills document sitting far past the wall.
- **Diagram** `skills-are-the-walk-cover-charge.png` (4:3), section 3: a gate made of an editor window, a folder and code brackets blocks one path. A second path goes around it through a connector node.
- **Diagram** `skills-are-the-walk-first-skill.png` (4:3), section 4: three identical prompt bubbles merge into one skills document, which connects to several new sessions.

## Open questions for Tommy

1. Keep the TMDL cover charge as a section, or make it its own post later?
2. Show a short sample skill in the post with the full version in `/prompts/`? If so, which of your real skills?

## Remaining skill steps (when Tommy writes it)

1. **Step 4, walk the areas.** Ask Tommy for one sentence on each:
   - Where guides put skills: who told you skills are the run stage, and why do you disagree?
   - Ready for a skill: when did you first notice you were repeating yourself?
   - Cover charge: what does a Power BI pro need before the IDE, and what can wait?
   - First skill: what should a Power BI pro write first?
   - Garage time: have you protected skill time for a team? What came out of it?
2. **Step 5, draft.** 1,200 to 1,800 words, more if a real skill is shown. Tommy-attributed lines only.
3. **Step 6, images.** Generate the banner and diagrams above and add them.
4. **Step 7, Notion.** Move the row to Drafting and mark the TMDL Idea row as merged into this one.
5. **Step 8, repo.** Move this file to `drafts/`.
6. **Step 9, `/prompts/`.** If a sample skill ships, add the full skill as an artifact (category `agent-briefs` or the closest id in `src/lib/prompt-categories.mjs`).
7. **Step 10, close the loop.** Move the file to `published/2026-12/`, set `draft: false`, and update Notion.
