# Ep 551 angles — Return of the Composite Model

Ore file. Draft later from `transcripts/ep-551.txt`. Do not treat this as the article.

- Episode: 551
- Title: Return of the Composite Model
- Air date: 2026-08-04 (Notion). Restream file is dated Jul 15.
- Notion: https://app.notion.com/p/397e74c69c1880c1a136e61002b041b1
- Transcript: `transcripts/ep-551.txt`
- Source: restream master `ep.551 - return-of-the-composite-model---ep.551---power-bi-tips-Jul-15-2026-restream.m4a`, Whisper turbo. No speaker labels. Attribute only where a turn addresses one host by name.
- Mailbag from Austin. Hub-and-spoke composite: a core semantic model (common facts, dimensions, measures) and three to five spokes that DirectQuery the hub and import department tables. Pro workspaces for consumers. Fabric capacity for Dataflows Gen2, pipelines, notebooks. They develop in PBIP / PBIR with Git and feature branches. They do not want a 100-table golden model. Cleaner Analyze in Excel is part of the ask.
- Duration: 1:00:10.

**Mike-only. Do not put in Tommy's mouth.**

- The cold open. Claude wrote him a PowerShell script that renames and files the three downloads from each show. He does not want to learn PowerShell. Windows H, websites instead of local Outlook, Intelligent Terminal, AI Shell. Tommy's reply is the OneCommander lightning bolt and a git-pull across cloned skill repos, plus Rui Romano's 2018 audit-report script. That is color on Mike's aha. Not a post.
- Composite mechanics. Two islands. Filter context crosses as a text string. Low cardinality (country, a short sales-rep list, year) is fine. Day grain and GUIDs are not. He does not love composite models. Kevin Arnold's talk, years ago, Texas. Tommy only confirms he saw it.
- The lakehouse he infers they forgot to mention. Gold tables as finished facts and dimensions, imported into Pro models under 1 GB so capacity and noisy neighbor stay Microsoft's problem. Pro is the right place while the model is small.
- Master and mini. Michael Kowalski's term. One managed model, carve off a domain, because two facts with overlapping dimensions already confuse people. LineageView is the workload he is selling: relationships and measures without another copy of the data, OSI export, measure drift across models, TMDL mini models, $3 Tips Plus to save. The pitch, the demo offer, and "hit me up" are his.
- Certified datasets should not be composite. Performance, not trust, is his objection. Nothing in the service lets him discover every composite. He will not run a certified composite. Spokes may build one. If it gets slow or generates a change request against the hub, he denies it. Central teams should not design this pattern. He would rather carve mini models.
- PPU as the way a 5-to-20-person shop makes the mini-model size problem disappear.
- "Data store" as a product name is Tommy mocking vendors. Leave it.

**Do not rewrite.** [Central BI Is a Tiger Team Now](/2026/09/18/central-bi-is-a-tiger-team-now/) already spent the adoption-roadmap three-box model and the quarantine workspace: gold models here, Excel or SurveyMonkey mashups in a workspace that announces untrusted data. That post's point is that the quarantine shape does not survive a lakehouse handoff. This episode is the Power BI version of the same client pattern, aimed at composite spokes. Do not retell the roadmap. Do not re-ask "what is the lakehouse for." [Write the Contract Before You Hire the Watchdog](/2026/09/02/write-the-contract-before-you-hire-the-watchdog/) is the pillar-3 contract (named owner on input and transform). A different contract. Ep 545 is the governance-agent episode he cites for scanning models. Do not reopen the four pillars.

## Mined Tommy material

