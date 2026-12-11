---
title: "Two Tools, Two Jobs: Plan in One AI, Touch Data in the Other"
date: 2027-01-15T09:00:00Z
permalink: "2027/01/15/two-tools-two-jobs"
description: "You don't have to pick open or locked down. Keep the planning model away from sensitive data and let the tenant-native assistant touch it. Then write that down."
draft: true
tags:
  - governance
  - copilot
  - claude
  - compliance
  - adoption
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 6
  partTitle: "Two Tools, Two Jobs"
---

<!-- Client-call material is anonymized. The raw transcript lives outside this public repo. -->

## Hook

Most AI policies swing between "use anything" and "use nothing." One pattern I like is a boundary instead of a ban: the planning model gets no connectors and no sensitive data, and the assistant that already lives in your tenant does the work that touches data. Then you have the first one write the prompt for the second.

## Outline

1. **The false choice.** Banning AI pushes people onto personal seats. Opening everything up means nobody can tell legal where the data went.
2. **Concentrate the risk.** If your sensitive data already sits with one vendor, keep the AI that touches it there too. Use the other tool for planning, strategy, and templates, with no connectors.
3. **The handoff trick.** Have the planning model write the prompt, then run that prompt in the tenant-native assistant that has the graph and the documents. Each tool does what it's allowed to do.
4. **Write it down.** A one-page acceptable-use boundary for BI teams: which data goes to which model, personal vs. enterprise accounts, and MCP permissions. This is gap 3 in the Project's enablement ideas doc.
5. **Revisit it on a schedule.** Lockdown is a phase, not a policy forever. Say what would have to be true to open connectors up.
6. **Takeaways.** A `/prompts/` artifact could follow: the one-page boundary.

## Sources

- Client call, Dec 10, 2026, L127–135 (CLIENT; paraphrase only): the chat model stays locked down with no connectors and is used for planning and templates only. Anything with personal data goes through the tenant-native assistant to "concentrate the risk." The contact had the planning model write a prompt, then ran it in the tenant assistant to pull meeting and document history.
- Client call, L127 (TOMMY): asked whether users have "full range with the [chat model] subscription… or are there better agents or skills built for them?" This is the question that opened the topic.
- ep 582 L130–132 (TOMMY): personal subscriptions are a "temporary solution," and "Who owns the prompts that a team member does on their own personal subscription?"
- ep 570 L141 (MIKE, "Tommy"): "they're only shadow IT because you haven't given them the tools that they need." The foil to lockdown.
- ep 508 L135 (MIKE): "you are handcuffing your people." Also a foil.
- ep 522 angles file, "Won't Take the Engagement If AI Is Banned" (mixed attribution): Tommy won't take work where his AI is banned, and Mike is fine with "no proprietary data to an uncontrolled agent." Use only Tommy's half.
- ep 545 L80 (speaker unchecked): picking per job between "Opus… GPT… DeepSeek." The which-model question every policy has to answer. Check attribution before quoting.

## Suggested internal links

- [Can You Stomach Data Governance?](/2026/12/07/can-you-stomach-data-governance/)
- [Should an AI Agent Sit on Your Data Governance Committee?](/2026/07/16/should-an-ai-agent-sit-on-your-data-governance-committee/)
- [The Four Pillars of Data Governance](/2026/08/31/four-pillars-of-data-governance-agents/)
- [What Does an Agent Need to Read Your Semantic Model?](/2026/12/04/what-does-an-agent-need-to-read-your-model/): permissions as policy

## Open questions for Tommy

1. This pattern is the client's practice, not something you argued on air. Do you endorse "concentrate the risk", or should the post present it as one option and push back?
2. **Sensitive:** Name the tools (Claude for planning, M365 Copilot for data) or keep it as "the planning model" and "the tenant assistant"? Named tools plus the exact lockdown could point to the client.
3. Do you want a real acceptable-use page as the `/prompts/` artifact? If so, do you have one from a client that can be scrubbed?
4. Is this part strong enough for the series, or should it be a standalone governance post?
