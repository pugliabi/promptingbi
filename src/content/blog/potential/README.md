# Potential

Planned posts and series that aren't drafted yet. This folder is **not** loaded by Astro, so nothing here can appear on the site.

Stage order: `angles/` or `backlog/` → **`potential/`** → `drafts/` → `published/YYYY-MM/`.

One file per planned post, named `YYYY-MM-DD-slug.md` from the proposed date. Each file carries the **real post front matter** (`title`, `date`, `permalink` matching the date, `description`, `draft: true`, and `series` with `id`, `title`, `part`, `partTitle` when it's a series part), so promoting it is just a move into `drafts/`. Below the front matter:

- **Outline**: the sections the post will walk
- **Hook**: the opening move, one or two sentences
- **Sources**: episode plus line or quote, attributed to a speaker (same vocative-voting rule as `angles/`; unattributed lines never go in Tommy's mouth)
- **Flagged**: co-host, unattributed, or confidential lines kept for context only
- **Suggested internal links**: live posts to link, by permalink
- **Image concepts (Step 6)**: banner plus 2 to 4 diagrams, per `writing-promptingbi-articles/references/image-style.md`
- **Open questions for Tommy**: anything to settle before drafting, including anything sensitive
- **Remaining skill steps**: Step 4 area questions through Step 10, plus the Notion row link

The angle mapping for each series (Step 3) lives in `angles/series-<id>-angles.md`.

To start writing: move the file to `drafts/` (rename if the date changed, and keep `permalink` in step with it), then replace the plan with the post. Client-call material stays anonymized here. Raw client transcripts never get committed to this public repo.

## Planned series

| Series | Parts | Dates |
|---|---|---|
| The Power BI Pro's AI Learning Path (`power-bi-pro-ai-learning-path`) | 3 | Dec 14, 16, 18, 2026 |
| AI Enablement (`ai-enablement`) | 6 (part 4, *Amnesty, Then Champions*, has no plan file here: published early as a standalone on Dec 11, 2026 at `/2026/12/11/amnesty-then-champions/` with `series` part 4 kept in its front matter. The series nav only renders once 2 or more parts are live, so it shows no nav today and picks up the nav automatically when Part 1 publishes) | Jan 4, 6, 8, 13, 15, 2027 (part 4 live Dec 11, 2026) |
