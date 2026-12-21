---
title: "Make Them Ask for It: Creating Demand for AI Assistants"
date: 2026-12-21T09:00:00Z
permalink: "2026/12/21/make-them-ask-for-it"
description: "Show teams the assistants you've already built, then make them pitch a case for their own. You want people asking for the next build."
featured: /images/2026/12/make-them-ask-for-it-banner.jpg
draft: false
tags:
  - adoption
  - ai-agents
  - agent-skills
  - data-culture
series:
  id: ai-enablement
  title: "AI Enablement"
  part: 3
  partTitle: "Make Them Ask for It"
# Editor-only (not rendered). Primary source is Tommy's own turns on a private Dec 10 client call
# (anonymized; raw transcript stays out of this repo), ep 538 L85 (stand-up pitches) and L179-181 (garage skills),
# plus his Dec 21 walk-the-areas answers (personal bookmarks, Power Apps 6-8 hours, Google 20% time, get in line).
source:
  episode: 538
  title: "Team vs. Individual skills"
  notion: "https://app.notion.com/p/368e74c69c188038b9b4d4a213b7d625"
  transcript: "transcripts/ep-538.txt"
---

The goal in my head is simple. I want people clamoring. I want a team to walk up and say, "Can you please build my assistant? What do I have to do?"

When that happens, the hardest part of AI enablement is done, and your job becomes choosing what to build.

In [the first post in this series](/2026/12/15/hand-out-assistants-not-chat/), I argued for handing teams assistants built on work they already do. [The last post](/2026/12/17/priority-goes-to-the-pain/) was about which pain points get built first. This one is about the people on the other side of that list, and how you get them asking.

Here's my position. **Build a few assistants that work, show them to the people who'd use them, and then make every team that wants one pitch a case for it.**

![A low demo stage on the left with three solid figures standing under soft spotlights. Dotted and flowing lines run right into a single intake document with a checkbox list, which connects to several small team clusters on the far right](/images/2026/12/make-them-ask-for-it-banner.jpg)

## Find out what people want

You can push a tool on people, or mandate it, and that doesn't mean they'll fall in line. That's normal behavioral economics. You have to make it desirable, and that starts with one question: what do people want?

