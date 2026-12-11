# Second Pair of Eyes: Risk-First Code Review

Review a change for the defect that would hurt a real user before
arguing about style. This skill reads a diff in the order risk
travels: the promise, the sessions and data, the proof, and only
then the polish.

## Diff situations this companion is built for

- A release candidate touching login, proxy, or updater behaviour
- Agent-written code that nobody independent has read yet
- Green tests with no clear statement of what was proved
- A long diff where one risky line hides among safe ones

## Putting the review habit into practice

Copy `SKILL.md` into a Muse chat, or install this folder as a skill
in Muse, Claude, ChatGPT, Gemini, or Cursor. Point it at a diff,
a pull request, or a packaged build. Expect findings graded as
blocker, should-fix, or nit, each with a consequence and a remedy.

Approval is earned by evidence from the artifact users will run,
not by confidence, momentum, or a tidy summary. Anything unreviewed
is named as unreviewed.

## A taste of the AkunHub example inside

The skill walks through a per-account proxy toggle: two accounts
open side by side, one switch flipped, an app restart, and proof
that sessions, routes, and country labels stayed separate. A shared
variable leaking one account's proxy into every tab is the blocker
this review exists to catch.

## Written fresh, credited honestly

This is an original rewrite developed for Muse work — AkunHub,
video projects, social content, and agent teams. It does not
reproduce the original skill text. See `CREDITS.md` for the source
that inspired it and the credit that belongs there.

## Terms for reusing this review companion

MIT — see `LICENSE`.
