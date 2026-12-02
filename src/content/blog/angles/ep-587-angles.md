# Ep 587 angles — Microsoft Ignite Reactions, Part 1

Ore file. Draft later from `transcripts/ep-587.txt`. Do not treat this as the article.

- Episode: 587
- Title: Microsoft Ignite Reactions - Part 1
- Air date: 2026-12-08 (Notion). Part 2 is the Thursday episode (November feature summary and the smaller features).
- Notion: https://app.notion.com/p/409e74c69c18805587f0e75ba0f58c32
- Sources on the EMP page: Fabric blog "Build and operate intelligent apps with Microsoft Fabric: new capabilities at Ignite" (https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/build-and-operate-intelligent-apps-with-microsoft-fabric-new-capabilities-at-ign/5423020), Azure Ignite 2026 blog, HorizonDB section (https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/#azure-horizondb-and-fabric-horizondb), Alex Dupler on Rayfin query reduction (https://savoy9.github.io/rayfin-performance-query-reduction/).
- Transcript: `transcripts/ep-587.txt`
- Source: local master `587.mp3`, Whisper turbo. No speaker labels. Whisper: Postgres as "post-aggress" and "Hostgres", HorizonDB as "Verizon DB" once, RRF as "RFF".
- Duration 46:53. The last ~4 minutes is an AI-generated song about Skill Vault. Not a source.
- Mike attended in San Francisco. Tommy did not.

**Mike-only. Do not put in Tommy's mouth.**

- The floor and the keynote: NFL sideline tablets, Premier League and Arsenal, the F1 pit wall, buses to Chase Center, 17,000 to 20,000 people (his estimate). Satya on IQ, local models, and the software factory. A Copilot VP (Whisper: Jordan) on security. Arun on data.
- IQ layers (web, work, Fabric) as tool calls that spend Copilot credits. That is his understanding, stated as such. Verify before printing.
- Local models. Surface laptops up to 128 GB of unified memory. MAI models. Mixture of experts, layer swapping, hardware as capex, a model on an airplane. Tommy's only part is skepticism (beta tester for life, "the diet version"). Skip the whole thread.
- **Five minutes to wow moved.** A polished report no longer fits in five minutes. A polished app does. The goalposts moved: people now expect analytics to look like an app. Themes.powerbi.tips plug. Tommy: "That's a great statement." It is Mike's. Do not lift it.
- Alex Dupler: a Power BI page fires many queries because one visual is one query. A Fabric app can run one bigger query and split it, do in-visual calcs, or swap the query on map zoom. Efficient if you know, abusive if you don't.
- HorizonDB walkthrough from the PM (Charles). Postgres in Fabric with Entra, hyperscale, OneLake mirroring. Not in his North Central US tenant at first, then it showed up under the workspace's new-item list without an admin switch. In his understanding, the default database for Rayfin apps.
- **Disagrees with Tommy.** You can build a Power BI report on HorizonDB. Four SQL places now: lakehouse SQL endpoint, warehouse, Fabric SQL database, HorizonDB. Agents default to Postgres because they were trained on it and the docs are open.
- Cost guess. Fabric SQL's smallest max is 2 vCores and HorizonDB's may be 1, so HorizonDB might run cheaper. He says he has to test it and challenges them to rerun their SQL workloads. Not a fact yet.
- Database Hub sees Azure, Fabric, and Cosmos DB together.
- Ignite felt developer-centric. Everyone becomes a developer. "I'm not ambitious enough." Power BI Desktop gets Fabric apps, coming in the next few versions.

**Do not rewrite.** [Fabric Is Best as a Backend](/2026/10/05/fabric-is-best-as-a-backend/) owns FaaB. [The Team That Owns the Data Should Own the App](/2026/11/19/own-the-data-own-the-app/) (When Leadership Builds part 3, live November 19) owns "BI owns the pipeline, why only reports," keys of the kingdom, in-house first, and evolve or die. Tommy names that post on tape. [Anonymous Access Lets Fabric Apps Leave the Tenant](/2026/10/14/anonymous-access-fabric-apps/) owns the non-trusted-data news. Ep 581 owns Database Hub: the seven-year inversion, the iceberg, the bare skill. Ep 579 owns "Power BI stopped being the hub." Ep 578 owns Fab MSS. The ore below is mostly fuel for those, not new spines.

## Mined Tommy material

- **Read the tea leaves.** He loves these posts because they are explicit and still have a current under them. Three milestones on both the Ignite blog and the Fabric blog: Fabric Apps, HorizonDB, Database Hub. Fabric apps are GA. Microsoft's number is 100,000 apps created. Cite the blog, not him. Rayfin in VS Code or your own harness. Non-trusted data already covered. Serverless Postgres in Fabric for transanalytical queries, mirroring, sync tables, and agentic tool consumption. "Databases are going to just become more and more vital."
- **Fabric apps in Desktop, his first read.** "Really just Fabric apps for Windows, based on my own kind of testing." One line. A future episode goes deep. Hold it for that.
- **His question, and his own answer.** "Is 2026 the year that Fabric stopped being an analytics platform and is now an app platform?" After Mike's five-minutes answer, Tommy's answer is no. That framing is "cutting it short." "Fabric is a back-end and that is its most powerful feature." OneLake plus the agentic capabilities: he can build apps and still do the same BI work. He credits Mike as having called it, and jokes Mike should give the next Ignite keynote. He cites his own November 19 post.
- **The user-group member.** A member who started on Tableau was amazed by Power BI until they needed a custom visual: "so dang difficult. I almost built my own and I don't even know D3." The quote is the member's. Tommy's point: a custom visual, a Fabric app, or a report all sit on the same backend now.
- **Citizen developer on steroids.** He hesitates over the term. This is the conversation from when Power BI arrived: IT no longer owned the data, no more waiting on SQL Server, SSRS, and SSAS for every visual. Now the engineering team no longer owns all the storage and how it is structured. "We have the ability to curate and shape that the way we need to," from an app or a report. Apps GA plus database management is Microsoft letting citizen developers, not only engineers, store data where it fits best. This is the fresh historical parallel on the tape.
- **Why HorizonDB, his explainer.** If you have never heard of Postgres, why not a normal SQL database? Beyond speed on transanalytical queries, Postgres is where agentic and RAG workloads went. Vector search and indexing, full-text ranking, hybrid search with RRF (he says "replicable ranked fusion." It is reciprocal rank fusion. Fix it if printed). The use he means is consumption: "I want my agent to understand everything going on with our data." You want an AI-developer foundation. "You're not going to use this for your Power BI reports." Defined, specific workloads. The "best way for agentic workloads" line is his opinion. Do not print it as a benchmark.
- **He softens after Mike pushes back.** "Not that you can't use the HorizonDB with your Power BI reports, but again, the kind of intended purpose." He reads a customer quote (Whisper: Dylan Addington. Verify name and company from the Azure blog before printing): HorizonDB is changing the boundary between operational data and intelligence, instead of a new data store for every capability. No vocative in this turn, but it answers Mike's objection, so it is his.
- **BI never needed vector search.** "A lot of us in the BI space probably don't have a lot of experience... with vector search, with RAG... because it just wasn't the playground we were in." Owning the data and the pipeline, with this in Fabric, sets BI up to join that process. "This is just a start." This is the second fresh claim on the tape.
- Database Hub: "I love database hub." Nothing new beyond ep 581.

## Recommendation

**The database came back, and it isn't for your report.** Title direction: "The Database Came Back. It Isn't for the Report." Merge with ep 581. Plot: for seven years the database was what the report sat on. His reporting path left it for lakehouse and Direct Lake, and the Database Hub doesn't even show the SQL analytics endpoint (581). Then Ignite puts Postgres in Fabric, and the reason is agents: vector search, hybrid ranking, retrieval over your own data. BI people never needed that skill because it was not our playground. Owning the data now means owning what the agent retrieves. State the counter without a name: you can still report off it. He conceded "not that you can't." Close on the Database Hub iceberg from 581 as the operating side. Leave the Rayfin default-database claim and the vCore cost guess out until someone tests them.

Second, if he wants the history piece: **managed self-service just left the report.** Merge with ep 578's Fab MSS. The Power BI arrival (IT stopped owning the visual) is the spine. Engineering stops owning the storage. Then who gets a database, and the rules. It sits next to part 3 without repeating it. Part 3 is what the BI team builds. This one is what the BI team lets others build on its backend. Flag the tension in the draft, because he holds both.

Third, timely but thin: **Ignite was a backend conference.** Apps, HorizonDB, and Database Hub are all backend stories. His "is Fabric an app platform? No, a backend" fits in one paragraph pointing to the FaaB post. Wait for Part 2 (the Thursday episode) before writing any Ignite recap. One recap, both episodes.

## Other angles

### Fabric apps in Desktop are Fabric apps for Windows

**Thesis:** none yet. One line from early testing.
**Plot:** hold for the dedicated episode.

### A custom visual, an app, and a report share a backend

**Thesis:** The Tableau-to-Power-BI custom-visual pain is gone because the visual is no longer bound to the report.
**Plot:** a section of the backend or Fab MSS post. The member's D3 line is a quote from someone else.

### Skip

- Venue, sports demos, crowd size, local-model hardware, MoE.
- Five minutes to wow, Alex Dupler query math, HorizonDB rollout and cost guesses. Mike's.
- The closing song.

## Locked 2026-11-30

Tommy picked **managed self-service just left the report**. Merged with ep 578 Fab MSS and ep 582's Power BI history. Notion: no existing row claims it ("Self-Service Moved Into the Agent" is agent read access on the model, ep 583, different layer).

Tommy material by source, all vocative-checked:
- Ep 582 [12:31-13:56]: Power BI was shadow IT for its first five years. BI's job is communicating information. SSRS took months. Least path of resistance. "The very reason we have managed self-service today": orgs could not stop people building their own reports. "Business intelligence was owned by IT... their old SQL servers."
- Ep 587 [24:57-26:21]: same conversation, on steroids. Engineering no longer owns the storage blobs or how the data is structured. "Curate and shape that the way we need to." Apps GA plus database management lets citizen developers, not only engineers, store data where it fits. User-group member's custom-visual pain (member's quote, label it).
- Ep 578 [53:16-55:10]: Fab MSS. Operations approval-input app, read/write on a SQL database, no ask to BI. MSS was always reports. Three years ago: "notebooks, but why?" Now: edit on a database so a team builds apps for its team. He asked for a better name.
- Ep 578 [1:03:18-1:04:33]: OneLake orchestration. Marketing database they can write to, shortcuts, optimized, the campaign-creator app. Operations PDFs. Three skills: semantic modeling, agentic writing, OneLake orchestration.

