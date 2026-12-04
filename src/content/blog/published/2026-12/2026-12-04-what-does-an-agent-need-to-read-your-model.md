---
title: "What Does an Agent Need to Read Your Semantic Model?"
date: 2026-12-04T09:00:00Z
permalink: "2026/12/04/what-does-an-agent-need-to-read-your-model"
description: "Read, Build, or Write: every path into a semantic model needs a different key. Here's which one, and why a client's Fabric app showed nobody a number."
featured: /images/2026/12/what-does-an-agent-need-to-read-your-model-banner.jpg
draft: false
tags: [semantic-models, microsoft-fabric, power-bi, ai-agents, mcp, governance]
---

A client's BI team recently built a Fabric app on one of their semantic models. An agent did most of the build, and it worked for everyone who built it. Then they shared it. Everyone on the list had the app and Viewer on the workspace, and nobody could see a single number.

What they were missing was access to the model. From what I've seen, a Fabric app on a semantic model needs the XMLA endpoint turned on and Build permission on the model, and that's just to consume. The fix is still open on their side, so further down is what I'd do.

That story is a small version of a question I keep getting: what does an agent need to read your semantic model? Agents, apps, MCP servers, and notebooks all want in. Each one comes through a different door, and each door takes a different key. Decide which door before you hand out keys.

This keeps biting teams because nobody has decided what a Fabric app is for, Microsoft included.

