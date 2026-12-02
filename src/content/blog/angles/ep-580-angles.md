# Ep 580 angles — Making Data AI Ready

Ore file. Draft later from `transcripts/ep-580.txt`. Do not treat this as the article.

- Episode: 580
- Title: Making Data AI Ready
- Air date: 2026-11-12 (live)
- YouTube: https://www.youtube.com/watch?v=QQTFbd7ebWg
- Notion: https://app.notion.com/p/409e74c69c1880d3a442fb86e8c788c4
- Transcript: `transcripts/ep-580.txt`
- Source: live DVR audio, Whisper turbo. No speaker labels. Paragraphs merge both hosts. Attribute only where a turn addresses one host by name.
- Duration: 1:22:19. Whisper heard OSI as Aussie / Ozzy. Anthropic as Anthropik. "sales cementing model" is the sales semantic model. Rayfin as Rayfan. Claude as Cloud in the meetup beat.

**Locked (2026-11-12).** The article is the six levels. He named them on the close, 1:12:16, as "six stories" and counted ground zero through ground five. Draft that. Everything below the lock is leftover.

**Mike-only. Do not put in Tommy's mouth.**

- The day is now all thinking, no button-clicking, and it exhausts him. Context-switching across projects and bots feels productive until it stops delivering on any one thing. Words and communication are more important because he has to be precise for the agent and for people. He parked the philosophy for another episode.
- Calling his bot, speaking an app idea, getting a PRD, then "grill me." Money as stored time. Corn in a can. The Catholic-saints aside is Tommy's one-liner on the way out. The money argument is Mike's.
- Fabric adoption roadmap. Assessments 3, 4, 5, and 7. Scores from 100 to 500. People think they are doing governance and they are not. Roll out then govern, govern then roll out, or incremental.
- Data is an organism. Paralysis by analysis. Dynamics to Salesforce. Simon Sinek. Business is not a sport with a game over. AI is a new rule of that game. Tommy liked the frame and used it. The sports book and the "no game over" landing are Mike's.
- A person can eventually read a snowflaked model with bidirectional relationships and inactive relationships. AI cannot bridge the business question to that model as well as Tommy can. If you are not building a model a person can understand, do not throw an AI at it. Descriptions, perspectives, trust in what landed in the tables. Tommy's reply is don't boil the ocean, and stop saying "we do AI."
- OSI (he says Aussie). He thought it was a catalog extract. It is more: ontology object, conceptual model. Airport, terminal, plane, tail number, leg. Every Power BI model is a physical model because it holds real data. Strip the data and you have the conceptual model. AI prep is designing the conceptual world and attaching it to real tables. Extended table. Star schema as a wide table you do not store wide.
- Knowledge catalog, not ontology. He does not like the word ontology. Google knowledge graph, then he corrects himself to knowledge catalog. Three copies of one table: Databricks, OneLake shortcut, semantic model. A lakehouse SQL view has no measure. DAX sometimes is SQL and sometimes is not. The agent has to be told which table to build from.
- Fabric IQ ontology has no clear handoff to the agent. MCP or not. Too new.
- Skills do not belong on the semantic view. Kurt, on an earlier episode: a skill is a generalized process, not a specific trick. One skill for any semantic view. How to query, what context to look for, how to go from ontology to physical model to SQL or a mini model. What Tommy listed (this measure, this department, quota displayed this way, last week vs last month) is ontology and business logic, discoverable, not a skill per model. Meeting notes and markdown attached to the table. Tommy said he loves that idea. The proposal is Mike's.
- Data gravity. A big Databricks estate will not move. OneLake-as-native-storage is for something new. Databricks holds Delta features six to nine months, then rolls them into the spec. Where the Databricks team ends and the Fabric team begins. Microsoft shops should consume through Fabric, not hand users a Unity Catalog login.
- Fabric SQL is his rising number three, under semantic models and lakehouses. Transactional, blocking, small operational tables for apps. Not on every F2. Lakehouse tables are for read-only columnar loads into the model.
- Warehouse CI/CD. Git, parameters, pre- and post-deployment scripts, a representative slice of production (two years, not ten). Tommy handed him the article and they moved on.

**Contested. Do not flatten.**

