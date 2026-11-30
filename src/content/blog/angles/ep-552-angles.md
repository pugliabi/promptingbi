# Ep 552 angles — Power BI Desktop Bridge

Ore file. Draft later from `transcripts/ep-552.txt`. Do not treat this as the article.

- Episode: 552
- Title: Power BI Desktop Bridge
- Air date: 2026-08-06 (Notion). Restream file is dated Jul 22. Ep 556 later calls this "the Bridge episode (~Aug 6)" and treats that one as the recipe, not the tour.
- Notion: https://app.notion.com/p/397e74c69c1880aeb52cc294b5766c17
- Transcript: `transcripts/ep-552.txt`
- Source: restream master `ep.552 - --ep.552---power-bi-tips-Jul-22-2026-restream.m4a`, Whisper turbo. No speaker labels. Attribute only where a turn addresses one host by name.
- Shorter taping. 34:17. They recorded other items first. August 20 user group is Fabric Task Flow Studio. Skip the promo.
- Preview, Sarah Rodriguez's post, community blog. Local server so an external tool can talk to a running Desktop. CLI. Reload from disk, report state, unsaved changes, screenshots.

**Mike-only. Do not put in Tommy's mouth.**

- XMLA talks to the model. Bridge is the report-side access point. PBIP edits are invisible to Desktop until reload. FabCon Atlanta: modeling MCP is now how he builds models, and the room asked how to get an agent onto the report. PBIP was the clunky answer. Bridge starts to close that.
- Report state and unsaved edits. His mental model: until save, the PBIP files are stale. He would not run the CLI by hand. Every use he has seen is through an agent. Customers handing out Claude or GitHub Copilot licenses and then asking how the agent reaches a model or a report.
- First pass gets you 75 or 80 percent. Skills (measure folders, naming) close more of it. The rest is a long tail of one button, one color, a drop shadow. After a few of those, stop and have the agent write the refinement into a skill. He agrees skills matter and then explains why.
- Screenshots are expensive. He uses them sparingly and would rather describe the page. Skills are lighter than images. Double-edged sword is his phrase.
- Who it is for, his answer: not consumers. Everyday report builders, eventually. Not ready to hand to the whole org while it is in preview. Medium learning curve. Go find the sharp people. The missing piece is a lightweight way to point a pile of skills at a report. Harnesses are getting simpler (Codex, Claude Code, the GitHub Copilot app, the Replit / Rayfin aside).
- Rogue user, his half: a personal Claude subscription with no zero-retention policy is a security hole, shut it down, and shutting it down is another episode. If the company already allows agents, the experiment is fine and he wants to be taught. Paginated Report Builder needs a bridge. Nobody wants to learn that language. That request is his.

**Already claimed. Do not write these again.**