![A Fabric app window with empty chart outlines and three people in front of it on the left, a dotted line to a person holding up a single key in the middle, and a semantic model's connected table cards inside a shield with three keyholes of different sizes on the right](/images/2026/12/what-does-an-agent-need-to-read-your-model-banner.jpg)

## Three things an agent can read

When someone says "give the agent access to the model," they mean one of three things, and each one needs a different permission on the semantic model.

- The answers. The agent asks a business question and gets a number back. That needs **Read**.
- The query surface. The agent writes its own DAX, runs it, and checks the result. That needs **Build**.
- The definition. The agent reads the tables, relationships, and measure expressions themselves, the TMDL. That needs **Write**.

Read is what a workspace Viewer gets. Build is what Analyze in Excel and the XMLA endpoint have always needed. Microsoft's docs say [Build is required for read access through the XMLA endpoint](https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/service-premium-connect-tools), and even then a Build user is a database reader who can't see the model's internal metadata. Pulling the definition through the [Fabric REST API](https://learn.microsoft.com/en-us/rest/api/fabric/semanticmodel/items/get-semantic-model-definition) requires read and write on the model, and the only scopes for that call are ReadWrite ones. The [INFO.VIEW functions](https://learn.microsoft.com/en-us/dax/info-view-measures-function-dax) will run for anyone, but they hide the measure expressions from users without Write.

![Three nested rings: a speech bubble on the outer ring for answers, code brackets on the middle ring for queries, and a document with a hierarchy at the core for the definition, with three agent nodes on dotted paths reaching inward from the left](/images/2026/12/what-does-an-agent-need-to-read-your-model-keys.jpg)

Two things to know before you plan any of it.

Build was never a security boundary. Microsoft calls it [primarily a discoverability feature](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-permissions) and says outright that Read without Build "should not be relied upon to secure sensitive data." Row-level security is the boundary, and it only binds people with Read or Build. Anyone with Write, which includes every workspace Contributor, Member, and Admin, reads the whole model regardless of roles. That matters a lot once an agent runs as one of them.

And if your notes say the XMLA endpoint is read-only by default, they're stale. [Read-write became the default on capacities in June 2025](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/enabling-broader-adoption-of-xmla-based-tools-and-scenarios/5172784), even though the XMLA page on Learn still says read-only.

## Match the agent to the door

If the agent is answering business questions, send it through Microsoft's front door. The [Fabric IQ MCP server](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp) is read-only and runs as the signed-in user, so RLS and object-level security still apply. In Microsoft's words: "You don't need a workspace role or Build permission on the semantic model." [Fabric data agents](https://blog.fabric.microsoft.com/en-us/blog/update-to-required-permissions-for-semantic-models-in-fabric-data-agents) moved off Build this year too. The control that matters here is a per-model switch in the [Copilot settings](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-semantic-models): "Allow any person with only read permissions to use AI (for example, Copilot, Microsoft's MCP tools) on this model and its related reports." It's on by default. Go through your certified models and decide which ones should have it on.

An agent writing and testing DAX is doing developer work, so it gets developer access: Build, through XMLA or the [Power BI MCP endpoint](https://learn.microsoft.com/en-us/power-bi/developer/mcp/remote-mcp-server-get-started), which is still in preview. I'd give that to the same people who'd get Analyze in Excel, not to everyone who opens a report.

An agent that has to understand or change the model needs the definition, and I don't hand out Write on a production model for that. My preference is to give it the TMDL from the PBIP project in source control. It reads the whole model from files, and nothing in the tenant changes. When it has to work against a live model, run the [modeling MCP](https://learn.microsoft.com/en-us/power-bi/developer/mcp/power-bi-authoring-mcp) against a dev workspace where Write is the point, and keep it [away from production until it reports back](/2026/08/17/dont-let-your-agent-touch-fabric/).

## Why the client's app went dark

A Fabric app reads a semantic model through the semantic model connector, and that connector supports exactly one operation: run a query. Every query runs as the person looking at the app. The [connector docs](https://learn.microsoft.com/en-us/fabric/apps/connectors) are blunt: "Semantic models support delegated authentication only." There's no setting to run the model connection as the app owner.

So having the app and having the model are two separate grants. Power BI Desktop for Apps [says it directly](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-for-apps/overview): "Sharing the app doesn't automatically grant access to its semantic models." Most of us are used to a report and its model traveling together, so this catches people.

Which grant viewers need depends on which page you read. The [Power BI update notes](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-latest-update-archive) say that by the end of August, app consumers need only Read on the model, and authors still need Build. The connectors page still says semantic model queries need the caller's model permissions "including Build." In my client's tenant, Viewer on the workspace didn't get anyone in.

There's a quieter trap too. If the model has RLS, a viewer with Read or Build sees nothing unless they're in a role. The people who built the app had Write, so RLS never applied to them. "It works for me" was true for every one of them.

Here's what I'd check, in this order:

1. Re-share with the model checked. The [share dialog](https://learn.microsoft.com/en-us/fabric/apps/share-app) walks the app's lineage and lists the semantic model with baseline permissions preselected. The person sharing needs authority to share the model too, so if central BI owns the model, central BI does this step.
2. Grant it to a security group, so the next hire gets in without a ticket.
3. Check RLS role membership for that same group.
4. Check licenses. The app itself runs on a Fabric Free license, but the model connection runs as the viewer. If the model sits in a Pro workspace or on a capacity below F64, [every viewer needs their own Power BI license](https://learn.microsoft.com/en-us/fabric/apps/licensing) to read it.
5. Check Direct Lake. If the model is Direct Lake with single sign-on, viewers also need access to the lakehouse underneath it.
6. Check the tenant settings. In my experience the XMLA endpoint has to be on. Microsoft's app docs don't list it, so confirm it in yours.
7. Test as a real viewer before anyone announces anything. The builder's access hides every one of these problems.

And don't fix it by making everyone a Contributor. The numbers show up, and RLS stops applying to all of them.

## Is the lakehouse the way around it?

That was my first instinct too. Point the app at the lakehouse and skip the semantic model permissions entirely. It's half true.

Fabric apps connect to lakehouses, warehouses, and SQL databases through SQL connectors, and those default to application authentication: they access the source as the app item owner. Viewers need nothing beyond the app. That's the appeal. The same docs tell you the catch. With application authentication, you enforce per-user access through the app's own permissions, so your security model gets rebuilt inside the app, running on one person's account. When that person leaves the company, the app has a problem.

Switch the connector to delegated and you're back to per-person grants, with one more gap. Sharing the app grants access to the lakehouse's SQL analytics endpoint but [not Read on the parent lakehouse](https://learn.microsoft.com/en-us/fabric/apps/share-app). Someone still grants that by hand.

And you lose the measures. The lakehouse has your gold tables, but your definition of revenue lives in the model. Every calculation the model already agreed on gets rewritten in SQL inside the app, and that's how two numbers for the same thing get started.

So the lakehouse moves the permission work into the app. I still use it, with a split:

- Reports and agents read the model. The agreed numbers live there, and the access already works for the people reading them.
- Apps read the lakehouse and write to a database. The lakehouse connector is read-only, so warehouses and SQL databases take the writes.
- An app that has to show the agreed number reads the model, and its audience gets model access as a planned step, the same way a report audience does. That's the rule from [The Agent Builds the App Faster](/2026/11/04/the-agent-builds-the-app-faster/): the app should read the definitions in your semantic model.

![Two flows side by side: on the left, three people each run their own line through an app window to the model's tables; on the right, one person's single line runs through an app window with a shield inside it to a stacked lakehouse and a database cylinder](/images/2026/12/what-does-an-agent-need-to-read-your-model-two-paths.jpg)

## Nobody has decided what a Fabric app is

In November I said Fabric apps might be [two products under one name](/2026/11/04/the-agent-builds-the-app-faster/), and Microsoft's own pages still describe both.

The [Fabric Apps overview](https://learn.microsoft.com/en-us/fabric/apps/overview) lists internal tools and dashboards, data exploration, and visualization as ideal uses. The [Power BI team's Ignite post](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-at-ignite-building-on-the-momentum/5422974) says apps "can accept inputs, preserve shared state, and support operational workflows," then covers both ends in one sentence: "everything from a focused portal for a team's reports to a planning app where people enter targets, approve them, and comment in context." Two lines later: "Reports aren't going anywhere." And the button in Power BI Desktop for Apps is labeled **New report app**.

When the product can't say whether it's for reporting or for application integration, teams build reporting apps and expect them to share like reports. That's where my client landed.

The most honest document Microsoft has on this is the connector table. A semantic model gets one operation, run a query. A lakehouse is read-only. Warehouses and SQL databases get read, create, update, and delete. The platform tells you what an app is for by where it lets you write.

This just confirms it for me: **Fabric apps are built for input.** Targets, approvals, comments, the operations request that used to live in an email thread. That's [writing forward](/2026/10/21/stop-hitting-reply-on-your-data/), and the app gets the write. If an app only reads, ask why it isn't a report, since the report's access story is one your team already knows. Microsoft hasn't made that call yet, and until it does, the permission questions land on the BI team.

## The minimum-access checklist

This is the checklist I'd keep next to each model's instructions page, so an agent (or the next developer) checks access before it builds anything. Here's the Fabric app slice. The full version covers every door in the table below.

```markdown
## Access check: Fabric app on a semantic model

Run before sharing. Report each line as PASS, FAIL, or UNKNOWN,
with the evidence you used.

1. Connector: semantic model connector, delegated (runs as each viewer)
2. Grant: the viewer group has Read on the model
   - If queries still fail with Read, test Build and record the result
3. Shared with the model checked, by someone allowed to share the model
4. RLS: the viewer group belongs to a role, or the model has no RLS
5. License: F64 or higher, or every viewer has Pro or PPU
6. Direct Lake with SSO: the viewer group can read the lakehouse
7. Nobody was made Contributor to get in
8. Tested signed in as a real viewer, not the builder

If any line is FAIL, do not share. Report the line and the reason.
```

| The agent reads | Path | Permission on the model |
|---|---|---|
| Answers | Fabric IQ MCP, data agent, Copilot | Read |
| The query surface | XMLA, executeQueries, Power BI MCP endpoint | Build |
| The definition | TMDL through the API, INFO functions, modeling MCP | Write |
| A Fabric app's numbers | Semantic model connector, as each viewer | Read per the August notes; test Build |

![A report page with a bar chart and a line chart sends one dotted arrow out to a person, while an app window with form fields and a check button sends data to a database cylinder and gets data back](/images/2026/12/what-does-an-agent-need-to-read-your-model-input.jpg)

## Takeaways

- Decide what the agent reads before you grant anything: answers need Read, the query surface needs Build, the definition needs Write.
- Build is a discoverability feature. RLS is the security boundary, and it doesn't bind anyone with Write.
- A Fabric app queries the model as each viewer, and sharing the app doesn't share the model.
- The lakehouse moves the permission work into the app, on the owner's identity, and you lose the measures.
- Reports and agents read the model. Apps read the lakehouse and write to a database.
- Microsoft hasn't decided whether a Fabric app is a report or an application. Build yours for input.

**Key takeaway:** this week, open one Fabric app your team has shared and sign in as someone who only has Viewer. Whatever breaks is your access plan.

My prediction, and it's speculation: within a year Microsoft splits the app story in two. Report apps will share their model's access the way reports do, and data apps will run on their own database. Until then, write the checklist before the agent builds the app. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
