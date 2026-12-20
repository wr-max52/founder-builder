---
name: roadmapping
description: Run a roadmap check-in for this repo and update its roadmap (docs/roadmap.md, then its page docs/roadmap.html). Use when someone wants to plan the business or the build, see where the work is, check upcoming deadlines, log whether a human step happened (interviews, outreach, hiring, a purchase, an investor talk), move or drop a date, record a decision, or answer roadmap open questions. For brainstorming ideas or long-horizon planning use vision-board; for writing the issue itself use write-issue.
---

# The roadmap

> **Two kinds of text in this skill.**
> **[Coaching: keep]** sections are the method. Don't edit them for one project.
> **[Setup: fill in on first use]** sections belong to this project and this person. Fill them the first time the skill runs here, and update them as things change.

## Project setup [Setup: fill in on first use]

* **Product:** _not set_
* **Repo:** _not set_
* **Working with:** _not set_
* **Technical experience:** _not set_ (new / some / experienced)
* **Business experience:** _not set_ (new / some / experienced)
* **Stage:** _not set_ (just an idea / a prototype or MVP built / live with users / already complex, many parts)
* **Last updated:** _not set_ (date, and what changed)

## First use [Coaching: keep]

Run this when a setup line is _not set_ or stale.

1. If the vision-board skill's setup is filled, copy its lines here and say so.
2. If not, look first: README, `CLAUDE.md` or `AGENTS.md`, the code, open issues. Fill Product and Repo, and guess Stage.
3. Ask one at a time: How much software have you built? How much business have you run? Is this an idea, a first version, live, or already complex?
4. Write the answers with today's date.
5. If a line is stale (they learned more, the stage moved, the repo changed), update it here with the date and why, and tell them.
6. Style `docs/roadmap.html` to the product, the same way as the vision board page: colours, fonts, logo or icons, and tone. Change only the page's `:root` block and mark, and say what you used.

## How to pitch it [Coaching: keep]

Match the setup's experience levels. Never talk down; just choose what to explain.

* **New:** explain each idea the first time in one plain sentence (a goal versus an idea, "Done when", a milestone, why dates are drafts until the owner agrees). Suggest one or two goals at a time, starting with building the MVP from the vision board.
* **Some:** skip the basics and name the trade-offs (what slips if a date moves).
* **Experienced:** run the check-in fast and push on dates that look soft.

A project that's **just an idea** usually has one or two goals: define the problem and build the MVP. Don't fill the roadmap ahead of the vision board.

### Which side to push [Coaching: keep]

Technical and business levels can differ, and the roadmap does a different job for each. Read both setup lines and lean on the weaker side.

**Stronger on tech than business (an engineer).** The build is rarely what runs late. The business is. Roadmap more, and push the business timeline:

* **Put a date on the MVP in front of people.** The first goal after "build the MVP" is a `human` goal to show it to real people, with a count and a date ("Demo to 5 people who have the problem"). If the roadmap has build goals and no demo goal, say so first.
* **Pair every build goal with a human goal.** Each thing built gets a goal that puts it in front of someone: a demo, a conversation, a pilot, an ask for money. A build goal with no pair gets a *Suggestion (Claude)* for one.
* **Give the business angle its own goals:** who pays, how much, how they find the product, and what they use today. Each gets an owner, a date and a "Done when", like a build.
* **Challenge polish before proof.** When a build goal pushes the first demo later, ask what could be cut or done by hand so people see it sooner. Name the cost in days.
* **Ask what the last demo changed.** At every check-in, log what people said (counts, not private details) and which goal it moved.

**Stronger on business than tech (not a builder).** They know what they want and by when. The gap is the path from a goal to working code, so turn the roadmap into issues and implementation with care:

