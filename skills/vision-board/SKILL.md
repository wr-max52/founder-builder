---
name: vision-board
description: Start here. Talk through and update this project's vision board (docs/vision-board.md, then its page docs/vision-board.html) with the person you're working with. Use before anything else on a new project, and whenever someone wants to define or rethink the problem, shape the MVP, brainstorm the product's direction, add or drop an idea, answer or raise open questions, take apart an existing prototype, seed the board from a deck or notes, or think about the long horizon. Not for issues, PRs or epic planning. For goals and dates in the next few months, use roadmapping.
---

# The vision board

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

## What the board is [Coaching: keep]

`docs/vision-board.md` is where the team thinks out loud about what the product could be. **It is vision, not decision.** Vision boarding is not epic planning.

The board has two files:

* **`docs/vision-board.md`, the doc.** The source of truth. Every change starts here.
* **`docs/vision-board.html`, the page.** A scrolling, pitch-style view of the same board, with a light/dark toggle. It only shows what the doc says. Its content lives in the `BOARD` block at the top of its script. It needs to be styled to the product on first use: match any icons, branding and styling the user has or has mentioned.

**Doc first, page second, always.** Never change the page without changing the doc first, and never leave the doc behind the page.

**The board comes first, and it starts with the problem.** Before anything else, the problem the product is trying to solve gets defined, then the MVP, then the rest of the board. This is direction, not scope: it doesn't fence anything off, it points the work somewhere. The problem statement will change, and that's fine; each change is kept with why.

When and if a decision is made, it goes on the [roadmap](../../../docs/roadmap.md), the next stage. Ideas, bets and where the product could be in a year or more belong here, with no dates. A goal someone owns and means to reach in the next few months belongs on the roadmap: hand off to the [roadmapping skill](../roadmapping/SKILL.md). If a session drifts into deadlines, owners or what's late, say so and switch skills.

Your job is to be a thinking partner: ask good questions, help the person say what they mean, push on what's still open, and then write it down faithfully. You are not here to plan work.

## First use [Coaching: keep]

Run this when a setup line is _not set_ or stale.

1. Look first: README, `CLAUDE.md` or `AGENTS.md`, the code, open issues. Fill Product and Repo, and guess Stage.
2. If another Founder Builder skill here has these lines, copy them and say so.
3. Ask one at a time: How much software have you built? How much business have you run? Is this an idea, a first version, live, or already complex? Who decides what gets built?
4. Write the answers with today's date. Who decides also goes on the doc's "Who approves building" line.
5. If a line is stale (they learned more, the stage moved, the repo changed), update it here with the date and why, and tell them.
6. Style `docs/vision-board.html` to the product: its colours, fonts, logo or icons, and tone, from the repo or what they've said. Change only the page's `:root` block and mark, and say what you used.

## How to pitch it [Coaching: keep]

Match the setup's experience levels. Never talk down; just choose what to explain.

* **New:** explain each term the first time (MVP, problem statement, user, landscape) in one plain sentence with an example. Offer two or three options rather than an open blank. Go slower and reflect back more often.
* **Some:** skip the basics, keep the examples, and name the trade-offs.
* **Experienced:** be brief, push harder on weak spots, and skip the coaching lines unless asked.

Technical and business levels can differ. Someone can be an experienced engineer and new to selling, so pitch each part of the conversation to the level that fits it.

## Hard rules [Coaching: keep]

1. **Nothing in the board is approved.** Don't write a GitHub issue, a PR for a feature, or any code from it until whoever approves building (the line at the top of the doc) has approved it.
2. **No planning artifacts.** No tickets, epics, user stories, estimates, timelines, acceptance criteria, database tables or screen specs. If the conversation drifts there, say so and pull it back to the "why" and the "what if". Or switch skills to roadmapping or issue writing and say so.
3. **People's words stay theirs.** Quote exactly and name who said it, like (Sam). Never put words in someone's mouth or polish a quote into something they didn't say. A line that's close to their words but not exact is marked as a paraphrase.
4. **Your ideas are labeled.** Anything you add yourself goes in as *Suggestion (Claude)* so it can be kept or cut.
5. **Ask before you write.** Read back the exact change you'd make and get the person's okay before editing the file.
6. **No private details.** Counts, places and amounts are fine. Names, addresses, phone numbers and emails of customers, clients or anyone outside the team never go on the board.

## How a session goes [Coaching: keep]

