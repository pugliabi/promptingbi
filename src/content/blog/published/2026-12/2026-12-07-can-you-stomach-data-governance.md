---
title: "Can You Stomach Data Governance?"
date: 2026-12-07T09:00:00Z
permalink: "2026/12/07/can-you-stomach-data-governance"
description: "Security is the easy 15% of data governance. The budget, the direction, and owning ownership are what most organizations can't digest."
featured: /images/2026/12/can-you-stomach-data-governance-banner.jpg
draft: false
tags:
  - governance
  - data-culture
  - adoption
  - microsoft-fabric
  - power-bi
  - business-intelligence
source:
  episode: 577
  title: "Can you Stomach Data Governance?"
  notion: "https://app.notion.com/p/3d5e74c69c1880e399abcc4f42d77ab6"
  transcript: "transcripts/ep-577.txt"
---

When a new client finds out I do data governance, the reply is almost always the same. "Oh, great. We need that." Then they hand me the security list. This team shouldn't see that report. These people need row-level security. Lock down this workspace.

I'll take the list. It's a real list. Then I tell them what a program needs to work: a commitment from every team that touches the data, time from leadership, a budget, and an effort that doesn't end. The reaction to that part is the same everywhere too. *Whoa. There's this much work? There's a budget? I thought this was a security thing. Nobody said I'd have to sit in a committee meeting.*

Here's my diagnosis. Most organizations are lactose intolerant when it comes to data governance. They can swallow the security part. The rest comes right back up, and in my experience it's for three reasons: a **lack of budget**, a **lack of direction**, and a **lack of owning ownership**. All three are people problems. People decide whether a governance program works, and the technology is the easy part.

![A large pie on the left with one small slice holding a padlock pulled away from the rest, while the remaining slices hold groups of people, a calendar, a document, and a coin stack, all connected by dotted lines to a rising bar chart on the right](/images/2026/12/can-you-stomach-data-governance-banner.jpg)

## Security is the slice everyone orders

Everyone says they need data governance, or that they already have it. Ask what it is and who's involved, and the room gets quiet. What they're picturing is access control. In the programs I've seen work, security and access are maybe 15 percent of the effort. It's the one slice people think is the whole pie.

This is the definition I use with clients:

> Data governance is the enablement and empowerment of people connecting to and using their data, through roles, responsibilities, and initiatives.

Security lives inside that, along with access and change management. So does everything people actually want from their data, like apps that give them a different way to consume it, or a request process that gets someone from "I need a report" to the answer without weeks of back and forth. The work for those might happen far from the governance meeting. Governance sets the goals and owns the initiatives.

That's also why it never finishes. The initiatives keep changing. Somebody decides what matters and somebody carries it out, and then someone has to say whether it worked. That goes for big projects and daily operations alike, from the engineer loading the data to the person reading the report.

So when someone tells me "we finished Power BI" or "we finished our Fabric rollout," I don't buy it. Without governance in place, and without leadership and the teams treating it as a priority, that rollout is on the doomed path. I made the full case against "governance means security" in [Should an AI Agent Sit on Your Data Governance Committee?](/2026/07/16/should-an-ai-agent-sit-on-your-data-governance-committee/) The rest of the program is where stomachs turn.

## Lack of budget, and I mean an invoice

When I say budget, I mean an invoice. A written page that says this program needs this many hours from these teams this quarter, plus this much money for the initiatives the organization said were important. A leader nodding and saying "sure, we'll put some money into it" doesn't count.

The invoice has two kinds of line items.

The first is time. Five hours a week from a team that wouldn't otherwise be doing this, for stewardship, training, and building out the center of excellence. Five hours of leadership in a room to hash out decisions. That time comes from somewhere. Pretend it doesn't and governance becomes the thing people do on a free afternoon (nobody has one).

The second is dollars, actual scratch. If one of your initiatives is a full view of every member across your systems, you're going to need some R&D and probably better tracking technology. That costs money, and it belongs on the same page as the hours.

The first draft can be this simple:

| Line item | From | Amount |
| --- | --- | --- |
| Stewardship, training, center of excellence | Each team in the program | 5 hours a week |
| Working decisions out in a room | Leadership | 5 hours |
| Member tracking across systems | R&D and tooling | Dollar estimate |

Fill in your own numbers, and make sure every line names who's giving something up.

![An invoice document in the center with ruled line items, fed from the left by a clock icon and a stack of coins, and connected on the right by dotted lines to three initiative cards with check marks](/images/2026/12/can-you-stomach-data-governance-invoice.jpg)

I have never seen a governance program work without a budget like this in place. Without one, initiatives get started, a couple get off the ground, sort of, and then they go nowhere.

And the part people don't love: writing the invoice is on whoever wants governance. If that's you, you draft it and you bring it to leadership. If they won't accept it, you've learned something about whether this program is going to happen. In the [four pillars post](/2026/08/31/four-pillars-of-data-governance-agents/) I called a yes with no resources attached permission to fail quietly. The invoice is how you turn the yes into a number somebody signed.