I learned how to answer that back in my Power BI days (I'm still doing Power BI, for the record). We'd build the reports and hand them out, and then we noticed people were creating personal bookmarks. Those bookmarks were what they used all the time.

So we started going to them first and asking: what have you created for your team? Once we saw it, we knew what to do. We could build the measures for them up front, or build a report that did the same thing a lot quicker. That became the thing people asked for. They fell in line because we knew exactly what they wanted.

I would never have known any of that if we hadn't watched how they worked and quizzed them about it. The value shows up when you see how people use a tool and how they change the way they use it. That's where the aha moment comes from.

Assistants work the same way. The demo and the pitch are how you find out what a team wants before you build anything.

![Two panels split by a dotted line. On the left, a central node pushes arrows outward at people who face away from it. On the right, four people each send a dotted arrow inward toward one assistant node in the middle](/images/2026/12/make-them-ask-for-it-push-vs-pull.jpg)

## Build it, then promote it

The order matters. First you create the assistants, then you promote them. If you promote first, you're selling a promise, and people have heard plenty of AI promises this year.

So your first few assistants come off the ranked list: the biggest pain points, the ones that cleared the bar. Build two or three and run them on real work until you have the numbers: how many hours the job took before, and how many it takes now.

Two or three is enough. A demo with ten half-working assistants teaches people that AI half works.

## Show the work

Then you show them off. All of them, to the people who'd use them, along with ideas for what could be built next.

The demo that works is someone's real weekly job, the way they do it today, next to the way it runs with the assistant. People get excited when they recognize their own Tuesday afternoon in it.

Put the before and after hours on the screen right next to it. Those two numbers do more selling than any slide about what AI can do. And get the right people in the room: the folks who do the work, and the manager who'd sign off on changing how it gets done. The person doing the work sees the hours they get back. The manager sees a team that could take on more.

If the demo lands, someone asks the question you want: how do I get one?

## Make them pitch

After the demo, every team that wants an assistant submits a form. They have to give you a case study of why this assistant should exist.

The form starts with the question I ask in every discovery: walk me through your process.

On one Power Apps project, I asked a team to walk me through how they handled product management. It was a set of Excel files, with different rates for different countries and currencies, and everyone's hours went into them. The whole thing took 6 to 8 hours a week.

So right away we had something measurable to go after. We built an app to manage all of it, with fewer errors and less time going back to fix things, and it saved time every week. It was a better experience for the people doing the work, too.

Any time you introduce a new technology, you're going to disrupt someone's process. I think that's even more true with AI. The disruption can be a good one, and it's a lot more likely to be good when the team walked you through the process themselves.

Why make them write it up? Without a form, requests come in through hallway conversations and chat messages, and the loudest person wins. The form puts every request in the same shape, so the quiet team sitting on 300 hours of rework looks as big as it is.

The form does three other jobs. A team that won't fill out a one-page pitch probably wasn't going to use the assistant either. The pitch captures the before number, which you'll need later to prove the assistant worked. And it puts the team on the hook: they described the job, so they own what "done" looks like.

What goes on the form? Keep it to a page:

1. Walk me through the process today. Which job does this go into? It has to be something the team already does.
2. How many hours does it take each time, and how often does it run?
3. How many rounds of rework does it go through before it's right?
4. Who would use the assistant?
5. If it works, what will you be able to say? Write it the way leadership will hear it: this saved us X hours and Y dollars.

The pitch still has to clear the bar from the last post. A great story about a spell checker is still a spell checker.

![On the left, a small group of three people connected by a line to a document with a checkbox list. The line passes through a narrow gate into a queue of four circular nodes, the first one solid teal and the rest outlined](/images/2026/12/make-them-ask-for-it-pitch.jpg)

## Give the ideas somewhere to come from

Pitches need ideas, and people need time to come up with them. I'd put two habits in place.

First, make room at the weekly stand-up. Somebody says, "Hey, I built this skill, and it's going to help us with ticket vetting. I'd like to pitch it." Now it's a decision for the team and the manager: does everyone use it, and does it go on the pitch list? The idea came from the person closest to the work, and the team decided it out loud.

Second, give people garage hours. Three or four hours a week to experiment with skills and assistants, with no project attached. Google wrote a version of this into its [2004 IPO letter](https://abc.xyz/investor/founders-letters/2004-ipo-letter/): employees were encouraged to spend 20% of their time on what they thought would most benefit Google, and AdSense for content and Google News were both prototyped in that time.

We're still finding out what skills can do. Some of the best pitches you'll get will come out of somebody tinkering on a Thursday.

I'd go further. Right now, R&D time, garage time, and sandbox time are essential. Without them, none of this works.

Garage hours feed the list. Experiments turn into pitches, and the pitches that rank get built and supported. If you want the background on why shared skills matter once they leave the garage, I wrote about that in [Agentic Distributed Wisdom](/2026/09/30/distribute-the-wisdom/).

## When you have more demand than capacity

If this works, you'll have more pitches than you can build. That's the problem you want.

Rank every pitch the same way you ranked the original list. A team that doesn't make the cut gets in line, through the same governance and the same process as everyone else. They can submit again and prove their value, with more hours on the line or a cleaner before number. Tell them where they landed and what would move them up. A team that knows why it ranked seventh comes back with a better pitch. A team that only hears "not yet" stops asking.

The line is the goal. When teams that didn't make the list are clamoring to get on it, people want your assistants, and the hard part is done.

And watch who pitches hardest. The people who keep coming back with better cases are the ones who'll make your assistants work inside their teams. Turning them into champions is the next part of this series, and it's already up: [Amnesty, Then Champions](/2026/12/11/amnesty-then-champions/).

## How I'd start

1. Ask the people using what you've already handed out: what have you built or changed for your team?
2. Pick two or three assistants from your list that already work, and get their before and after hours.
3. Show them to the teams who'd use them, on work those teams recognize.
4. Hand out the pitch form at the end of the same session. It opens with "walk me through your process."
5. Give every team a stand-up slot for assistant and skill ideas, and 3 to 4 garage hours a week.
6. Rank every pitch against the list. Teams that miss get in line and hear where they landed.

## Takeaways

- Watch how people use and change what you've handed out, then build what they want.
- Build a few assistants that work before you promote anything.
- Demo real weekly jobs. People want an assistant when they recognize their own work in it.
- Make every team pitch a case that starts with "walk me through your process" and ends with what they'll be able to say if it works.
- Garage hours are essential right now. Give people time to experiment and a stand-up slot to pitch what they find.
- Teams that miss the list get in line. Tell them where they ranked and what would move them up.

**Key takeaway:** at your next demo, end with a one-page pitch form and see how many come back filled out.

My prediction: next year, the AI teams with a waiting list will have an easier budget conversation than the ones still running adoption campaigns. If you've had a team come to you asking for an assistant, I'd love to hear what got them there. Keep the conversation going with us on the Explicit Measures podcast, and subscribe at PromptingBI for more.

<!--
Meta description: Show teams the assistants you've already built, then make them pitch a case for their own. You want people asking for the next build.

Topic tags: Adoption, AI Agents, Agent Skills, Data Culture
-->