- [Same Prompt, Two Reports](/2026/10/02/same-prompt-two-reports/) is the 556 recipe: same prompt, two reports, three report skills in order, kickoff from an instruction page. It already says a sentence is not a session. Tommy's "don't use Bridge without skills, nothing I have published was built without them" is the seed of that post. Do not write the seed again.
- [You Don't Have an AI Strategy](/2026/09/09/you-dont-have-an-ai-strategy/) used Bridge as eyes: reload and screenshot, authors nothing.
- [Design the Report From the Meeting You Already Had](/2026/08/19/design-the-report-from-the-meeting-you-already-had/) is where the spec comes from.
- [The Agent Builds the App Faster](/2026/11/04/the-agent-builds-the-app-faster/) already took managed self-service sprawl for Fabric Apps. This episode's version is who may build a Power BI report. Different artifact. Do not import the app argument.
- Skill posts already exist: a SKILL.md is not wisdom, skills as theme files, skills giving a pro room to think. The ink-to-text skill can be a line. It cannot be the post.

## Mined Tommy material

- **Definition, his, in one breath.** Bridge is how an agent works inside Desktop. Chatting at ChatGPT about a report is over for him. Local server, external scripts, the CLI. He then points at the MCP comparison and lets Mike take the mechanics.
- **The pre-bridge break.** His harness told him to close Desktop before it would touch the report definition. He could not see the change. A save landed first, and the agent rewrote the report TMDL. Modeling MCP was already fine. The page was the hole. Whisper heard "PDF" and "RBI." He means PBIP and Power BI.
- **Skills or don't bother.** Right off the bat: do not use Bridge without skills, and he extends that to MCP. Start with Microsoft's Fabric skills, report planning and report authoring. It will run without them. He would not publish the result. "Nothing I've done without skills has been something that I would be proud of building myself." Spent by the October 2 post. Usable only as a callback.
- **He sets the agenda and refuses the how-to.** Two questions. What harness makes this worth using, and who is it for. "My favorite conversations with you are the water cooler side." The manifest, the terminal, and npm install are the on-ramp he uses to ask whether Mike would ever run it himself. He would not have this conversation as a command list.
- **2018 counterfactual. This is the fresh claim.** If Bridge had shipped in 2018, he would not have cared. Screenshots and a refresh from a terminal are not a feature a developer was waiting on. "This was built for agents. They didn't build this for developers. This was built because agents exist." Mike agrees and goes back to skills. The sentence is Tommy's.
- **Jensen, his illustration, Mike's setup.** Companies are buying Claude seats. Tommy brings Jensen Huang (Whisper: Jensing Hung): a $500,000 developer who is not using the tokens would make him furious. Use what you were given. Do not build a post on the quote. It is there to say a license without a workflow is the failure.
- **Skills are a recipe, not a shortcut.** He does not want "skill" to mean "I skipped the instructions." Ink-to-text ratio, from the Tufte episode (Whisper: Tufty). Without the skill, the agent and the author negotiate every label. He and Mike trade skills "like Pokemon." Hot take, aimed at hiring: a Power BI candidate who has no idea what a skill is starts at a negative. "It's not going to be in your favor."
- **Why Bridge if MCP already exists.** Screenshot, report state, iteration. A harness on the PBIP files cannot see the rendered page. He answers Mike's token worry with the Claude Chrome extension: every state change is a screenshot, because that is the only way the agent sees what he sees. Buy-something-on-Amazon is the demo. He keeps Chrome installed for that extension. The loop he wants is live. "You're close. Let's do a quick iteration." Not: close Desktop, edit files, reopen, and have the human check. The eyes half of this is already published. The "complete the circle" line can stay in a draft only as a pointer to that post.
- **Dashboard in a Day is gone.** His audience question, before Mike answers. Bridge, in an enterprise or a managed-self-service shop, removes the barrier that used to keep a novice out of report building. "Dashboard in a day is basically gone." The jury is out on whether he wants that, unless the organization already has skills people are required to use. He asks Mike whether the user is an MVP, a developer, an everyday author, or a beginner. He does not answer it himself until the close.
- **His close.** If the company has an AI program and one person is already on Bridge, the ask is "share with us what you're doing" so it can be rolled into the process. He shares Mike's worry about where the prompt data goes. He will not call Bridge a separate product. "Is it a game changer? I think it's part of MCPs. I would put it under that umbrella." Win, not a new platform.

## Recommendation

**Dashboard in a Day is gone. That is not a rollout.** Title direction: "They Didn't Build Desktop Bridge for Developers" or "Dashboard in a Day Is Gone." Plot: the 2018 test, in his words. A CLI that reloads Desktop and takes a screenshot was not a tool he would have adopted before agents. Then the people decision he actually came to ask. A novice can now produce a report, and he will not treat that as permission. The gate is an organizational skill set, the same way he already treats MCP. A candidate who has never heard of a skill is a mark against them. If one person is already doing it inside a company that allows agents, the move is to have them show the work and fold it in. One sentence pointing at the October 2 post for how a session should start. Do not reteach reload, screenshots, or the three skills.

Second, and it should lose: **skills are recipes.** Ink-to-text and the Pokemon trade are good color inside the rollout post. They are a weak standalone next to the skill posts already up.

## Other angles

### Close Desktop, then you still cannot see it

**Thesis:** Before Bridge, the harness's report loop was close the file, edit PBIP, and hope the save order did not undo the edit.
**Plot:** the anecdote in the opening of a Bridge post. The October 2 post already assumed the tool works. Do not write the bug as the article.

### A license is not a workflow

**Thesis:** Handing out Claude seats and then asking how the agent reaches a report is the same failure as a developer who will not spend the tokens.
**Plot:** Mike owns the customer story. Tommy owns the Jensen line. A section, at most.

### Paginated Report Builder needs a bridge

**Thesis:** none of Tommy's. Mike wants an agent on Report Builder because nobody wants to learn the language.
**Plot:** his request. Leave it.
