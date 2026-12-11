---
title: "Amnesty, Then Champions: Your Shadow AI Users Are Your Enablement Network"
date: 2026-12-11T09:00:00Z
permalink: "2026/12/11/amnesty-then-champions"
description: "The people quietly paying for their own AI tools are your best champion candidates. Run an amnesty, then give the best of them a real job."
featured: /images/2026/12/amnesty-then-champions-banner.jpg
draft: true
tags:
  - adoption
  - governance
  - ai-agents
  - agent-skills
  - data-culture
  - business-intelligence
# Editor-only: EMP episode that inspired the post (not rendered on site)
source:
  episode: 582
  title: "What is Shadow AI?"
  notion: "https://app.notion.com/p/406e74c69c1880728dfaea83d4a3ca59"
  transcript: "transcripts/ep-582.txt"
---

You're a director of BI. You find out one person on your team has been building Power BI reports with an agent for a month. Nobody approved it. They're paying for it themselves. Are you mad or happy?

I asked my friend [Mike Carlo](https://www.linkedin.com/in/michaelcarlo/) that question about Desktop Bridge this summer, and his answer has stuck with me. It depends, he said. If they're on a personal subscription with no enterprise agreement behind it, that's a security hole and it gets shut down. But if the tool is safe, his next line was: "All right, great. Teach me what you know. What did you learn?"

That second sentence is the most useful AI enablement strategy I've heard this year.

![On the left, four solid figures each working alone at a laptop, linked only by faint dotted lines. Flowing lines carry them right to a circle of five figures at laptops seated around a shared bookshelf of documents and a small rising bar chart](/images/2026/12/amnesty-then-champions-banner.jpg)

Here's my position. **The people already using AI without permission are the best champion candidates you have.** They found the value on their own time and their own dime. The enablement move is an amnesty first, then a champion role for the best of them, with a place to publish what they know and a plan for the day they leave.

## Saying no has a cost too

The easiest sentence in IT is "if it's not secure, we can't do it, hold tight." I understand why people say it. Personal subscriptions mean your data is going to someone else's server, and there have already been breaches on AI platforms.

But most people won't hold tight. They know what Claude or ChatGPT can do, the approved tool doesn't do it, and their friends at other companies are allowed to use it. So they buy a $20 subscription and keep going. Refusal has a hidden cost, and you pay it in frustrated employees and in work that happens where you can't see it.

Mike is blunter than I am about this. His view is that people are only shadow IT because nobody gave them the tools they needed. If you discover someone expensing their own Claude seat, reprimanding them is the wrong move. It tells you the planning was wrong. Better they use it in a way central IT can see than on a personal account you know nothing about.

We have been here before. 10 years ago, Power BI was shadow IT at a lot of organizations. Anyone could build a report and it wasn't on the approved list. We couldn't stop it, so we built managed self-service around it instead. Least path of resistance is the reason self-service looks the way it does today. If you've been in BI for a while, you've already brought shadow work back under governance once. I think that makes BI people the most prepared group in the building for what's coming with AI. The overlap is bigger than people think.

## Run the amnesty

An amnesty is a promise: tell us what you've been doing, and you won't get in trouble for it. You'll get a better version of it.

Order matters here. Security comes first, because Mike's "shut it down" case is real. If someone's sending company data into a consumer account with no data retention protection, that stops today. Then you move them onto an approved, enterprise-backed tool. Do both in the same conversation, so what they hear is "here's the safe version."

Then ask the questions. What did you build? What does it do every week? What did you learn that the rest of us don't know yet? And the one nobody asks: if you left tomorrow, what would break?

That last question is the one that keeps me up. A personal subscription works great right up until someone asks, "How did we get here?" Years ago I worked with a great guy who left very suddenly. His report lived on the service, but nobody could download it, because he'd done some XMLA work on it. Someone on the team had to rebuild every bookmark, step by step. Now picture the AI version: prompts and skills sitting in one person's personal account. Who owns those? If Kevin or Susan leaves and the marketing pamphlets stop showing up, you'll find out.

So the amnesty has one deliverable. **Everything they built gets written down and moved somewhere the team can reach it.** This is the slice of the intake page I'd run in that first conversation:

```markdown
# Shadow AI amnesty: intake

Nobody is in trouble. We're here to make what you built safe and shareable.

## Security first (stop here until these are answered)
- Which tool, and is it a personal or company account?
- Has company data gone into a tool without zero data retention?
- If yes: move to the approved tool today. Then continue.

## What you built
- What does it do, and how often do you run it?
- What does it read? (files, models, exports, mailboxes)
- Who uses the output besides you?

## What only you know
- The instructions, prompts, or skills it runs on. Paste them.
- What did you learn that the rest of the team doesn't know?
- If you left tomorrow, what would stop working?
```

The full version, with the follow-up and the champion invitation, is in the prompts library.

![Three people on the left each holding up a document page. Dotted lines carry the pages right through a shield-shaped checkpoint and into one shared folder standing next to a bookshelf](/images/2026/12/amnesty-then-champions-intake.jpg)

## Pick champions by hunger

Some of the people who come through the amnesty will have built one clever thing. A few will have rebuilt how they work. Those few are your champions.

Mike's take on rolling out something like Desktop Bridge is the right filter. Is it ready to hand to everyone in the organization? Probably not. There's a learning curve. So he goes looking for the people who are sharp and have a hunger to learn it, and starts there. The shadow AI users have already passed that test. Nobody made them do it.

This is also a chance to grow people. When a new way of working shows up, I ask myself who I trust and who deserves an opportunity to grow. Then I say it out loud: "You've been a rock star with this, so I want you to lead it." Or I put it to the whole team: who wants to step up? That's the reward side. The accountability side is that their work now has to hold up for other people too.

The strongest signal I know: other people already quietly depend on their prototype.

## Give champions a real job

A champion with a title and no job turns into the person everyone pings for help, and burns out by spring. Give them work that scales.

Mike made this point about Power BI a couple of years ago, and it holds for AI: a center of excellence shouldn't turn into a ticket queue. Equip a champion in each department, and the questions that would have gone to central BI go to them first. The same pattern works for AI. The champion in finance answers the finance questions.

The second job is publishing. Mike named the gap well: we don't have a good distribution method for getting skills into people's hands. That's where champions are worth the most. Every skill, instruction page, or prompt they've proven goes into the shared library, with an owner and a review. I wrote about how that library works in [Agentic Distributed Wisdom](/2026/09/30/distribute-the-wisdom/), and [governing skills the way we governed theme files](/2026/07/23/agent-skills-are-the-new-theme-files/). If you need to start small, give them one place to post what they used. A SharePoint page is fine to start. Just not someone's personal account.

The third job is feeding your AI center of excellence. I think every organization ends up with one, shaped like the Power BI CoE: AI champions, shared prompts and skills, training, and an overwatch so individuals and the company don't drift apart. The patterns worth sharing come from champions. If you're worried the CoE gets bigger without getting better, I wrote about that in [AI Made Your Center of Excellence Bigger. Did It Get Better?](/2026/08/24/ai-coe-better-not-bigger/)

![One solid figure at the center of a hub, connected by flowing lines to five small groups of people around it. A document flows from the central figure right into a full bookshelf](/images/2026/12/amnesty-then-champions-hub.jpg)

## Don't build a new single point of failure

There's a trap in all of this. You take the one person who's great at AI, call them a champion, and now everything runs through them. That's the XMLA report problem with a nicer title.

The fix is the same as the amnesty: their work lives in the library, where anyone can read it. If your champion moved away tomorrow, the skills they published should still run and someone else should be able to read them.

And when a champion's prototype starts becoming something a whole team depends on, it needs a path. That's what [AI P2P](/2026/12/09/creating-agents-prototype-to-product/) is for: demo, prototype, pilot, product, with a gate at each stage. A shadow AI tool that survives the amnesty is usually a prototype. Treat it like one.

## The playbook

Start to finish, I'd run it like this:

1. **Announce the amnesty.** Tell people plainly: if you're using AI tools on your own, come tell us. Nobody is in trouble.
2. **Fix security in the first conversation.** Personal accounts move to an approved tool the same day.
3. **Run the intake.** What they built, what it reads, and what would break if they left.
4. **Move the work.** Prompts, skills, and instructions go into the shared library with an owner.
5. **Pick champions by hunger.** The people whose work others already depend on. Ask them to lead.
6. **Give them three jobs.** First stop for department questions, publishing to the library, and feeding the AI CoE.
7. **Put prototypes on the track.** Anything a team will depend on goes through demo, prototype, pilot, product.

When champions start bringing in new skills and MCP servers, put each one through [the intake test I run before anything touches client work](/2026/09/09/you-dont-have-an-ai-strategy/). And if the shadow AI user is a leader building their own apps, that's a different conversation, which I covered in [There's No Flat Ground With Leadership Right Now](/2026/11/16/no-flat-ground/).

## Takeaways

- People using AI without permission found the value on their own. They're your best champion candidates.
- Saying "hold tight" has a cost. It's paid in frustration and in work that happens where you can't see it.
- Run an amnesty: security first, then ask what they built and what would break if they left.
- Pick champions by hunger and by whose work others already depend on.
- Give champions three jobs: first stop for their department, publishing to the shared library, feeding the AI CoE.
- Get their knowledge into the library so your champion doesn't become the next single point of failure.

**Key takeaway:** this week, ask your team one question: "Who's using an AI tool we didn't give you?" Promise nobody's in trouble. The first person to raise their hand is your first champion interview.

My prediction: a year from now, the organizations with the strongest AI adoption will be the ones that turned their rule-breakers into teachers. If you're running an amnesty of your own, I'd love to hear how it goes. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
