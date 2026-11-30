---
title: "Managed Self-Service Just Left the Report"
date: 2026-11-30T09:00:00Z
permalink: "2026/11/30/managed-self-service-just-left-the-report"
description: "Managed self-service always governed the report. With Fabric apps GA, it has to govern who gets a database. Here's Fab MSS and the rules I'd use."
featured: /images/2026/11/managed-self-service-just-left-the-report-banner.jpg
draft: false
tags:
  - microsoft-fabric
  - power-bi
  - business-intelligence
  - governance
  - adoption
  - ai-agents
  - data-culture
source:
  episode: 587
  title: "Microsoft Ignite Reactions - Part 1"
  notion: "https://app.notion.com/p/409e74c69c18805587f0e75ba0f58c32"
  transcript: "transcripts/ep-587.txt"
---

If you came into this space after Power BI did, here's something you might not know. Business intelligence used to belong to IT. You wanted a report, you went to the team that ran the SQL Servers, filed the request, and waited. An SSRS report could take months, and it usually wasn't great when it showed up.

Then Power BI arrived and people stopped waiting. For the first five years or so, plenty of organizations treated it as shadow IT, because anyone could build a report and it wasn't on the approved list. They tried hard to put it back in the box. They couldn't. The job of BI has always been communicating information, and people will always take the path of least resistance to do it. If the official path was too slow, they went back to the source systems anyway.

That's the real reason **managed self-service** exists in the shape it does. Organizations couldn't stop people from building their own reports, so we built a framework around it.

I think we're watching the same movie again, one layer down.

My position: managed self-service has always governed the report. With Fabric apps generally available, the question it has to answer now is **who gets a database**. I've been calling that **Fab MSS**: Fabric as a backend for managed self-service.

![A server tower on the left passes a single report page out through a narrow slot. A dotted path flows right to a database on a round platform, which connects by dotted lines to three team databases, each with its own app window and two people beside it](/images/2026/11/managed-self-service-just-left-the-report-banner.jpg)

## The unit was always the report

Every managed self-service conversation I've had comes down to the same split. Central BI owns the gold semantic model. The business owns the reports built on it, in its own workspaces. You can argue about Build permission and certified models all day, but the thing being governed is a report.

When Fabric showed up three years ago, the access conversation got awkward fast. Who is Fabric for? What do we give the business? The honest answer was something like "I guess we give them notebooks... but why should we?" Nobody had a great reason to hand a marketing analyst a Spark session. Reports stayed the unit.

I've already argued that [the old content ownership models don't map cleanly onto a lakehouse](/2026/09/18/central-bi-is-a-tiger-team-now/). This is the next step past that. The unit itself is changing.

## The storage just left engineering

When Power BI arrived, IT stopped owning the visual. You didn't have to go to the SQL Server team to get a dang chart. What's happening now is the same thing on steroids. The engineering team no longer owns all the storage and how the data is structured. A business team can curate and shape its data the way it needs to, in the storage that fits the job, and build on it from an app or a report.

Read Microsoft's Ignite announcements with that in mind. Three milestones carried the data story: **Fabric apps** went generally available, **Fabric HorizonDB** arrived in public preview as serverless Postgres inside Fabric, and **Database Hub** went GA as one place to see databases across Azure, Fabric, and on-premises. [Microsoft's own Ignite post](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/) says great app ideas "come from every corner of the business," and that with Copilot, people can build one in minutes. It also says the quiet part: getting from prototype to production on trusted data "remains the biggest hurdle."

That's not a message to engineers. It tells me Microsoft is letting citizen developers, not only engineers, store data where it fits best and build on top of it. (I'm honestly not sure "citizen developer" is the right word anymore.)

A member of my user group put the old pain well. They started on Tableau and were amazed by Power BI, right up until they needed a custom visual. It was so difficult they almost built their own, and they don't even know D3. That wall is coming down. A custom visual, a Fabric app, and a plain report now sit on the same backend, on whatever data I choose. The artifact stopped being the hard part. The data under it is the hard part.

![Three stages joined by a dotted path: a padlocked server tower holding one report, then a single source card branching into four report pages, then a large database branching into three smaller databases, each feeding its own app window](/images/2026/11/managed-self-service-just-left-the-report-history.jpg)

## Fab MSS: who gets a database

Picture someone in operations who thinks, "If I just had a screen to approve everything coming in, my week would be so much easier." If that person had read and write access to a SQL database, they could build that app themselves. They don't have to ask BI. They don't have to ask a developer.

Every time we've ever talked about managed self-service, we've meant report development. Fabric app connectors and OneLake make this the first time we have to think about it from the storage side: who gets access to the data, and at what level. Reports they can already have. What I'm willing to hand out now, where it makes sense, is **edit access to a database** so a team can build apps for itself.

The first name I said out loud was "FOB MSS." That didn't survive the next minute. **Fab MSS** is what stuck: Fabric as a backend for managed self-service. I'm sure there's a better name out there. Until someone finds it, that's what I'm calling it.

## Didn't I just say BI should own the app?

I did. Earlier this month I argued that [the team that owns the data should own the app](/2026/11/19/own-the-data-own-the-app/). I still believe it, and I don't think this contradicts it.

Central BI owning the gold model never meant central BI stopped building reports. Fab MSS is the same split, one layer down:

