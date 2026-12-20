---
name: write-issue
description: Write a GitHub issue for this repo from an approved idea or roadmap goal. Use when asked to write, file, draft, scope or split an issue, a feature, an epic or a milestone, or when a roadmap check-in turns up work with no issue. For building the issue into a PR, use open-pr. Checks open issues and recent PRs first, builds the request out of what the repo already has, asks follow-up questions to settle must-haves and could-haves, and keeps the expensive changes to a minimum.
---

# Writing an issue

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

## How to pitch it [Coaching: keep]

Match the setup's experience levels. Never talk down; just choose what to explain.

* **New:** say what an issue and a PR are the first time, ask the questions in terms of what the user sees, and explain any technical choice in one plain sentence. Keep issues small, one screen or one change each.
* **Some:** skip the basics and name the trade-offs between options.
* **Experienced:** be brief, name files and parts directly, and push back on scope.

Technical and business levels can differ, so lean on the weaker side:

* **Stronger on tech than business (an engineer):** ask who will see this and when. Every issue names the demo or conversation it makes possible. Put each choice the issue leaves to the builder under "Decisions for the builder", with the options, so it gets presented and not guessed.
* **Stronger on business than tech (not a builder):** walk the roadmap goal into issues in build order, one screen or one change each, and say what they can click through when each lands. Fill "Safety" in every issue, and keep the issue on the lowest rung of Expensive changes.

Check the issue serves the problem and the MVP on the vision board. Work that's past the MVP while the MVP isn't built yet gets said out loud before it's written.

## The idea [Coaching: keep]

Most of what anyone asks for is a new arrangement of parts that already exist. The job is to find those parts, ask what really matters, and write an issue a builder can finish in one sitting.

**The rule: build it smart.** Use what the repo already has when it fits. When it doesn't, build the simplest new thing that does the job, and shape it so the next issue can turn it into something else. Ten small, repeatable tasks beat one clever piece of new logic.

The flow is fixed: idea, approved for building, issue, then a draft PR that closes the issue, reviewed together. **No issue, no PR.** Ideas come from the [vision board](../vision-board/SKILL.md) only once they're approved; goals come from the [roadmap](../roadmapping/SKILL.md).

## The steps [Coaching: keep]

1. **Say back what they want** in one plain sentence, in the user's terms (what they see and do, not how it's coded).
2. **Read the repo's own rules first:** `README`, `CLAUDE.md` or `AGENTS.md`, and this skill's two repo sections below. Note anything this ask could break.
3. **Look at what's being built already** (next section). Every time.
4. **Find the parts** in **Where things live**. Open each file that fits and check it still does what the table says. Say what happens today ("Right now there is none", or "Half of this exists already").
5. **Sort every piece of the request:**
   * **data or config only:** a setting, a content file, a label, a reused view. Best case.
   * **small change to an existing part:** a new mode, field, block or call on something that's there.
   * **new part:** fine when nothing fits. Build it in the pattern of its neighbours and name the second thing it could become.
   * **can't change:** it needs something in **What can not change**. Leave it out, say why in one line, and offer the nearest thing the parts can do.
6. **Ask follow-up questions** (see Questions) before drafting, even when the request looks complete.
7. **Draft the issue** in the format below and show it.
8. **Create it** once they okay it, with labels. If it's big, make it an epic with a few issues that each work on their own.

You only write the issue. Do not start building it. When someone asks for the build, hand off to the open-pr skill.

## Look at what's being built already [Coaching: keep]

Read the open issues and the last few weeks of PRs. Issues say what's planned; merged PRs say what landed and how. Where gh's GraphQL commands are blocked, use REST:

```bash
gh api "repos/<owner>/<repo>/issues?state=open&per_page=50" --jq '.[] | "#\(.number) \(.title)"'
gh api "repos/<owner>/<repo>/pulls?state=all&per_page=30" --jq '.[] | "#\(.number) [\(.state)] \(.title)"'
gh api -X GET search/issues -f q='repo:<owner>/<repo> <keyword>' --jq '.items[] | "#\(.number) \(.title)"'
```

Use what you find:

* **Same thing already open:** add to it or split from it (`Part of #N`, `Follows #N`); never open a twin.
* **A neighbour landed recently:** read its PR body. Its files and its checks are the pattern.
* **Something in flight overlaps:** say "Built on #N, merge that first", or mark the new issue `blocked` on it.

## The three questions every issue answers [Coaching: keep]

Write the answers into "Built from" and "What this leaves behind".

