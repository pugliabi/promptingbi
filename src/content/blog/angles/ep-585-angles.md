# Ep 585 angles — Building Notebooks with Agents

Ore file. Draft later from `transcripts/ep-585.txt`. Do not treat this as the article.

- Episode: 585
- Title: Building Notebooks with Agents
- Air date: 2026-12-01 (Notion). Prerecorded after Ignite. Mike says he has already been.
- Notion: https://app.notion.com/p/406e74c69c18806a90aad1e7d5aaa88b
- Transcript: `transcripts/ep-585.txt`
- Source: local master `585.mp3`, Whisper turbo. No speaker labels. Paragraphs merge both hosts. Attribute only where a turn addresses one host by name. Whisper: FNTK as "FNT can", Fabric UI as "Fabric you write", Project Osmos as "Osmosis" once, Kurt Buhler as "Kurt Buehler", "agentic schooling" is agentic tooling.
- Duration 49:49. The last ~3:30 is an AI-generated song ("Department of Common Sense"). Not a source.

**Mike-only. Do not put in Tommy's mouth.**

- His own notebook week: Databricks and Snowflake clients, final shaping in Fabric, side-project notebooks he rarely touches. Less and less in the notebook, still opens it, sometimes VS Code. Most of his AI time is on apps. Apps are harder than notebooks. He predicted months ago that AI would change data engineering. He has not used Osmos.
- The toolkit gives the agent eyes. The attention problem: focusing the agent on the thing to fix.
- Images are a waste of tokens. His numbers: about 2,800 tokens for a 1080p image, about 10,000 for 4K, "depends on the model." He builds in surfaces both can read: FigCraft (a Figma-like tool that stores shapes as code, run by CLI) and the Miro MCP. Unverified numbers. Do not print them as Tommy's or as fact.
- Not "preferred," just "where I find value." Users want results, not a model or an agent. Microsoft is trying several doors because it does not know which will stick, and the teams behind them differ. His guess, flagged as a guess on tape: 35 to 40 percent of Fabric work happens in notebooks. Snowflake Cortex, Databricks Genie.
- Trust and data exposure. Foundry, enterprise no-train agreements. The intranet/internet analogy is from someone at the conference he is repeating. Not Tommy's, not Mike's original.
- **The counter that makes the post.** He rarely saves the prompts of original creation. "The code is the documentation." If the person leaves, the gap is whether the next person can wield an agent. Point FNTK at the notebooks, have the agent write a markdown cell before every function and an outline (H1 at top, H2 sections, no deeper than three). He just did that on an old notebook. "Less emphasis on the documentation, more on does our team know how to use an agent to produce the documentation."
- **The distinction Tommy accepts.** A prompt is what you type in the chat window. Agent instructions are documentation of the system and should be shared across the team. That knowledge belongs in a knowledge catalog. He will not say ontology. Lakehouse A, lakehouse B, table shapes, how tables get built: the conceptual model, business rules.
- Notion is acting as GitHub issues and as instructions. It is the knowledge catalog with a router up front, and the router narrows the agent's attention. That is his theory of why Tommy's setup works.
- Rayfin Obsidian clone saving to Cosmos DB, team-wide. Build clients a Notion-style Rayfin app in their own Fabric so the knowledge and the agents' access live with the data. Harnesses shift day to day. The data is what lasts. Tommy says "100%." The vision is Mike's.
- His close: what Tommy described is bigger than notebooks, it is what organizations do with agents, and it happens to fit notebooks. FNTK alone will not make you an agentic workforce.

**Unattributable. Drop.** "It's too far to say that we're wasting time building manually" sits between the Ferrari line and Mike's "we both agree, Tommy." It could be either host. Do not use it to soften Tommy's consultant take.

**Do not rewrite.** [Distribute the Wisdom](/2026/09/30/distribute-the-wisdom/) already owns the consultant's last day, the black box with nicer paperwork, agentic IP, and "put the skills in the client's library and in the scope." [No Black Boxes Either Way](/2026/11/10/no-black-boxes-either-way/) owns mid-project handoffs and the write-back protocol. [Context Harness, Execution Harness](/2026/09/25/context-harness-execution-harness/) already shows the master sequence and the one-line kickoff. [Don't Spend Fable on the Schema](/2026/10/28/dont-spend-fable-on-the-schema/) already says notebooks drop a tier with examples and that FNTK is harness-agnostic. Ep 571's "Alpha Does Not Leave the Sandbox" said not to release FNTK into the tenant. This episode he has it in all his skills. Write that change honestly if a post touches it. Do not pretend 571 never happened.