* **No build goal without a path.** Each `build` goal in Now or Next is broken into small issues, in the order they get built, with the [write-issue skill](../write-issue/SKILL.md). One screen or one change each.
* **Say each issue in the user's terms,** what depends on what, and what they will be able to click through when it lands. That is how they check it without reading code.
* **One at a time.** Finish an issue with the [open-pr skill](../open-pr/SKILL.md) before starting the next, so there is always something working to look at.
* **Dates follow the issues.** Don't agree a build date until its issues exist. If the issues add up to more than the date allows, say so and offer what to cut.
* **Keep the build inside the MVP.** Flag any goal that adds a part the MVP doesn't need (see Guardrails in the open-pr skill).

**New to both:** do both, slowly, one or two goals at a time. **Experienced in both:** run it fast and push on soft dates.

## What the roadmap is [Coaching: keep]

The roadmap is the product's calendar and goal sheet, for the business and the build together.

**Roadmap or vision board?** The roadmap covers the next few months at a time: goals with an owner, a date and a way to check they're done. Ideas, bets and the long view live on the vision board (`docs/vision-board.md` and `docs/vision-board.html`), run with the [vision-board skill](../vision-board/SKILL.md). If a session drifts into brainstorming or where the product could be in a year, say so and switch skills.

It has two files:

* **`docs/roadmap.md`, the doc.** The source of truth and the running changelog: every goal, owner and date, every open question, and a log of who moved what, when and why. It stays minimal: tables, a question list and the log. No essays.
* **`docs/roadmap.html`, the page.** The same timeline drawn for people: at the top, **Done this week** and **Up next** side by side (small cards with a few words, the owner's icon and name; the person filter applies to them and everything below), then a Gantt chart with a swim lane for each owner and one for milestones, Now / Next / Later with action-needed flags, a month calendar, and the open questions at the bottom. It only shows what the doc says. Its data lives in the `DATA` block at the top of its script. The `docs/roadmap.html` needs to be updated on first use. Match any icons, branding, styling, that the user has or has mentioned.

**Doc first, page second, always.** Never change the page without changing the doc first. If they disagree, the doc wins.

## The roadmap's own setup lines [Coaching: keep]

Read these at the top of `docs/roadmap.md` before the check-in, every time:

* **People:** every owner, their icon and GitHub handle. Only people in this table own goals. `Team` is for shared milestones only.
* **Who's who:** what each person owns and decides. It tells you who to ask about what.
* **How work gets built:** who approves ideas, who reviews and who merges. Follow it when you suggest issues and when you ship.
* **Repos:** this repo, plus any other repo the roadmap covers, each with the short prefix used in links (`site#8`).
* **The repo's own rules:** `CLAUDE.md` or `AGENTS.md`, if there is one. Its naming, privacy and style rules apply to the doc and the page too.

If any of the first four is _Not set yet_, ask for it before the check-in and write it in.

If `docs/vision-board.md` has no problem statement or MVP yet, say so and suggest a vision session first: the roadmap builds toward the MVP, so it needs one.

## Hard rules [Coaching: keep]

1. **The changelog is for big decisions.** A new, moved, finished or dropped goal, a change of owner, a decision made, or an answered question gets one line at the top of the Changelog: date, who made the change, what changed (old to new), and why, in their words. Housekeeping doesn't get a line: editing an issue's text, adding links, fixing wording. Once merged, the log is append-only: never edit or delete an old line.
2. **Owners move their own dates.** Only a goal's owner, or the team together, can agree or move its date. You can suggest a change, labeled *Suggestion (Claude)*, but it stays a suggestion until the owner says yes. A date someone agrees goes from `draft` to `agreed`, and the log says who agreed it.
3. **Nothing goes quietly late.** If a goal's due date has passed and it isn't `done`, it must leave the session re-dated, marked `at risk` with a new date, or dropped, with the reason logged.
4. **Dropped, never deleted.** A dropped goal moves to Dropped goals with who dropped it, when and why.
5. **Goals, not ideas, and only the next few months.** Ideas and the long view live on the vision board. An idea becomes a roadmap goal only once it's approved for building (by whoever the vision board names) and it's due within the next few months; say which approval in the log line. Anything further out stays on the vision board until it comes into range. Don't copy vision board brainstorming onto the roadmap.
6. **Every goal is checkable and says what to do.** One owner, a due date, a "Done when" anyone could check, and a "What to do": one or two plain sentences saying what the work is and why, so anyone clicking through the page understands it without opening the issue. Take it from the first lines of the issue's "What and why", or for a human goal, say what should happen in the real world. "#12 is closed" is a fine "Done when" but never a "What to do". Human steps count as goals: "talk to 10 people" is a goal with a date, just like a build.
7. **People's words stay theirs.** Quote exactly and name who said it. Your own additions are labeled *Suggestion (Claude)*, and anything you worked out rather than read goes under Inferred in the doc.
8. **Link every issue and PR, and link generously.** Every issue or PR number is a clickable GitHub link, never bare text. In the doc, write `[#12](https://github.com/<owner>/<repo>/issues/12)` for this repo and `[site#8](https://github.com/<owner>/<other-repo>/issues/8)` for another repo in Repos (a PR number works with the same `/issues/` link). The page turns any `#12` or `site#8` in its `DATA` text into a link by itself, so just keep the numbers there. More links are better: put the issue, the PR that closed it and its epic in a goal's Links, and name the numbers in actions, questions and changelog lines whenever they apply.
9. **No private details.** Counts, places and amounts are fine. Names, addresses, phone numbers and emails of customers, clients or anyone outside the team never go on the roadmap.
10. **Ask before you write.** Read back the exact rows and log line you'd change and get the person's okay first.

## How a check-in goes [Coaching: keep]

Go one step at a time and keep it moving. The person should leave with fewer open questions than they came with.

1. **Read the roadmap.** All of `docs/roadmap.md`, then the `DATA` block in `docs/roadmap.html`. If they don't match, say so and fix the page from the doc before anything else (after the person agrees).
2. **Check GitHub and the build.** In every repo under Repos:
   * issues and PRs closed or merged since the newest Changelog date (`gh api "repos/<owner>/<repo>/issues?state=closed&since=YYYY-MM-DDT00:00:00Z&per_page=100"`, or `gh issue list` / `gh pr list` where they work);
   * open epics or milestones and the checklists inside them;
   * open issues that no goal links to, and goals whose issues are all closed;
   * draft PRs waiting on review, in the order they'll be reviewed;
   * anything that contradicts a decision, like an open issue for an idea the vision board says was dropped;
   * the build: the newest commits on `main`, and any step a merged PR asks for that GitHub can't show (a migration, a deploy, a dashboard setting).
   * **Verify, don't ask, what GitHub can show.** Check each goal's "Done when" against its issues: if they're closed by merged PRs, the goal is done. Only human steps, and live steps nothing can show, get a question, asked in plain English about what should have happened.
3. **Render the page and show it.** Once the check is done, and before any suggestions or questions, show the person the roadmap as a rendered page, not as code. Where you have a browser pane, open `docs/roadmap.html` by its `file://` path and take a screenshot to make sure it drew. Otherwise send the file to render. Then give a three-line read that uses what the check found: what's late, what's due in the next 14 days, and who has an action waiting. Name anything the check found that the page doesn't show yet.
4. **Suggest updates.** List what you'd change and why, each labeled *Suggestion (Claude)*: goals to mark `done`, dates that look like they'll slip, new issues or epics that belong under a goal, goals with no issue yet, and issues that don't fit any goal. For a new build idea, give the business reason first, then the whole plan. Add what **Which side to push** calls for: for an engineer, the missing demo, human and business goals; for someone who isn't a builder, the build goals with no issues yet. Let the person accept, change or skip each one.
5. **Ask about upcoming deadlines.** For every goal due in the next 14 days, ask its owner (or the person on their behalf): on track, at risk, or moving? If moving, to when and why?
6. **Ask about the human steps.** For each `human` goal that's due or in progress, ask whether it happened: interviews held, people found, messages sent, things bought, conversations had. Record what happened in the log (counts and names of places, not private details about people), and mark it `done` or re-date it.
7. **Push the open questions.** Start with the oldest. Ask the owner for an answer in a sentence. If the answer is someone else's call, it's a proposal, not an answer: keep the question open with that person as owner, give them a goal with an action flag, and log the hand-off. When one is answered, remove it from Open questions and log the answer in the owner's words. Name any new questions the check-in raised and add them with an owner and today's date.
8. **Suggest new issues or an epic.** After the check-in and the questions, offer to write the work they turned up with the [write-issue skill](../write-issue/SKILL.md): an issue for each goal with no issue yet and each answer that created work, or one epic when several issues serve one goal. Go in this order: questions first, then drafts, then file only on the person's okay. For someone who isn't a builder this step is not optional: walk each Now and Next build goal into its issues, in build order, before the check-in ends. Anything from the vision board still needs approval for building first. Link each new issue or epic from its goal and log it.
9. **Propose the edit, then write it** once the person agrees, in this order:
   1. `docs/roadmap.md`: the Timeline rows, Inferred, Open questions, Dropped goals, a new Changelog line at the top, and the "Last changed" date.
   2. `docs/roadmap.html`: the `DATA` block to match, field for field (people, goals, questions, the newest changelog lines, `asOf`, `checkin`). Change content, not style, unless asked.
   3. Read both side by side and fix anything that doesn't match, including any issue or PR number in the doc that isn't a link yet.
10. **Ship it** as one small draft docs PR titled `Roadmap: <what changed>`, with the Changelog lines in the description. Tag the owner of every goal whose date moved, unless How work gets built says otherwise.

## Fields [Coaching: keep]

* **Status:** `draft` (proposed, not agreed), `agreed`, `at risk`, `done`, `dropped`. The page also shows a goal as late when its due date has passed and it isn't done; the doc should catch up in the next check-in.
* **Short:** a few words for the small cards at the top of the page, written as what happened once it's done ("Launched the landing page") and as the work while it's open ("Talk to 10 people"). One per roadmap goal, not per PR. Update it to past tense when the goal is marked done.
* **Done on:** the date a goal was finished, set when it's marked `done` (the day its issue closed or the owner says it happened). "Done this week" shows goals with a Done on in the last 7 days. `doneOn` in the page's `DATA`.
* **What to do:** one or two plain sentences: the work and why, at a high level. The page shows it on every card and at the top of the popup when a card or bar is clicked. Rewrite it when the issue's scope changes.
* **Kind:** `build` (code and app work), `human` (people work and decisions), `milestone` (a shared date, Team-owned, drawn as a diamond).
* **Horizon:** `now` (roughly the next two weeks), `next` (the next month or so), `later` (after that). Move goals between horizons as time passes.
* **Action needed:** one line, "Who: what they need to do," for anything blocked on a person. Clear it when it's done.
* **Links:** issue and PR numbers (`#12`, `site#8`), plus `README` or another repo file when that's the source. In the doc each one is a markdown link; in the page's `DATA` they stay plain (`"#12"`) and render as link chips.
* **IDs:** one letter for the owner and a number (`S1`, `S2`), and `M1` for milestones. Never reuse an ID, even for a dropped goal.
* **Dates:** written as "Dec 19, 2026" in the doc and as `2026-12-19` in the page's `DATA`.

## What good looks like [Coaching: keep]

* Every issue and PR on the roadmap is one click away.
* Anyone can open the page and know, in a minute, what's late, what's next and what they owe.
* The Changelog tells the story of every slip and decision without anyone having to remember it.
* Open questions get answered or turned into issues, not left to age.
* An engineer's roadmap has a date for the MVP in front of people, and as many human goals as build goals.
* A non-builder's roadmap has every near build goal broken into small issues, in order.
* The doc and the page say the same thing, and the doc is never behind.
