# Founder Builder

Four skills that take a product from an idea to a pull request, in order:

1. **[vision-board](skills/vision-board/SKILL.md)**: always first. Define the problem, then the MVP, then think out loud about where the product could go. No dates, no tickets.
2. **[roadmapping](skills/roadmapping/SKILL.md)**: the next few months. Goals with an owner, a date and a way to check they're done, plus a log of every change.
3. **[write-issue](skills/write-issue/SKILL.md)**: turn one approved goal into a GitHub issue a builder can finish in one sitting.
4. **[open-pr](skills/open-pr/SKILL.md)**: build the issue and open the draft PR that closes it, with what was checked and what wasn't.

## Start with the problem

Every project starts on the vision board, and the board starts with the defining problem the product is trying to solve. That's hard, so the skill asks leading questions. Sometimes there's only a cool idea, and the problem has to be found behind it. Sometimes there's already an MVP or a prototype, and it has to be taken apart to see what it solves. This gives direction, not scope, and the problem statement is allowed to change.

Then the board defines the MVP, in one or two sentences:

> "The smallest least capable version of the idea that still solves the problem. If we want a race car, the MVP could be a bike, or skateboard."

Only then the rest of the board, the roadmap and the issues.

> "The vision board is for ideation and long horizon venture style planning while the roadmap is for the next few months at a time."

Each stage hands off to the next only when something is decided:

```
vision board  --approved for building-->  roadmap  --goal with no issue-->  write-issue  -->  open-pr
   (ideas)                                 (goals)                          (issue)       (draft PR, review)
```

The vision board and the roadmap each have two files: a markdown **doc** that is the source of truth, and an HTML **page** that draws the same thing for people. **Doc first, page second, always.** The page only shows what the doc says.

## What's in the folder

| Path | What it is |
| --- | --- |
| `skills/vision-board/SKILL.md` | Runs a vision session and edits the board. |
| `skills/roadmapping/SKILL.md` | Runs a roadmap check-in and edits the roadmap. |
| `skills/write-issue/SKILL.md` | Writes the issue. Its parts table and what-can't-change list are filled on first use. |
| `skills/open-pr/SKILL.md` | Builds the issue and opens the draft PR. Its run-and-check commands and diff rules are filled on first use. |
| `templates/docs/vision-board.md` | The blank board: the problem and the MVP first, then the rest. |
| `templates/docs/vision-board.html` | The board's page. Content lives in its `BOARD` block. |
| `templates/docs/roadmap.md` | The blank roadmap. |
| `templates/docs/roadmap.html` | The roadmap's page: Done this week, Up next, Gantt, Now / Next / Later, calendar, open questions. Content lives in its `DATA` block. |

## Two kinds of text

Every skill marks its sections:

* **[Coaching: keep]** is the method. It's the same in every repo; don't edit it for one project.
* **[Setup: fill in on first use]** belongs to this project and this person. The agent fills it the first time it runs the skill here.

On first use the agent looks at the repo, then asks the person, one question at a time, about their **technical experience**, their **business experience**, and **how far along the project is** (just an idea, a prototype or MVP built, live with users, or already complex). It pitches everything after that to those answers. The two levels pull different ways. For an **engineer**, the roadmap pushes the business timeline (the MVP in front of people, demos, who pays), and implementation adds validation: double checks, and every ambiguous decision presented before it's built. For someone who **isn't a builder**, the roadmap is walked carefully into small issues in build order, and implementation adds guardrails: safe defaults, and for production work a check on security, architecture creep and complexity past the issue. When a line goes stale (the person has learned more, the project or repo has moved on), it updates the line in the skill and says so. The skills share these lines: whichever runs first asks, and the others copy.

## Drop it into a repo

1. Copy the skills: `skills/*` into the repo's `.claude/skills/`.
2. Copy the docs: `templates/docs/*` into the repo's `docs/`.
3. Replace the three placeholders in the four doc files: `{{Product}}` (the product's name), `{{owner/repo}}` (its GitHub repo) and `{{date}}` (today, written "Dec 19, 2026" in the docs and `2026-12-19` in the pages).
4. Fill the setup lines at the top of each doc:
   * vision board: **Who approves building**;
   * roadmap: **People** (one row per owner, with an icon and GitHub handle), **Who's who**, **How work gets built** and **Repos**. Add each person to the page's `DATA.people` too.
5. Leave the **[Setup: fill in on first use]** sections as they are. The first session of each skill fills them with you, including write-issue's **Where things live** and **What can not change**, and open-pr's **How to run and check it** and **The repo's rules for a diff**.
6. Leave the pages neutral. On first use the vision-board and roadmapping skills style each page to the product (its colours, fonts, logo or icons, and tone) by changing only the `:root` block at the top of its `<style>` and the mark in its top bar.

Then start with a vision session ("let's do the vision board"). It opens with the setup questions, then the problem. The board can also be seeded from existing material (a deck, a doc, notes): the skill says where it came from, marks anything not quoted word for word, and still confirms the problem first.

## Rules every stage shares

* **People's words stay theirs.** Quote exactly and name who said it. Claude's own ideas are labeled *Suggestion (Claude)*.
* **Ask before you write.** Every edit is read back and okayed first.
* **Dropped, never deleted.** Dropped ideas and goals move to their own section with who, when and why.
* **Nothing skips a stage.** No issue or code from the vision board until it's approved for building. No PR without an issue.
* **The repo's own rules win.** If `CLAUDE.md` or `AGENTS.md` sets naming, privacy or style rules, the docs and pages follow them.