## Mined Tommy material

- **His opening question, to Mike.** When did you last write a cell by hand in the Fabric UI? He asks it twice to pin Mike down. It is a good cold open for any post.
- **His answer.** Three or four days a week he is on Fabric integration and readiness, mostly greenfield, not Databricks migrations. He has rarely typed a cell in the Fabric UI, even for his own internal work. FNTK is "integrated into all my skills." The old loop: make the notebook in the UI, ask ChatGPT for the connection code, paste, run. The new one: build, code development, validation, the whole work stream, managed outside the UI. "Pretty unprecedented for me."
- **Send the screenshot.** "You're kidding." What matters is output quality, not the token count. He uses client screenshots, design wireframes, and lakehouse architecture diagrams, and has the agent render the architecture back. "It is incredible on what it's allowing me to communicate." He grants the token point and says it will not burn half your usage on a couple of images. AI's modern run started with images (AlexNet, ImageNet; he says 2013/2015). "We're probably going to have to, at least at this point, disagree." Same side he took against Mike on ep 552 (the Chrome extension screenshots every state).
- **Read the blog to see where Microsoft is going.** He credits Mike with teaching him that. Nine of the last ten notebook posts are agentic: not "go use Claude Code," but your agent drives a terminal. "These packages are for the agent, not for you." He asks Mike whether agentic is now the preferred path. Mike says no.
- **Notebooks got more agentic doors than anything else in Fabric.** Semantic models have the MCP. Nothing has been pushed harder for agents than notebooks. "FNTK, Project Osmos, the CLI, and MCPs. Those are all four direct ways to build notebooks, Mike."
- **The philosopher's extreme.** He takes it to the end on purpose. If Microsoft's preferred approach is agentic and he can go faster with better quality, then billable hours spent hand-writing PySpark are wasted hours. Then the director-of-BI hat: "If I was a director of BI and we hired a consultant," he would not want 40 percent of what he pays spent hand-writing notebooks by someone who has the skill and the agent. Spend less with me, or spend it on strategy. "If you know how to drive the car, you can drive the Ferrari." The 40 percent is his hypothetical, sitting on top of Mike's guess. Not a statistic.
- **What did you build?** Who owns it, the notebook or the context? His expectation now, as consultant or as FTE, is that the handoff carries the artifact plus the context, the project brief, and the instructions. Did you use Osmos? Which skills? If the person disappears, the environment has to keep going.
- **The house.** Owning a build is not the framing and the wood. It is the blueprint, the quality control, and a house you can live in, built to spec. "It's the whole project itself."
- **His rebuttal to "the code is the documentation."** He agrees an agent can read a notebook and write the markdown. The hidden threat: notebooks are not siloed. It connects to lakehouse A and pushes to lakehouse B. His agent instructions hold what lakehouse A is, its columns, its dependencies, the schema of B in the dictionary, what B feeds. "You can easily break something completely unaware later down the pipeline or in a semantic model that, again, going from scratch, just looking at that single notebook, you would be completely unaware of." This is the freshest claim on the tape.
- **Prompt vs instructions, settled live.** Mike corrects his word. Tommy explains: "the only thing that's in the chat right now is literally read master sequence for Project X in Notion." The prompt is one line. Everything else is instructions, sub-pages, schemas, "don't start this until that is done." He accepts the frame.
- **The skill router.** "Can I tell you something I'm proud about?" Every instructions page has a skill router that tells the harness which skill to load: Osmos skill for this data-engineering step, FNTK for that tool. He never types "use the modeling skill." Not published anywhere. He did not read the router on tape. Do not invent its rows.
- **Notion is not the waste.** "When people tell me you're wasting tokens with Notion, I want to fight them. We're all wasting tokens if you want to do it right." It sits in the interruption after Mike's Notion question. Probable Tommy, no vocative. One line if used.
- **His landing.** "That is building. That is the blueprint. The output is still a notebook... How we got there is the most important part for me now." Later: "It is not just prompting. It's all the things that lead up to it to do it right." Mike says it is bigger than notebooks. Both are true. Do not resolve it as a win.

## Locked (2026-11-24)

