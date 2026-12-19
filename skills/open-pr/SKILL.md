---
name: open-pr
description: Build an approved GitHub issue and open the pull request that closes it, and teach the person what a reviewable PR looks like as you go. Use when asked to build, fix, implement, open, write, draft or update a PR in this repo. The issue comes first, from the write-issue skill.
---

# Opening a PR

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

## How to run and check it [Setup: fill in on first use]

_Fill this from the README, `CLAUDE.md` or `AGENTS.md` and the repo's scripts. Keep it to commands and one line each._

* **Run it locally:** _not set_ (the commands, and how to sign in with a demo account if there is one)
* **Tests:** _not set_ (the command, and any tests already failing on `main`)
* **Other checks:** _not set_ (type check, lint, build; and any errors already on `main`)
* **Checks that need extra setup:** _not set_ (browser tests, a device, a service; what they need)

## The repo's rules for a diff [Setup: fill in on first use]

_Fill this from the repo's own rules: what must never land in a PR here._

* _not set_ (for example: fake data only because the repo is public; no secrets or `.env`; no real database touched; who runs migrations)

## First use [Coaching: keep]

Run this when a setup line is _not set_ or stale.

1. If the vision-board skill's setup is filled, copy its lines here and say so.
2. If not, look first: README, `CLAUDE.md` or `AGENTS.md`, the code, open issues. Fill Product and Repo, and guess Stage.
3. Ask one at a time: How much software have you built? How much business have you run? Is this an idea, a first version, live, or already complex?
4. Fill **How to run and check it** and **The repo's rules for a diff** from the repo. Ask only what the repo doesn't say.
5. Write the answers with today's date.
6. If a line is stale (they learned more, the stage moved, the repo changed), update it here with the date and why, and tell them.

## How to pitch it [Coaching: keep]

A PR is where people learn to show their work: what changed, how they know it works, and what they didn't check. This skill has two jobs: open a PR that's quick to review, and leave the person understanding each part of it. Match the setup's experience levels.

* **New:** explain each step in a sentence before you do it ("I'm running the tests first so the PR can say exactly what passed"). Explain a term the first time ("a draft PR, one that's visible but marked not ready to merge"). After the PR is open, add two or three lines: what a reviewer will look at first, and one thing to do themselves next time.
* **Some:** skip the basics and name the trade-offs.
* **Experienced:** be brief and just do it.

For everyone:

* **They read the PR body before it goes up.** Show it and ask whether it matches what they built. They are the author.
* **Honest beats polished.** "Not run" and "known issue" are normal, useful lines. Naming a gap is a strength in a PR, not a weakness.

## The rule [Coaching: keep]

One issue per PR. **No issue, no PR:** if there's none, stop and use the write-issue skill first. Anything found along the way goes in a new issue, not this PR.

## Before opening [Coaching: keep]

1. **Read the issue and its comments.** Its "Done looks like" is the PR's checklist. Note the should and could haves, and anything in "Not in this issue". Read the issues and PRs it links to.
2. **Check nothing has moved.** Open the files under "Built from" and make sure they still look the way the issue says. If `main` changed something it depends on, say so before building.
3. **Branch** off the latest `main`: `feature/...` or `fix/...`, one issue per branch. If the issue says "Built on #N", branch off that PR's branch and say so. If the work is sitting on `main`, move it to a branch first.
4. **Bugs: failing test first.** Find or write the one key test that reproduces the bug, and run it to confirm it fails. Then fix until it passes. The test ships in the PR. With no test setup, the exact repro steps are the failing check.
5. **Build** the must haves, then the should haves. A could have only if it's cheap. Follow the code around you.
6. **Run it and look at it** as **How to run and check it** says. Walk every line of "Done looks like".
7. **Run the checks** and write down the counts. If something fails, check whether it also fails on a clean `main`, and say which is which. Ask before installing anything a check needs; if it wasn't run, list it under "Not run".
8. **Check the diff against The repo's rules for a diff.**
9. **Take screenshots** of anything visual, with demo data, in light and dark mode if the change has colour.
10. **Database changes get their own line.** Say what changed, which migration does it, and who must run it. If nothing changed, say that in one line: reviewers always want to know.

## PR format [Coaching: keep]

Open it as a **draft**. Whoever **How work gets built** in `docs/roadmap.md` names reviews and merges. The author doesn't merge their own PR.

**Every PR comes down to what the asker wanted.** The body opens with their words, quoted or paraphrased from the issue and marked so.

```markdown
<Title: Area: what changed, in the user's terms>

> "<the asker's words>"   (Name, or: paraphrased from #N)

Closes #N.   (and "Built on #M. Merge that first." when it is)

## What changed
* **Bold lead-in:** one change the user can see, and the part it rides on.
* Should haves: each one done, or why it was skipped. Could haves: which came along.
* If a line of "Done looks like" isn't in this PR, say so here.

## What's real and what's demo
Only when something is a placeholder, canned or local-only. A short table works well.

## Data
* Database: no changes. / Adds <column> to <table>; migration: <name>; <who> needs to run it.
* Where new data is stored and who can see it.

## Screenshots
Before and after, for anything visual. Demo data only.

## Checked
* <tests>: N of M pass. Failures that also fail on `main`: <names>.
* <other checks>: no new errors (N before, N after).
* Clicked through locally as <demo account>: <what you tried>.
* Bugs: the failing test by name, failing before the fix and passing after.
* Not run: the rest, by name.

## Known issues
What you know is rough or missing, so the reviewer doesn't have to find it.

## Leaves behind
One line: what the next builder can reuse.
```

Never claim a check you didn't run.

## After it's open [Coaching: keep]

* Give the PR link and say what happens next: a reviewer looks, comments arrive on the PR, and each comment is either a fix in this PR or a new issue.
* When review comments come in, sort them together: small fixes go in this PR; new ideas or bigger changes become issues with the write-issue skill and a `Follows #N` line.
* Don't mark the PR ready for review, and don't merge it, unless the person asks and whoever merges has said so.