Neighbors to point at, not repeat: Tiger Team (Sept 18) owns "the three ownership models don't fit lakehouses" and domain accountability. Nov 4 owns "Fabric Apps are MSS with a faster engine" and the app-or-report test. Nov 19 owns "BI should own the app." The tension with Nov 19 is in the draft on purpose.

His calls: name stays Fab MSS. Nov 19 tension = the same split as Power BI MSS (BI owns gold data and production/leadership apps, teams own team apps on a database BI hands them). Rules = own database per team, read gold through shortcuts or read-only connectors, never write to gold, named owner. HorizonDB gets a full "BI never needed vector search" paragraph. Date Nov 30. No real story given, so the operations approval app stays hypothetical.

Drafted: `drafts/2026-11-30-managed-self-service-just-left-the-report.md`, Notion https://app.notion.com/p/428e74c69c1881cca04adbf42618ab62 (Episode relation 587, 578, 582). Filed as Ideas: "The Database Came Back. It Isn't for the Report." (vector-search paragraph now spent, lead with 581's inversion) and "Ignite Was a Backend Conference" (wait for Part 2). Facts checked against the Azure Ignite blog: Fabric apps GA, Fabric HorizonDB public preview and the Postgres backend for Fabric apps, Database Hub GA. The 100,000-apps number was not verified and stays out.

## Filed 2026-12-02

Cross-episode pitches that draw on 587. Claimed, do not re-pitch.
- Idea: [One Intake Form for Everything Built Without You](https://app.notion.com/p/42ae74c69c1881a6bba0ccb51d9972e9) (583, 584, 585, 587). Fab MSS team databases are one of the three builders.
- Idea: [BI Learns Retrieval](https://app.notion.com/p/42ae74c69c18813eb98ac51c419e475d) (587, 585). The hands-on build after the MSS post's vector-search section.
- EMP 591, Dec 22: [Four SQL Surfaces, One Bake-Off](https://app.notion.com/p/42ae74c69c1881f2b0d4fbb128900131). Mike's "rerun the workloads on HorizonDB" challenge plus the four-SQL list. Overlaps the old unnumbered EMP row "Fabric Decision Guide - Choose A Data Store" (Feb 2025).
- EMP, unscheduled: [Fabric Apps in Power BI Desktop](https://app.notion.com/p/42ae74c69c18814987a5ccce22f3a247). The deferred deep dive. Schedule when the Desktop build ships.