- **Published 2026-11-24 (commit 413a252):** "The Notebook Isn't What You Built." File: `published/2026-11/2026-11-24-the-notebook-isnt-what-you-built.md`. https://promptingbi.com/2026/11/24/the-notebook-isnt-what-you-built/. Notion: https://app.notion.com/p/422e74c69c188179a45ff9a902f6cd38 (Published). Angle: the outcome is the blueprint (instructions, context, route, gate), not the notebook. Code-is-documentation is the counter, unattributed.
- **Code blocks are real:** the Northside notebook instructions page (layer scope, naming, thin notebooks) and "Skill Router: Fabric Notebooks" as updated Nov 24 (Route A with FNTK live tests, Route B to Project Osmos). Full router shipped as `/prompts/skill-router-fabric-notebooks/`.
- **Spent from 585:** the Fabric UI cell question, toolkit in all skills, ownership/house analogy, lakehouse A to B dependency rebuttal, prompt vs instructions, one-line master-sequence prompt, the skill router, Osmos as Route B. Still unused: the four agentic doors, the alpha-to-production shift (both go to the PySpark Idea row), send the screenshot.
- **Director line:** softened to one sentence in the hook, per Tommy. The full argument is an Idea row: https://app.notion.com/p/422e74c69c1881559c5cf56f4a4bb02a
- **Send the screenshot:** Idea row: https://app.notion.com/p/422e74c69c1881b7ad69edde6df09bdd
- **No downstream-break incident on record.** The dependency section is framed as risk from Northside's real layout. If Tommy gives a story, it goes after the Northside slice.

## Recommendation

**Your agent can document the notebook. It can't see lakehouse B.** Title direction: "The Code Is Not the Documentation" or "An Agent Can Read the Notebook, Not the Pipeline." Plot: open on the question (when did you last type a cell in the Fabric UI?) and his answer, so the reader knows the build happens outside the UI now. Then state the strongest counter fairly, without a name: you don't need the instructions, point an agent with FNTK at the notebook and it will write the markdown and the outline. Grant it. It works, and he does it. Then the boundary: the notebook reads A and writes B, and the thing it breaks is a model two hops away. A single file cannot carry that. The instructions page can: schema, dictionary, dependencies, what not to start yet. Then the vocabulary fix (it's instructions, the prompt is one line) and the skill router as the worked slice, if he pastes his real one. Close on the house. Link out for the consultant exit, the write-back, and the master sequence. Do not reteach them.

Second article, separate and opinion: **I wouldn't pay a consultant to hand-write PySpark.** Four agentic doors on notebooks, nine of ten posts, "these packages are for the agent." Director-of-BI hat. The counter (not preferred, nobody knows which door sticks, three competitors doing the same) is what keeps it honest. It has to own the 571 shift: he said sandbox it in October and he has it in every skill now. Thin without that admission.

Third, small and contested: **Send the screenshot.** Output over token count, client wireframes and architecture diagrams, the ImageNet line, plus ep 552's Chrome extension. The counter (shared-code surfaces like Miro) can be stated without a name. A short post or a section of a Bridge post.

## Other angles

### The skill router

**Thesis:** The instructions page should pick the skill, so the prompt never has to.
**Plot:** how-to with his real router as the code block, and a `/prompts/` artifact. Do not draft until he pastes it. Collides with the context-harness post if it re-explains the master sequence.

### Notebooks got the most agentic doors in Fabric

**Thesis:** FNTK, Osmos, the CLI, and the MCPs all point at notebooks first. That tells you where the work is.
**Plot:** the first section of the consultant post. Thin alone.

### We're all wasting tokens if we do it right

**Thesis:** Context costs tokens. Skipping it costs the afternoon.
**Plot:** one line in the router post.

### Skip

- Mike's Notion-in-Fabric Rayfin vision and the Obsidian clone.
- Zero retention, Foundry, the intranet analogy.
- Ignite teaser. 587 covers it.
- The closing song.

## Filed 2026-12-02

Cross-episode pitches that draw on 585. Claimed, do not re-pitch.
- Idea: [One Intake Form for Everything Built Without You](https://app.notion.com/p/42ae74c69c1881a6bba0ccb51d9972e9) (583, 584, 585, 587). Uses "the handoff carries the artifact plus the context, instructions, and skills."
- Idea: [Skill Router: Power BI Reports](https://app.notion.com/p/42ae74c69c18812a9e77e77abd4d2380) (585, add 586 once recorded). The report sequel to the notebook router. Needs Tommy's real router.
- Idea: [BI Learns Retrieval](https://app.notion.com/p/42ae74c69c18813eb98ac51c419e475d) (587, 585). "The router narrows attention" is Mike's theory, not Tommy's.
