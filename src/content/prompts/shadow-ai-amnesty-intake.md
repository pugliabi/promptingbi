---
title: "Shadow AI Amnesty Intake and Champion Invitation"
description: "The page I run with someone using AI tools the company never gave them: security first, then what they built, who owns the prompts, and the champion ask."
category: playbooks
date: 2027-01-11T09:00:00Z
format: markdown
source:
  permalink: "2027/01/11/amnesty-then-champions"
draft: true
---

This is the page I'd fill in during the first conversation with someone who's been using an AI tool the company didn't give them. Nobody is in trouble. The goal is to make what they built safe, get it out of their personal account, and find out whether they should lead.

```markdown
# Shadow AI amnesty: <name>, <team>, <date>

Nobody is in trouble. We're here to make what you built safe and shareable.

## 1. Security first (stop here until these are answered)
- Which tool, and is it a personal or company account?
- Has company data gone into a personal account?
- Which data? (client files, semantic models, exports, mailboxes, code)
- If yes: move to the company's enterprise setup today. Then continue.
- Company setup they moved to: <tool + account>
- Moved on: <date>

## 2. What you built
- What does it do, and how often do you run it?
- What does it read? (files, models, exports, mailboxes)
- What does it write or send, and to whom?
- Who uses the output besides you?
- How do you check the output is right?

## 3. What only you know
- The prompts, instructions, or skills it runs on. Paste them below.
- Do you know what a skill is? If not, we'll turn your prompt into one together.
- Steps you do by hand before or after it runs.
- What did you learn that the rest of the team doesn't know yet?
- If you left tomorrow, what would stop working?

## 4. Move the work
- [ ] Prompts, instructions, and skills posted to the shared library
- [ ] Owner named for each one: <name>
- [ ] Anything a team depends on logged as a prototype on the agent track

## 5. Champion invitation (only if they want it)
Ask: "You've been a rock star with this. Do you want to lead it?"

If yes, the role is 3 jobs:
1. Publish: keep the shared library of skills and prompts current, with an owner on everything.
2. Train: teach the people next to them how to use what's in the library.
3. Overwatch: watch for drift between what individuals do and what the company does.

Accountability: anything they publish has to hold up for everyone else, and it gets validated.
Incentive: <what the company gives them for leading this, written down>
```

## Adapting it

- **Section 1 is a gate.** If company data went into a personal account, the rest of the conversation waits until they're on the company's setup. Do it in the same meeting so the message is "here's the safe version," and the next person still comes forward.
- **"If you left tomorrow, what would stop working?" is the question that matters most.** It finds the report nobody else can rebuild.
- **Paste the prompts themselves.** A summary of a prompt is useless to the next person. The actual text is what goes in the library.
- **The champion invitation is optional.** Some people built one clever thing and want to get back to work. Look for them across the whole organization, and ask who wants to step up.
- **Write the incentive down.** A true champion accelerates the work when they know their responsibilities and the company delivers what it promised them. An empty Incentive line is the one to fix first.
