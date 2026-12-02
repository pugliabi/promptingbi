---
title: "AI-Ready Data Is a Six-Story Building"
date: 2026-12-02T09:00:00Z
permalink: "2026/12/02/ai-ready-data-is-a-six-story-building"
description: "Nobody agrees on what AI-ready data means, but the order is clear. Six floors, from a purpose and a team up to the agent nobody has landed yet."
featured: /images/2026/12/ai-ready-data-is-a-six-story-building-banner.jpg
draft: false
tags:
  - semantic-models
  - microsoft-fabric
  - power-bi
  - ai-agents
  - agent-skills
  - governance
  - copilot
source:
  episode: 580
  title: "Making Data AI Ready"
  notion: "https://app.notion.com/p/409e74c69c1880d3a442fb86e8c788c4"
  transcript: "transcripts/ep-580.txt"
---

"Is our data AI-ready?"

I get that question from clients more than any other right now, and nobody has a good answer. There's no standard for where the work lives or which technology does it. We don't even agree on what the phrase means.

James Serra just published the best attempt I've seen, a three-part series that opens with [What Does It Mean to Make Data AI-Ready?](https://www.jamesserra.com/archive/2026/09/what-does-it-mean-to-make-data-ai-ready/) Here's his definition:

> AI-ready data is data that is accurate, well-described, semantically clear, governed, accessible, and enriched with enough business context for AI to interpret it correctly.

I agree with every word. I also laughed a little, because when you read it back, it's a definition of data-ready. Deduplication, missing values, consistent naming, valid dates. That's the list BI has been fighting since Power BI showed up.

## Data is never 100 percent

Here's the devil's advocate question. Have you ever worked with an organization whose data was 100 percent? I haven't. Clean, fully trusted data has always been the holy grail, partly because organizations never put enough effort into it, and partly because the business keeps changing underneath it. If data quality is the foundation, and you can't put up the walls or a door until the foundation is poured, how is data ever going to be AI-ready?

It won't be, if "ready" means finished. If you're prepping data for AI with no solution in front of you, what are you doing? You'll never get there, because you don't know what ready is. You don't know what done looks like.

Ready only means something next to a purpose.

So don't boil the ocean. You can't prep all of your data for AI. Start with a few pointed, targeted models, and give each one a reason to exist.

In August I wrote that [nobody has defined what AI ready means for an organization](/2026/08/12/youre-ai-ready-your-organization-isnt/). That post covered roles and a rollout plan. The data side still needed a definition, and the most honest one I can give right now is an order of operations.

**AI-ready is a building with six floors.** The technology on the upper floors changes every month. The order of the floors holds.

- **Ground floor:** a solution and a team.
- **Floor 1:** data quality.
- **Floor 2:** business definitions and metadata.
- **Floor 3:** can you distribute it, and can you trust it?
- **Floor 4:** instructions, skills, and ontology, which still don't have one home.
- **Floor 5:** the agent people actually use, which nobody has landed.

Notice I just called data quality the foundation. I've moved it up a floor.