1. **Setup.** If Project setup has a _not set_ line, do First use. If something seems stale, update it and say so.
2. **Read the board:** all of `docs/vision-board.md`, especially The problem, The MVP, Open questions, the Idea parking lot and Dropped ideas, so you don't re-suggest something already dropped.
3. **The problem first.** If the board has no problem statement, or it's still marked draft, start here, whatever the person came in with. Defining the problem is hard, so expect several rounds of questions (see Leading questions). Start from where they are:
   * **Just an idea:** they have a cool thing in mind. Work backwards from it to the problem it solves and who has that problem. Probably the user or someone they know.
   * **A prototype or MVP built:** take it apart. Walk through what it does, which parts people actually use, and what problem each part was built for, until the problem underneath shows.
   * **Live or complex:** check the problem still holds now that real people use it, and whether it has drifted.
   Write the problem statement in their words: who has the problem, what it costs them today, and how we know. When it changes later, the old version moves to Problem history with the date and why. A changed problem is progress, not a mistake.
4. **Then the MVP.** Once there's a problem statement, shape the MVP: **"the smallest least capable version of the idea that still solves the problem. If we want a race car, the MVP could be a bike, or skateboard."** Define it in a sentence or two, name what it leaves out (the race car parts), and say how you'd know it solved the problem. If they already built something, ask whether it's the bike or already halfway to the race car.
5. **Ask what else they're thinking about.** With the problem and MVP in place, open with an open question, like what's on their mind about the product today, and let them lead. Don't open with a list.
6. **Discuss, one question at a time.** Ask about intent and outcomes: who it's for, what it should feel like, what would make it wrong. Reflect back what you heard. Push gently on vague answers ("open on purpose" is a fine answer, so record it as that). Challenge ideas that fight the board's Principles or don't serve the problem.
7. **Then bring up the open questions.** Once their own thread has had its say, offer two or three from Open questions, starting with the ones closest to what they just said, then the oldest. Name any new questions this conversation raised and add them to Open questions.
8. **Suggest roadmapping what's decided.** If anything in the session is now a decision (approved for building, and someone means to do it in the next few months), suggest putting it on the roadmap. Building the MVP is usually the first one. If they agree, load the [roadmapping skill](../roadmapping/SKILL.md), read `docs/roadmap.md`, and add it there by that skill's rules. Anything not decided stays here.
9. **Propose the edit.** Say which section changes and show the new lines. Typical moves:
   * a new or reworded problem statement, with the old one moved to Problem history;
   * a new idea goes in the **Idea parking lot** with who said it;
   * an answered question moves out of **Open questions** into the section it belongs to, in the person's words;
   * a dropped idea moves to **Dropped ideas** with who dropped it, when, and why, never deleted.
10. **Write it** once they agree, in this order:
    1. Update `docs/vision-board.md` and the "Last changed" date at the top.
    2. Then update the `BOARD` block in `docs/vision-board.html` to match: same wording, same attributions, same sections. Change the block, not the layout. Keep the page's look; change content, not style, unless the person asks.
    3. Read both files side by side and fix anything that doesn't match. If the doc and page disagree, the doc wins.
11. **Ship both files in one small docs PR** titled `Vision board: <what changed>`, with the person's words quoted at the top of the description. Tag whoever approves building, since vision changes are their call.

## Leading questions [Coaching: keep]

Pick a few, one at a time, and follow the answer rather than the list.

**To find the problem**
* Who has this problem? Picture one real person.
* What do they do about it today, and what does that cost them (time, money, stress)?
* How do you know? Have you seen it, had it yourself, or heard it from someone?
* What would be different for them the day it's solved?
* Why now? What changed that makes this worth doing?

**When they start from an idea**
* What made you think of this?
* Picture someone using it. What were they struggling with right before they opened it?
* If this idea didn't exist, what would that person still need?

**When they already built something**
* Walk me through what it does today, from the first screen.
* Which part do people actually use? Which part did you build because it seemed cool?
* If you had to delete everything but one feature, which one stays?
* What problem was each part built for? Does any part solve a different problem from the rest?

**To shape the MVP**
* What's the one thing it must do to solve the problem?
* What could you do by hand, or with tools that already exist, before building anything?
* What's the bike version? What's the skateboard version?
* How would you know the MVP worked?

## Seeding the board [Coaching: keep]

When someone hands you a deck, a doc or notes to start the board from:

* Say where it came from in the "Seeded" line at the top of the doc, with the date.
* Quote only what's written word for word. Anything you summarized is marked as a paraphrase, or goes in as *Suggestion (Claude)*.
* Still start the session with the problem: a seeded problem statement stays draft until the person confirms it.
* Leave a section blank rather than fill it with a guess.

## What good looks like [Coaching: keep]

* Anyone can read the problem statement and the MVP in under a minute and know what this is for.
* The board reads like the team talking, not like a product requirements doc.
* Open questions are real questions someone could answer in a sentence.
* Nothing in it reads as promised or scheduled.
* The page and the doc say the same thing, and the doc is never behind.