- **BI owns** the gold data in OneLake and the production apps the organization runs on, including the ones leadership depends on. When a leader's prototype needs to become the real thing, that's still in-house first.
- **Teams own** their own apps, for their own team, on a database BI hands them.

The approval screen for one operations team is a team app. The budget app leadership runs on is a BI build. Same platform, same data, different owner. If a team app grows into something the whole organization runs on, it graduates to the BI side, the same way a department report gets promoted and certified.

![Two mirrored rows. Top row: a filled semantic model card fans out to three report pages with bar charts. Bottom row: a filled lakehouse with a database on top fans out to three database cylinders, each with its own app window. The same three-person team sits at the left of both rows](/images/2026/11/managed-self-service-just-left-the-report-split.jpg)

## Why BI never needed vector search

The next team that asks for a database may not want the one you're used to handing out.

If you've never touched Postgres, the fair question is why Fabric needs HorizonDB when it already has SQL database. Speed on mixed transactional and analytical queries is part of it. The bigger reason, for me, is that Postgres is where a lot of agent and retrieval augmented generation (RAG) work landed. The Postgres world already has vector search and indexing, full-text ranking, and hybrid search that blends the two with reciprocal rank fusion. That's the toolkit you reach for when someone says, "I want our agent to understand everything going on with our data." Microsoft says Fabric HorizonDB will also serve as the Postgres backend for Fabric apps, so this isn't a side door.

Here's the honest part. Most of us in BI don't have much experience with vector search, embeddings, or retrieval. Not because we couldn't learn it. We never needed it. It wasn't the playground we were in. Can you point a Power BI report at HorizonDB? Sure you can. That isn't the intended purpose, though. It's for defined workloads where an application or an agent has to reason over your data.

What changed is where that playground sits. It's inside the platform we already run, next to the data we already own. Owning the pipeline puts BI in position to be part of that work instead of watching the app team do it. This is just the start.

## OneLake orchestration is the job now

If all of this holds, my own job changes. As a data developer, or a data solutions architect, more and more of my work is how I organize data in OneLake for people who aren't in the data space at all. That may turn out to be as valuable as my ability to build a report. Possibly more.

It sounds like this. "Marketing, here's a database you can write to. It has shortcuts to the data you need, it's optimized, and it has everything your campaign creator app needs." Or: "Operations, you want to improve how you handle these PDFs. I'll structure it so the data flows the right way."

That's why I rank three skills for where BI is heading: **semantic modeling**, **agentic writing**, and **OneLake orchestration**. The first two get the conference sessions. The third is the one that makes Fab MSS safe to turn on.

## The Fab MSS rules

Think about Sunday in an Italian kitchen. Nonna's gravy has been on the stove since seven in the morning, and nobody touches it. That doesn't mean nobody else cooks. Your cousin gets her own burner for the meatballs. She takes what she needs from the fridge. And if the meatballs come out dry, everybody knows exactly whose they were.

That's the whole policy. The gravy is your gold data. The burner is the team's own database. The fridge is a read-only path to gold. The name is how you know who to talk to. Here's how I'd write it down:

1. **Every team gets its own database to write to.** One per team, in the team's workspace, built for the app they described. Not a shared scratch database.
2. **They read gold through a read-only path.** Shortcuts into their workspace, the SQL analytics endpoint, or the semantic model. When you add a connector to a Fabric app, you choose which operations it gets on each source. Read on gold, write on their own database, nothing else.
3. **Nobody writes to gold.** Not the team, not the app, not the team's agent. If a gold number looks wrong, that's a conversation with BI, not a fix inside someone's app.
4. **Every database has a name next to it.** A person in the business who is accountable for what the tables mean and who gets access. A database without a name is a mess nobody owns. (It's the same rule I use for [domain accountability](/2026/09/18/central-bi-is-a-tiger-team-now/).)
5. **Know how many burners are lit.** Database Hub gives you one place to see the databases across Fabric, Azure, and on-premises. Put a recurring look at it on the calendar, before someone else asks you how many there are.
6. **Write the graduation rule before the first grant.** Decide up front what makes a team app an organization app, and what happens when one crosses that line.

![A filled lakehouse icon inside a circle at the center, linked by dotted read lines to three database cylinders around it. Each cylinder carries a small blank name tag and connects to its own app window, and an overview panel of dots above is linked to all three](/images/2026/11/managed-self-service-just-left-the-report-rules.jpg)

## Takeaways

- Managed self-service exists because organizations couldn't stop people from building their own reports. The same pressure is coming for apps.
- Managed self-service always governed the report. Fab MSS governs the database.
- It's the same split as before, one layer down: BI owns the gold data and the production apps, and teams own their team apps on a database BI hands them.
- Each team writes to its own database, reads gold through a read-only path, never writes to gold, and has a named owner.
- HorizonDB puts Postgres, and the vector and retrieval toolkit around it, inside Fabric. BI never needed that skill. Now it's in our platform.
- OneLake orchestration is joining semantic modeling and agentic writing as a core BI skill.

**Key takeaway:** this week, pick one team that keeps asking you for small data tools. Sketch the database you'd hand them: what they write, what they read from gold, and whose name goes on it.

My prediction: within a year, "who gets a database" becomes a standard line in the governance doc, right next to who gets Build on the semantic model. The BI teams that write it first will spend a lot less time finding apps nobody told them about. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