- Where a skill lives. Tommy, from about 1:00:17: each semantic model gets its own skill. How to query it. Validation against the source of truth. Canonical datasets. The Anthropic warehouse-skill pattern: if the user asks about a business domain, invoke the skill. Department weighting, quota, open rate and close rate, the time window people actually look at. Same instructions for data agents, Copilot, and Claude Code, because the intricacies are the model's, not the agent's. Mike: that is an ontology. Skills span many views. Tommy said "I actually disagree more," then did not restate a landing. The close puts "instructions, skills, ontology, and training" in one level and does not say which box they go in. Write the disagreement only if he still wants the per-model skill. Do not publish Mike's higher-level skill as Tommy's correction.
- Governance and security. Tommy's level three is the wide phrase. Mike narrowed it, live, to "can we distribute and trust the data?" Tommy agreed that narrowing is enough. Use Mike's narrower line as the level, and say they tightened it. Do not write a governance survey.

**Do not rewrite.** [You're AI Ready. Your Organization Isn't.](/2026/08/12/youre-ai-ready-your-organization-isnt/) said nobody has defined AI-ready for an organization, and started a 30-60-90 on data quality. This episode is the definition. Do not retell the personal-vs-org split. Ep 566's "No Governance, No AI Yet" (six customer rollups, one word "customer") is the same foundation argument with a weaker story. The book and the product hierarchy are the sharper client story, and they belong inside the ladder, not a second governance post. [Why I Built Skill Vault](/2026/10/08/why-i-built-skill-vault/) already owns that build. The backlog note `prep-for-ai-agent-not-manual` is "an agent should write the Prep for AI pane." Different claim from "this sentence has an address."

## Locked article — six levels of the building

**Thesis:** AI-ready is a building, and almost everyone is arguing about the furniture. As of November 2026 the order is fixed even when the technology is not. Ground zero is the solution and the team. Then data quality. Then definitions. Then whether you can distribute it and trust it. Then the instructions, skills, and ontology, which still do not have one home. Then the agent people will actually use, which nobody has landed.

**Plot:** opinion, walked as the six floors. Open on James Serra's definition, then his own joke that the list is just data-ready, the work they have owed for ten years. Devil's advocate he raised and then answered: data is never 100 percent, so "ready" is not a finish line, it is a purpose. If you are prepping data for AI with no solution in front of you, you do not know what done is. The FTE story (two departments, two definitions of a product, two definitions of a book) is ground two, and it is the hot take: if they cannot agree, he will not work on it, and marketing's "make all our data AI-ready" fails. Ground three uses the tightened line, distribute and trust. Ground four names the boxes that exist today (Prep data for AI, data agent instructions, semantic views, Fabric IQ) and refuses to pretend they are one brain. Ground five admits the consumption path is still a bet: Claude in everyone's hands, a Foundry data agent, a custom harness, Genie. He said he agrees they do not know yet.

**His words, in order, from 1:12:16:**

0. Choose a solution and a team. What are you actually going to use it for? The team on the model has a strong data foundation and a clear purpose. Data stewards and an owner of the domain got folded in here from Mike, and he restated them as ground zero before the close.
1. Data quality. Dedup, missing values, structured relationships, clear relationships.
2. Business definitions and metadata. Business purpose, data owner, limitations, how entities relate, hierarchies. You cannot get these without the stewards and without the use.
3. Governance and security. After Mike: can we distribute the data and trust it?
4. Instructions, skills, ontology, and training. Both the skill and the ontology are required. He does not care, on the close, which implementation wins.
5. The agents and the tooling users consume. The final delivery. Still open.

**Do not pull into this post:** the OSI airport tour, the three-copies-of-one-table tour, Fabric SQL, the warehouse CI/CD article, the adoption-roadmap score, the Max Weber opening. One sentence on "there is no shared brain yet" is enough for ground four. The routing rule (which sentence goes in which box) can be one short section or its own leftover. His call. Default is one section, because the level is "these things exist and you need them," not a James Serra annotation.

## Other angles

### Stop saying you do AI