![A six-story building under construction. Dotted circuit lines carry loose data points into a solid teal ground floor, where three people stand in the open doorway. Above them, floor by floor: three data grid cards, a document with a hierarchy tree, a folder beside a check-mark shield, and four separate boxes that don't connect. The top floor is only a dotted outline with a small node hanging at its corner, and a construction crane stands to the right](/images/2026/12/ai-ready-data-is-a-six-story-building-banner.jpg)

Most of the AI-ready noise right now lives on floors 4 and 5: which ontology, which agent, where the instructions go. That's picking out furniture for a building with no ground floor.

## The ground floor: a solution and a team

Hand me a semantic model and say "let's make it AI-ready," and my first question is why you chose that model. What are you actually going to use it for? Deduplication and relationships can wait a floor.

Then: does the team that owns it have a strong data governance foundation, with real accountability? Who owns the model? Who are the data stewards who can tell you what the data means?

Until I know the purpose and the people, the model doesn't matter to me. Asking whether it's good before anyone can say why it was picked is the cart before the horse.

## Floor 1: data quality

Only then do I get to data quality. This is the work everyone already knows: deduplication, no missing values, relationships that make sense. James's first post has a practical list, so I won't re-teach it here.

It sits above the ground floor for a reason. You can't judge "clean enough" until you know what the data has to answer.

## Floor 2: definitions everyone agreed to

At one of the first companies I worked for as an FTE, I sat on calls where two departments could not agree on what a product was. Not the category, not the subcategory, not the hierarchy above them. We had two different definitions of a book.

Their product model is exactly the kind of model a company wants AI-ready today. I wouldn't touch it until those two departments agreed.

This floor is business definitions and metadata, and it's the part of James's series I like most: the business purpose of the data, who owns it, its limitations, how the entities relate to each other, and how the hierarchies are supposed to work. You can't get any of that without the stewards from the ground floor, and without knowing how the data will be used.

Here's my hot take, and I don't care if it's too extreme. If marketing says "make all our data AI-ready" and nobody in marketing has definitions they agree on, that program fails. The fix is people in a room agreeing on the words, and no tool does that part for you.

Most of what lives on this floor is what I've called [soft data](/2026/08/26/hard-data-soft-data/): the decisions and context behind your tables. Floor 2 is where it gets agreed and written down.

## Floor 3: can you distribute it, and can you trust it?

I originally called this floor governance and security. I got pushed on that, and fairly. Governance and security can mean almost anything, and a floor that can mean anything never gets finished.

The narrower version is the one I use now: **can we distribute this data, and can we trust it?** Distribute means the people and agents who need it can reach it, at the access level they should have, through a path you chose on purpose. Trust means the people reading the answers believe what landed in the tables.

If the one model you picked on the ground floor gets a yes on both, that's enough to keep building. For the full governance picture, I've written about [the pillars of data governance](/2026/08/31/four-pillars-of-data-governance-agents/).

## Floor 4: instructions, skills, and ontology

This is the floor getting most of the attention right now. Instructions, skills, ontology, and training all live here, and it's where I have to be honest: nobody knows exactly how this floor gets built yet. Not me, and as far as I can tell, not Microsoft or Anthropic either.

Conceptually, everyone agrees on what has to be described: the definitions, the hierarchies, how things relate. That conceptual model exists whether you write it down or not. The open question is where each piece goes.

Count the boxes in the Microsoft stack alone:

- **Prep data for AI** on the semantic model: the AI data schema, AI instructions, and verified answers.
- **Data agent instructions** on a Fabric data agent.
- **Fabric IQ**, with its ontology and now [semantic views](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-overview), which went into public preview at Ignite.
- **Skills**, wherever your agent happens to read them.

![Four separate containers across the top: a semantic model's table cards with a document, an agent node with its own document, a network graph of connected nodes, and a stack of skill cards. Below them, a speech bubble, an agent node, and a code window each connect by thin lines to only one or two of the containers. An empty dotted circle sits in the middle, and no line reaches it](/images/2026/12/ai-ready-data-is-a-six-story-building-boxes.jpg)

There's no shared brain that all of these tools read the same way. I've argued that [your team and your agents need the same brain](/2026/10/30/distributed-wisdom-for-fabric/). Right now your agents don't even share one with each other. That's where we are, and it's new enough that I won't call it a problem yet.

### Which sentence goes in which box

James's third post, [Prep data for AI vs. Fabric Data Agent Instructions](https://www.jamesserra.com/archive/2026/10/prep-data-for-ai-vs-fabric-data-agent-instructions-what-goes-where/), has the cleanest rule I've seen for two of those boxes. "Use the Sales semantic model for revenue questions" is a data agent instruction, because it picks a source. "When the user says Revenue, use the Net Sales Amount measure" goes in Prep data for AI, because it tells the query generator how to read that model.

The reason is mechanical. When a data agent queries a semantic model, it hands the question to a separate DAX generator, and [that generator reads Prep data for AI](https://learn.microsoft.com/en-us/fabric/data-science/semantic-model-best-practices) and the model's metadata. It never sees the data agent instructions. Put the revenue sentence in the agent, and the part that actually writes the DAX never reads it.

![A filled teal agent node with a document card attached sends a bold solid line to one of two semantic model cards and only a faint dotted line to the other, faded card. Inside the chosen model, its table cards feed a second document card, which connects to a code-bracket box and then to a bar chart. A dotted line from the agent's document stops at the edge of the model in an open circle and never reaches the code box](/images/2026/12/ai-ready-data-is-a-six-story-building-routing.jpg)

So you have to choose the action before you write the instruction. What is the consumer going to do? Ask a data agent? Ask Copilot? Do the kind of self-service analysis Anthropic described running on Claude? Pick the path, then write for the box that path reads.

### Where skills go

Skills are the part I'm still arguing about. My position has been that every targeted semantic model gets its own skill: how to query it, how to validate it against the source of truth, which datasets are canonical, what one department means by quota, which time window people actually look at. A targeted model is a project, and projects carry their own skills, the way a repo carries its skills folder no matter which agent opens it. Any tool connected to that model, whether it's a data agent, Copilot, or Claude Code, would read the same rules.

The strongest pushback I've heard is that I'm describing an ontology. On that view, a skill should be a general process that works across many models, like how to query or how to get from a concept down to the physical tables. The model-specific rules belong attached to the tables as business logic any agent can discover. Otherwise you end up with a skill library full of one-off edge cases.

I haven't fully landed on this one. What I'm sure of is that this floor needs both: something that teaches the agent how to work, and something that tells it what this business means. Which box holds which sentence is still being invented. Honestly, the answer might be a new concept that isn't called a skill at all.

## Floor 5: the agent people actually use

The top floor is the final delivery: the agent or tool your users actually consume. Nobody has landed it, me included. I've made my case that [a data agent works best as a sub-agent](/2026/09/23/a-data-agent-should-be-a-sub-agent/) that a bigger agent calls. That's still a bet, and I know it.

Here's the strange part of this building. The top floor is the one nobody has finished, and it's also the one you have to bet on before you write a single sentence on floor 4, because the consumption path picks the box. That bet belongs on the ground floor, next to the purpose. For the one solution you chose, decide which path its users will take, write for that path, and expect to rewrite some of it when the tools settle.

## Walk one model up the building

Here's how I'd run it this week, on one model:

1. **Write the purpose in one sentence.** Who uses it, for what, and through which tool.
2. **Name the owner and the stewards.** If you can't, stop. That's your finding.
3. **Run the quality pass for that purpose only.** Duplicates, missing values, relationships that make sense.
4. **Get the definitions agreed in a room.** Product, category, hierarchy, whatever your "book" is. Write down the version both sides signed.
5. **Ask the two questions.** Can we distribute it? Can we trust it?
6. **Then write instructions** into the box your chosen tool actually reads.

## Takeaways

- Nobody has a standard for AI-ready data, but there is an order, and it holds while the tools change.
- Ready only means something next to a purpose. With no solution in front of you, there's no finish line.
- The ground floor is a solution and a team. Data quality comes after.
- If two departments can't agree on what a product is, no AI program on that data will work.
- Floor 3 is two questions: can you distribute the data, and can you trust it?
- Instructions, skills, and ontology still have no single home. Pick the consumer's path first, then write into the box that path reads.

**Key takeaway:** this week, pick one model someone wants "AI-ready" and write one sentence: who will use it, for what, and through which tool. If nobody can finish that sentence, you've found your ground floor.

My prediction: within a year, some of the floor 4 boxes merge into each other. The teams that wrote their definitions down on floor 2 will move them in an afternoon. The teams that started on floor 4 will be starting over. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
