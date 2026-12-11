---
title: "Shadow AI Amnesty Intake and Champion Invitation"
description: "The page I run with someone who's been using AI tools on their own: security first, then what they built, what only they know, and the champion ask."
category: playbooks
date: 2026-12-11T09:00:00Z
format: markdown
source:
  permalink: "2026/12/11/amnesty-then-champions"
draft: true
---

This is the page I'd fill in during the first conversation with someone who's been using an AI tool the company didn't give them. Nobody is in trouble. The goal is to make what they built safe, get it out of their personal account, and find out whether they should be one of your champions.

```markdown
# Shadow AI amnesty: <name>, <team>, <date>

Nobody is in trouble. We're here to make what you built safe and shareable.

## 1. Security first (stop here until these are answered)
- Which tool, and is it a personal or company account?
- Has company data gone into a tool without zero data retention?
- Which data? (client files, semantic models, exports, mailboxes, code)
- If yes: move to the approved tool today. Then continue.
- Approved replacement: <tool + account>
- Moved on: <date>

## 2. What you built
- What does it do, and how often do you run it?
- What does it read? (files, models, exports, mailboxes)
- What does it write or send, and to whom?
- Who uses the output besides you?
- How do you check the output is right?

## 3. What only you know
- The instructions, prompts, or skills it runs on. Paste them below.
- Steps you do by hand before or after it runs.
- What did you learn that the rest of the team doesn't know yet?
- If you left tomorrow, what would stop working?

## 4. Move the work
- [ ] Instructions, prompts, and skills copied into the shared library
- [ ] Library owner assigned: <name>
- [ ] Anything a team depends on logged as a prototype on the agent track

## 5. Champion invitation (only if they want it)
Signal: other people already depend on what they built.

If yes, the role is three jobs:
1. First stop for AI questions in <department>, before central BI.
2. Publish proven skills and instructions to the shared library, with an owner.
3. Bring what's working to the AI center of excellence each month.

Accountability: anything they publish has to work for someone who isn't them.
Backup: <second person> can read and run everything they publish.
```

## Adapting it

- **Section 1 is a gate.** If company data went into a personal account with no retention protection, the rest of the conversation waits until they're on the approved tool. Do it in the same meeting so the message is "here's the safe version."
- **"If you left tomorrow, what would stop working?" is the question that matters most.** It's the one that finds the report nobody else can rebuild.
- **Paste the instructions themselves.** A summary of a prompt is useless to the next person. The actual text is what goes in the library.
- **The champion invitation is optional.** Some people built one clever thing and want to get back to work. Pick champions by hunger and by whether others already depend on their work.
- **Backup is required for every champion.** Without a second name, you've built a new single point of failure.
