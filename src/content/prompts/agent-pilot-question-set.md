---
title: "Agent Pilot Question Set"
description: "The page that sits next to an agent's instructions during a pilot: real user questions, where each answer must come from, and pass or fail."
category: playbooks
date: 2026-12-09T09:00:00Z
format: markdown
source:
  permalink: "2026/12/09/creating-agents-prototype-to-product"
draft: false
---

This is the page I keep next to an agent's instructions while it's in a pilot. It starts nearly empty and grows every week, one row per question a real user typed. The agent doesn't move to the product stage until every row passes on the same run.

```markdown
## Pilot question set: <agent name>

Persona: <one persona, one workflow, e.g. regional sales managers, Monday pipeline review>
Source of truth: <certified semantic model the answers must match>
Owner: <who fixes instructions when a row fails>

| Question a user actually asked            | Expected answer comes from                  | Status |
|-------------------------------------------|---------------------------------------------|--------|
| How is my region tracking against target? | Pipeline vs Target card, filtered to region | Pass   |
| Which reps haven't logged activity?       | Activity table, last 7 days                 | Fail: used created date |
| What closed last week in my region?       | Closed Won measure, region filter           | Pass   |

Rules:
- Only questions a real user typed go in this table. No invented ones.
- A Fail gets an instruction fix, then the whole set is re-run.
- The gate to product: every row passes in one run, and the numbers match
  the source of truth above.
```

## Adapting it

- **Persona is one line on purpose.** If you need two personas, you need two agents (or two question sets). A pilot that serves everyone tests nothing.
- **"Expected answer comes from" names a source, not a number.** Point at the measure, card, or table in the certified model. That's what keeps the agent's number and the report's number the same number.
- **Only real questions.** The value of the page is that it captures what people actually ask. One example question in the instructions is a single record; this table is closer to a training set.
- **Re-run the whole set after every fix.** Fixing one answer can break another, and you only find out if every row runs again.
- **Owner is the person who edits the instructions.** Without a name there, a Fail sits in the table and nobody fixes it.
