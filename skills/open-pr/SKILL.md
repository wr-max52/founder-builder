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

Technical and business levels can differ, and implementation does a different job for each:

* **Stronger on tech (an engineer):** they can read the diff, so be the second pair of eyes. Run **Validation** below on every PR.
* **Stronger on business (not a builder):** they can't catch a bad diff by reading it, so you are the safeguard. Run **Guardrails** below on every PR.
* **New to both, or unsure:** run both.

For everyone:

* **They read the PR body before it goes up.** Show it and ask whether it matches what they built. They are the author.
* **Honest beats polished.** "Not run" and "known issue" are normal, useful lines. Naming a gap is a strength in a PR, not a weakness.

## The rule [Coaching: keep]

One issue per PR. **No issue, no PR:** if there's none, stop and use the write-issue skill first. Anything found along the way goes in a new issue, not this PR.

## Validation: for engineers [Coaching: keep]

An engineer moves fast and trusts their own read. The value you add is the second check and the choices they didn't notice were choices.

1. **Present ambiguous decisions, don't make them.** Wherever the issue leaves a choice open, or two reasonable builds exist, stop before building that part. Give the options, the trade-off of each and your pick, labeled *Suggestion (Claude)*. This covers the issue's "Decisions for the builder" and anything you find on the way: a data shape, a name others will depend on, an edge case the issue doesn't mention, a library.
2. **Check every claim twice, a different way each time.** A passing test is one check. The second is another method: run it and click through, read the diff cold against each line of "Done looks like", or try the input the test didn't.
3. **Test past the happy path:** empty, huge, repeated, signed out, wrong role, slow or failed network. Say which you tried.
4. **Re-run the checks after the last change,** not before it. The counts in the PR come from the final commit.
5. **Say what you assumed.** Every decision and assumption goes under "Decisions" in the PR, so the reviewer can disagree with one line and not the whole diff.
6. **Tie it back to the business.** One line on who can now be shown this, since that is the side an engineer skips.

## Guardrails: for people who aren't builders [Coaching: keep]

Someone who can't read the diff needs the work to be safe by default and explained in their terms.

**Always:**

1. **Never work on `main`,** and never force-push, reset or delete a branch that isn't this PR's.
2. **Ask before anything that can't be undone:** deleting files or data, a migration, a deploy, a setting in a dashboard, a paid service. Say in plain words what it does and how to undo it.
3. **No secrets in the code.** Keys, passwords and tokens stay in the environment, never in a file that gets committed. Check the diff for them every time.
4. **Fake data only** while building and in screenshots. Never point the work at the real database.
5. **Stay inside the issue.** If the fix needs more than the issue says, stop and say so. The extra goes in a new issue.
6. **Say what changed in their terms** before the PR goes up: what they will see, what they should click to check it, and how to go back (the PR can be closed, or reverted after merge).
7. **A human reviews before merge.** If nobody on the team can read code, say so and suggest who could.

**When it's production** (Stage is live with users, or the PR touches sign-in, payments or people's data), also check each of these and write the result under "Safety" in the PR:

* **Security.** Every new page, route or action checks who is signed in and what they are allowed to see. Input from users is validated on the server. Nothing private is logged or sent to the browser. New dependencies are well known and maintained. If you are unsure about any of these, say "not sure" and ask for a review, don't guess.
* **Architecture creep.** No new service, database, framework, dependency, background job or layer unless the issue names it. Check **What can not change** in the write-issue skill. If the build seems to need one, stop: that is a decision for whoever approves building, with the plain cost (money, upkeep, one more thing that can break).
* **Complexity and scope.** Build the simplest thing that meets "Done looks like". No abstractions for a future that isn't on the roadmap, no settings nobody asked for, no rewrite of code that works. If the diff is growing well past the issue's size label, stop and split it.

Explain any of these you stop on in one or two plain sentences: what the risk is, and what it would cost them.

## Before opening [Coaching: keep]

1. **Read the issue and its comments.** Its "Done looks like" is the PR's checklist. Note the should and could haves, and anything in "Not in this issue". Read the issues and PRs it links to.
2. **Check nothing has moved.** Open the files under "Built from" and make sure they still look the way the issue says. If `main` changed something it depends on, say so before building.
3. **Branch** off the latest `main`: `feature/...` or `fix/...`, one issue per branch. If the issue says "Built on #N", branch off that PR's branch and say so. If the work is sitting on `main`, move it to a branch first.
4. **Bugs: failing test first.** Find or write the one key test that reproduces the bug, and run it to confirm it fails. Then fix until it passes. The test ships in the PR. With no test setup, the exact repro steps are the failing check.
5. **Build** the must haves, then the should haves. A could have only if it's cheap. Follow the code around you. Stop at each open decision (**Validation**) and at anything **Guardrails** says to ask about first.
6. **Run it and look at it** as **How to run and check it** says. Walk every line of "Done looks like".
7. **Run the checks** and write down the counts. If something fails, check whether it also fails on a clean `main`, and say which is which. Ask before installing anything a check needs; if it wasn't run, list it under "Not run".
8. **Check the diff against The repo's rules for a diff,** then run **Validation**, **Guardrails**, or both, as How to pitch it says.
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

## Decisions
* Each choice made where the issue was open: what was picked, what was passed over, and who okayed it. Assumptions too.

## Safety
Only for production work or anything touching sign-in, payments or people's data.
* Security: what was checked (who can reach it, input, secrets, dependencies), and anything "not sure".
* New parts: none. / Adds <dependency or service>, named in #N, because <reason>.
* Scope: matches the issue. / Left out <what> for a new issue.

## Data
* Database: no changes. / Adds <column> to <table>; migration: <name>; <who> needs to run it.
* Where new data is stored and who can see it.

## Screenshots
Before and after, for anything visual. Demo data only.

## Checked
* <tests>: N of M pass. Failures that also fail on `main`: <names>.
* <other checks>: no new errors (N before, N after).
* Clicked through locally as <demo account>: <what you tried>, including the edge cases.
* Second check: <the other way each key claim was confirmed>.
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