**Thesis:** "We are going to do AI" is the same empty sentence as "we do data." Nobody's job is data. The work is business intelligence, or agentic tooling pointed at a solution. Treating AI as a verb is how a program starts with no purpose and then asks why the data is not ready.
**Plot:** short opinion. It is the sentence that produces ground zero. Can open the ladder piece, or stand alone if the ladder stays structural. Fresh against the August org-readiness post, which was about roles and a 30-60-90, not the verb.
**Material:** 36:19. "Have you ever said, I do data? My job is not data. Organizations don't do data." He was answering Mike's "if people can't understand the model, the agent can't." He took it somewhere else. Keep Mike's model-readability point as the setup, attributed, or cut it.

### The sentence has an address

**Thesis:** A business rule is not "documentation." It has a consumer, and the consumer decides the box. "Use the sales semantic model for revenue questions" is a data-agent instruction, because it picks a source. "Revenue means net sales amount" goes in Prep data for AI, because it tells the model how to read a column. Write the second sentence into the first box and Copilot never sees it.
**Plot:** how-to, one worked split, then the reason it stays messy. He says you choose the path first: data agent, Copilot, or the self-service flow Anthropic described. There is no shared brain the tools read the same way. Semantic views, ontologies, Prep data for AI, data agent instructions, and the semantic-model instructions still coming. He does not want to call that a problem. It is the current scenario, and it is new. James owns the two example sentences. Tommy owns the "you have to choose the action before you write the instruction."
**Collision:** backlog `prep-for-ai-agent-not-manual` is about who types the pane. This is about which pane. Do not merge them.

### I wanted a skill on every model

**Thesis:** Only if he still holds it after the close. His version: a targeted semantic model is a project, and projects get skills. How to query, how to validate, what this department means by quota, the time window. Any tool connected to that model should read the same skill, the way a repo skill follows the repo rather than the agent.
**Plot:** do not draft until he says the disagreement survived. Mike's answer is the stronger systems argument and it is Mike's. Kurt's "skills generalize" is Mike's citation. The close dumped skills, ontology, and training into one floor and moved on. Safest use is a paragraph inside ground four: we argued, both are required, the box is not settled.

### Semantic models, then OneLake

**Thesis:** If he ranks Microsoft data features today, semantic models are first and OneLake is second. Lakehouses are powerful because of OneLake, not the other way around. Shortcuts and the end of the per-lakehouse resource-group era are the OneLake story. He is glad they stopped saying blobs.
**Plot:** thin alone. One section is a brag, not an argument. Use it if a later post needs his ranking. Do not write Mike's Fabric SQL rise or the Databricks six-to-nine-month holdback as his.
**Material:** 19:02 and 20:39. "The only reason I think they're so powerful is because of the OneLake integration."

### The tinkering left, and he thinks they lost something

**Thesis:** The day moved from "does this DAX work, is that the blue, why is this number wrong, let me Google it" to the questions that move the project. He is okay with that. He also thinks something is lost by not doing the tinkering. Side projects that would never have shipped (Skill Vault, and he names credit ratings and a Fab request) shipped because the build got cheap enough to do next to client work and a family. He did not write a line of Skill Vault. He is proud of the vision and of a client already asking for the next feature.
**Plot:** leftover, not this episode's article. Mike owns the exhaustion, the word-precision rant, and the phone-a-bot PRD. Tommy owns the okay-with-a-caveat and the Skill Vault proof. Skill Vault the product is already a post. This would be the labor shift, and only if he wants the Weber setup. Mike parked it on purpose.

### Skip

- Chicago meetup and Desktop Bridge. Promo. His impression of wireframe-to-thin-report is real and already covered by the agent-builds posts. Not a new angle.
- Warehouse CI/CD. He punted.
- Adoption roadmap scores. Mike.
- OSI, the airport, conceptual versus physical. Mike. Tommy's only add is that the concept already exists and the fight is where you put the file. That add is the last paragraph of "the sentence has an address."

## Drafted 2026-12-02