1. **Potential.** What else could this become later?
2. **Future builders.** What does it leave behind: a reusable part, a config shape, a pattern to copy?
3. **Efficiency.** Which existing files do the work, and what's the one new thing? Fewer new files and less new logic is better.

"Nothing reusable" is allowed for a small fix, but say so.

## Questions [Coaching: keep]

Ask until you know which tier every piece belongs in. One or two rounds of up to four questions is normal. Ask in plain words, about what the user experiences, with the recommended option first and marked "(Recommended)", usually the one that reuses something.

* **Must have:** it fails without it. Goes in "Done looks like".
* **Should have:** expected, and small enough to build in the same PR. Goes in "Should have". Builders do these unless something gets in the way, and say so in the PR if they skip one.
* **Could have:** wanted, but ships without it. Goes in "Could have", built only if it comes cheap.
* **Nice to have:** a someday idea. Goes in "Not in this issue", with where it would belong.

If a should-have needs an expensive change of its own, it's a could-have.

## Expensive changes: as few as possible [Coaching: keep]

Some changes cost far more than others: a database table, a new service or dependency, a new rendered asset, a new screen nobody can reuse. Stop at the first rung that works and write which one you chose into the issue.

1. **Data or config only.**
2. **Reuse and vary:** an existing part with a new setting, colour, mode or variant.
3. **Simple new code** in the pattern of its neighbours.
4. **One expensive change:** only when 1 to 3 can't do it. Name exactly what it is, how the app keeps working before it lands (a migration that hasn't run, an asset not made yet), and ask first.

## Where things live [Setup: fill in on first use]

_Fill this in on the first write-issue session in this repo, then keep it current. Each row is "what you get for free" and where to start reading. Check paths before citing them; things move._

| Part | What it gives you | Start here |
| --- | --- | --- |
| _Not filled in yet._ | | |

## What can not change [Setup: fill in on first use]

_Fill this in for your repo: the load-bearing choices an issue never asks to replace, fork or work around (one database, one way to call it, one design system, the framework and its version, data protection rules). Give the reason or where it's written down._

1. _Not filled in yet._

## Issue format [Coaching: keep]

Plain English, short sentences, the user's view first, button names in bold. Match the best issues already in the repo once there are some.

**Every issue comes down to what the person wanted.** The body opens with their words: a quote from the chat, or a one-sentence paraphrase marked as a paraphrase. A builder reads that line, then checks the rest against it.

```markdown
<Title: Area: what the user sees, in a few words>

> "<their words>"   (Name, or: paraphrased from the chat)

Part of #N. / Follows #N. / Built on #N.   (when it has one)

# What and why
Two or three sentences: what the user gets and why it matters.
What happens today ("Right now there is none").

# Done looks like
* **Bold lead-in:** one thing the user can see or do.
* **Test:** a concrete scenario and what should happen.
* **Failing test (bugs only):** the one key test that fails today because of the bug. The fix is done when it passes.

# Should have
* Expected, small, same PR.

# Could have
* Wanted, ships without it.

# Built from
The parts and files it rides on, and the rung from Expensive changes.

# What this leaves behind
One line: what the next issue can reuse.

# Decisions for the builder
* Only when a choice is left open: the options, the trade-off, and which one you'd pick. The builder presents these before building.

# Safety
* Only when the issue touches sign-in, permissions, payments, people's data, secrets or anything live: what must stay protected, and how to check it.

# Not in this issue
* Nice-to-haves and deferred pieces, and where they belong.

# Still open
* Only questions the person chose to leave for later.
```

Rules: every behaviour is something checkable. Nothing slips in between tiers. Link related issues by number. Screenshots or a mockup for anything visual.

**Labels:** one type (`enhancement`, `bug`, `documentation`) and one size (`size: S` one focused PR, `size: M` one solid PR). Anything bigger becomes an epic with issues instead of a bigger label.

**Epics:** an issue titled `Epic: <goal>` with its own quoted ask, a "What and why", and a checklist of its issues (`- [ ] #N`). Each issue says `Part of #<epic>`.

## Bugs [Coaching: keep]

Find or write the one key failing test before building the fix, and put it in the issue and the PR. Run it to confirm it fails, then fix until it passes. If the repo has no test setup yet, either add the smallest one that can test the logic, or write the exact repro steps as the failing check ("Open Settings, tap X: it shows Y instead of Z").

# Writing the PR [Coaching: keep]

When someone asks for the build, use the [open-pr skill](../open-pr/SKILL.md). It covers the branch, the failing test for bugs, the checks, the PR format and what happens after review.