- **Open on the prior episode, then drop it.** Clean models (three dimensions, one fact) are what agents read well, citing Anthropic and Snowflake. Humans do not want a model per report. The thing they wished for was perspectives, and an agent still cannot run on one. He says the wish is as true in 2026 as in 2019, and that this mailbag is not a Fabric story. They never come back to the agent. Do not invent the landing.
- **Start at why, not at the cliff.** Austin knows what he is doing. This is not a Frankenstein. Tommy's first question is why an org would choose the pattern, not which cardinality mistake kills it. Mike had just given the cliff.
- **Perspectives are dead to him.** He does not want a giant model that is all or nothing for the person building. Mike states the precise limit: perspectives exist on the model, and neither Desktop nor the service can filter the field list to one while you build. Tommy takes it personally. "Until perspectives are available in most of the other features in Power BI, then perspectives are not available to me." "You're dead to me." "You may be alive, but don't come for Thanksgiving." The heat is his. The field-list fact is Mike's sentence, and Tommy adopts it.
- **He bets the culture, and flags it as a bet.** Austin is in managed self-service. They are not building spokes only for the central team. Someone else is supposed to build.
- **He agrees the audit is mandatory, and he will not pretend LineageView is his.** Without some view across models, composite deployments drift. Power BI's own lineage view is too boxed-in for him. He wants to pick which models he is comparing. "You cannot do composite models without having some way to audit what's actually out there." The product that does it on this tape is Mike's.
- **Every composite needs a contract.** He proclaims it. A handoff. A place a builder and a consumer can read the definition. What changed, who gets told, what it depends on. Not a MailChimp file or a random download whenever the department feels like it, unless the managed-self-service rules are actually in force.
- **The client story.** Gold models. Business users need to add their own data. The handshake was the workspace: reports on certified models in one place, composite models in another. The data team hated it, because they could not see what would get added and then used. There is a model setting to disallow composite models off a given model. Mike names the setting. Tommy's move was usage, not the setting. Audit log. A business-workspace report crosses a view threshold over a period. They investigate. It is a composite. They bring it into the data team's environment and ask what the extra data is. It was an Excel of sales quota (Whisper says "sales quote") that everyone typed by hand. They built an app, the input landed in the data system, and the thing became certified. "There is a story here with composite. However... specific stories. Targeted stories. I would not just generally allow it."
- **Trust is the failure mode he will not trade for Mike's performance worry.** A composite that still says Sales, mixed with an Excel the center cannot see, and the certified report does not match. "Which one's right?" He is not arguing that composite models are untrustworthy in general. He is arguing that a composite with no story makes the number ambiguous. Mike stays on hub performance and the text crossing between islands. Do not merge those into one objection.
- **Git is the monitor he did not used to have.** Austin already builds in PBIP with feature branches. Tommy's requirement, which he flags as a blanket and not every use case: spokes that composite off the hub must commit to Git. Agents and skills in the repo (`.github` or `.claude`) document what is there. Combine that scan with usage. "Git is now allowing us to do data governance better." Mike agrees and adds the operational version: the workspace is attached to Git, they can still build in the service or Desktop, the center gets a copy at check-in. The attach-the-workspace line is Mike's. The requirement is Tommy's.
- **His wrap, in his words.** The structure is right. He would not recommend this composite shape for the hub if nobody outside the center is building. If they are not in managed self-service, that has to become the priority before the pattern. Lean on GitHub Copilot or whatever they have, because the monitor is Git plus usage, and that pairing is what produces the grow-up stories. DirectLake across lakehouses is another story. He names it and does not argue it. Then: managed self-service is a must, a data contract or a handshake, and Git to monitor. Mike's wrap is the other prescription: no monolith, composite only in specific cases, master and mini over composite, LineageView. Keep them apart.

## Recommendation

**Don't build the spoke unless someone is building.** Title direction: "The Composite Model Needs a Handshake" or "Perspectives Are Dead, So the Model Got a Spoke." Plot: the field list cannot shrink, so a 100-table model is all or nothing. That is the only reason the spoke exists. Then the rule. Composite is a managed-self-service pattern. If the center is the only builder, do not pay the island cost to dodge a big model. If departments are building, the handshake is a workspace, a contract, a usage threshold that pulls the Excel home, and Git so an agent can see what they added. One sentence on the performance trap, credited as the thing that gets slow, not the thesis. Leave Kevin Arnold, the text-crossing mechanics, master/mini, and LineageView on the tape.

Second article, only if the first one cannot hold the heat: **perspectives are dead to me.** The Thanksgiving line can carry a short post. It is the same why. Do not publish it twice.

Third, thinner, and easy to overbuild: **Git is the audit composite models never had.** It is a section of the handshake post. A standalone version collides with every harness post unless the only claim is "you cannot block a composite, so the commit is the control." He already said combine it with usage. Keep them together.

## Other angles

### The agent still cannot see a perspective

**Thesis:** The spoke is the perspective he asked for in 2019, built by hand because an agent still cannot be pointed at one.
**Plot:** he opened here and they left it. Two sentences in the handshake post, or nothing. Do not invent a product.

### DirectLake across lakehouses

**Thesis:** none. He said there is another story and moved on.
**Plot:** not this episode.

### Script the clicks

**Thesis:** If the files land in the same folder every time, the agent should move them.
**Plot:** Mike's cold open. Tommy's OneCommander example is a reply. Skip.