- **Published 2026-12-02:** moved to `published/2026-12/`, draft: false, live at https://promptingbi.com/2026/12/02/ai-ready-data-is-a-six-story-building/. Humanizer + delete-ai-words pass before publish. Tommy shipped with the drafted defaults, leaving the open questions below unanswered, so they stand as written.
- **Post (as drafted):** `src/content/blog/drafts/2026-12-02-ai-ready-data-is-a-six-story-building.md` (draft: true). Title "AI-Ready Data Is a Six-Story Building". Planned URL `/2026/12/02/ai-ready-data-is-a-six-story-building/`. About 2,060 words.
- **Notion:** https://app.notion.com/p/42ae74c69c1881718090fce5780b2568 (Status Drafting, Episode relation set).
- **Images:** `public/images/2026/12/ai-ready-data-is-a-six-story-building-{banner,boxes,routing}.jpg`. The banner is the six-floor building and is also placed inline after the floor list, so the two 4:3 diagrams went to floor 4 (separate boxes with no shared brain; the routing rule).

**Spent (Tommy, by timestamp):**

- 25:51 hook: the biggest client conversation, no standard in location, technology, or concept.
- 26:42 James's definition and "that's just data-ready." Definition quoted from James's published post, not the spoken read.
- 29:11 to 30:27 devil's advocate: data never 100 percent, holy grail, business keeps changing, walls and door before the foundation. 34:21 no purpose means you don't know what ready or done is. 35:48 to 36:19 don't boil the ocean, pointed and targeted models.
- 38:34 to 39:31 ground zero: why did you choose this model, cart before the horse, governance foundation with accountability, ownership. 41:10 restated with data stewards.
- 41:10 FTE story (two departments, product, category, subcategory, two definitions of a book), no company name. 41:37 floors one and two lists. 42:20 marketing hot take.
- 47:48 to 49:01 "the problem is the technology, or really the location"; conceptual model exists anyway; the list of boxes.
- 53:02 to 55:07 James's two routing sentences (quoted from his published post), choose the action first, data agent / Copilot / Anthropic self-service, no shared brain, "I don't want to call it a problem."
- 1:00:17 to 1:07:38 the per-model skill position, written as unresolved. 1:11:45 "maybe a new concept besides skill."
- 1:12:16 the six floors. 1:14:33 floor three tightened to distribute and trust, written as "I got pushed on that, and fairly."
- Co-host material used only as an unattributed counterpoint: skills as general processes across many models, model-specific rules attached to the tables (1:08:02 to 1:09:25).

**Left out:**

- "Stop saying you do AI" (36:19). Still a clean leftover.
- "The sentence has an address" is now partly spent: the routing rule is one subsection inside floor 4. If it becomes its own post, it needs a new worked split, not James's two sentences again.
- Everything on the "Do not pull" list: OSI airport, three copies of one table, Fabric SQL, warehouse CI/CD, adoption roadmap scores, Max Weber, the OneLake ranking, the tinkering/Skill Vault beat.
- Co-host-only lines: model readability (34:51), the "owner of the domain" framing, "nothing different in 10 years," the Fabric IQ MCP handoff gap, the Claude / Foundry / harness / Genie list, the certification question, meeting notes attached to a table.

**Attribution correction to the lock above:** item 4 says "He does not care, on the close, which implementation wins." On re-read, 1:14:33 ("We're going to debate about what is a skill and what is the ontology object? Regardless, they're both needed. I don't really care what you do with them") sits inside the co-host's step-by-step review of the list (he says "I agree with that one" per floor, then "what did you mean by five"). Not used as Tommy's. The post only claims floor 4 needs both, which follows from Tommy putting both on one floor. Same for "ten years" at 26:42: that sentence follows "You're right," so it reads as the co-host's. The post says "since Power BI showed up," from Tommy's own 29:42.

**Decided on Tommy's behalf (he was unavailable):**

- Title, slug, description, tags, Notion Topics.
- Routing rule as one subsection inside floor 4 (the angle default), with the DAX-generator mechanism linked to Microsoft Learn.
- FTE story included, no company name, "book" left ambiguous.
- Per-model skill disagreement included as "I haven't fully landed," with the pushback unattributed.
- Floor 5 options limited to Tommy's own list from 54:38.
- Semantic views described as public preview at Ignite (Nov 17, after the recording; verified on Microsoft Learn).
- "Training" listed on floor 4 but not explained.
- Closing prediction (some floor 4 boxes merge within a year) is the drafter's, in house style.
- No adjacent-episode mining this run.