## Lack of direction

The second thing organizations can't digest is not knowing where any of this is going. "We want data governance" is a wish. What's the long-term goal? Who's involved? And why would anyone still want to show up three months from now?

I've watched governance committees meet and do nothing until one week nobody comes. A committee with no direction falls apart. The only question is when.

Direction has to cover two horizons at once. Short term might be the security fixes everyone already asked for. Twelve months out might be a full picture of each customer, the whole customer journey. Those need to point the same way, so the fixes you make this quarter are steps toward the thing you want next year. Then people can commit, because they can see what they're committing to.

![Several figures on the left each with an arrow pointing a different way, and on the right a row of figures walking one dotted path past a near milestone flag and a far milestone flag to a customer profile card](/images/2026/12/can-you-stomach-data-governance-direction.jpg)

It's the only time I'm glad I have a sociology degree. Nobody works on governance 40 hours a week. Everyone involved has a day job. You still have to get a group of people moving in the same direction and keep them responsible for their piece, so the right reports get to the right people. That part is all psychology and sociology.

"We just want better trust in our reports" is lip service. Everybody wants that. Direction means saying how you'll get there and who's committed to the work. Without it, the program just stops one day.

## Lack of owning ownership

The third one I call a lack of owning ownership, and it shows up in two layers.

The first layer is definitions. I have a client (you know who you are) with seven definitions of the same field. They've had them for years. They still can't decide which one is right. That's smoke and fire at the same time.

Ownership covers how a thing is defined and how it gets entered. BI can't be responsible for bad data coming in. When someone upstream changes a part or a color and every report downstream breaks or starts looking different, somebody owns that change. "Oops, I made a change, sorry everyone, we'll do better next time" is not an acceptable answer. That's the excuse my kids give me, and I don't even accept it from them. (I covered the input owner, and the standoff when nobody has one, in [Write the Contract Before You Hire the Watchdog](/2026/09/02/write-the-contract-before-you-hire-the-watchdog/).)

The second layer is initiatives, and it's the one people miss. For every goal the program sets, who owns it? I split it in two: a committee lead who owns seeing it through with the budget attached, and the person executing. Say the initiative is "we want Fabric apps." That can't sit on a developer's plate with nobody above them accountable for it. If it never ships, someone answers for that. If it does ship, someone deserves the credit, so reward them.

![Two lanes. In the top lane, one table column card fans out into many thin competing lines that merge back into a single line ending at one person wearing a badge. In the bottom lane, a dotted path runs from an initiative card past two figures, one leading and one holding a wrench, to a check mark](/images/2026/12/can-you-stomach-data-governance-ownership.jpg)

Both layers need a name next to them, and the person behind that name has to accept it.

## Start with one room

You can't eat the whole pie in one sitting. It's too much to digest. So here's the life hack I use.

Get leadership, or a representative from each department, into one room. Workshop two questions: where are your team's pain points with data, and what are your team's goals? Then look for the pattern everyone shares. It's usually something like "none of us get data in a form we can use" or "nobody agrees what a product rollup is."

That shared pain is your direction. Everyone in the room said it out loud, and each of them heard that the others have the same problem.

Now you can talk budget, because there's something they all said they want. "If we want this, and everyone here said we do, it's going to take time and resources. Here's the invoice." Then names: a lead and an executor for each initiative, and an owner for every definition the work touches.

![Department representatives around a conference table on the left, each with a sticky note above them, with dotted lines converging into one shared note that flows into an invoice document and then out to three ID badges on the right](/images/2026/12/can-you-stomach-data-governance-one-room.jpg)

The order matters:

1. **Direction first.** The room, the shared pain point, and a short-term fix that points at a 12-month goal.
2. **Then the invoice.** Hours by team for the quarter, plus dollars for the initiatives. Whoever wants governance writes it.
3. **Then the owners.** A committee lead and an executor per initiative, one owner per definition, and no more "next time we'll do better."

Bring the invoice before the room agrees on a direction and there's nothing on it anyone asked for. Name owners before the invoice is signed and you get that developer holding "we want Fabric apps" alone.

## Takeaways

- Security and access are about 15 percent of a working governance program. Start from a definition that covers people, roles, and initiatives.
- Budget means an invoice: hours by team for the quarter, plus dollars for the initiatives. Whoever wants governance writes it.
- Direction connects this quarter's fixes to a 12-month goal. Without it, committees meet until nobody shows up.
- Owning ownership has two layers: one owner per definition, and a lead plus an executor for every initiative.
- Start with one room. The pain point everyone shares is your direction, and it's what gets the invoice signed.

**Key takeaway:** this week, get one representative from every department on the same calendar invite. Ask for pain points and goals, and write down the one problem everyone shares. That's the first line of your direction and the reason your invoice exists.

My prediction: AI is going to start a lot of governance conversations next year, because nobody wants an agent picking one of seven definitions at random. The programs that survive will be the ones that got an invoice signed in their first quarter. If you're fighting this at your own organization, keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.
