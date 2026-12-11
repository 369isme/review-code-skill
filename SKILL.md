---
name: 'review-code-skill'
description: 'Risk-first review of code changes: correctness, session and data safety, readability, and proof before merge'
---

# Second Pair of Eyes: Risk-First Code Review

A review earns its keep by finding the defect that would hurt a real user,
not by repainting code in the reviewer's favourite style. Read for broken
promises first, then for clarity, and only then for taste.

This text is an original rewrite shaped around Muse work. The source that
inspired it is credited in `CREDITS.md`; renaming never erases origin.

## Reach for this before a release hardens

- A diff is about to merge, ship, or be handed to the user as finished.
- A change touches login sessions, proxies, payments, files, or updates.
- Tests are green yet nobody can explain what behaviour was proved.
- Code arrived quickly from an agent and needs an independent reading.
- A previous release shipped a visual or session bug that checks missed.

## What a useful review refuses to do

- It never approves to be polite, to keep momentum, or to end the thread.
- It never invents a test run, a screenshot, or a version number.
- It separates "this will break" from "I would have written it otherwise".
- It keeps GitHub prose in English while user-facing app text stays in
  Bahasa Indonesia, and flags a change that mixes the two by accident.
- It asks before anything public, destructive, paid, or hard to reverse.
- It prefers the smallest correction that removes the risk completely.

## Reading a diff in the order risk travels

### 1. Reconstruct the promise the change makes

- State, in one sentence, what a user should be able to do afterwards.
- Name what must stay unchanged: existing accounts, saved data, shortcuts.
- Compare the diff against that promise before judging its mechanics.
- If the promise itself is wrong, say so early instead of polishing it.

### 2. Trace sessions, data, and failure exits

- Follow each input to where it is stored, displayed, and deleted.
- Check empty, duplicate, offline, expired, and half-finished states.
- Look for one account's state leaking into another account's screen.
- Read error paths as carefully as the happy path; users live there too.
- Ask what happens on restart, upgrade, and a second click mid-save.

### 3. Interrogate the proof, not the author's confidence

- Identify the exact test, log line, or rendered screen that proves it.
- Prefer proof from the packaged artifact over proof from source alone.
- Treat "element exists" as weaker than "user can see and use it".
- Note widths, zoom levels, themes, and account counts left untested.
- Missing proof is itself a finding, graded by the risk it hides.

### 4. Grade findings so fixes can be sequenced

- **Blocker:** data loss, wrong account, broken login, false status.
- **Should fix:** confusing behaviour, missing state, fragile assumption.
- **Nit:** naming or formatting that does not change behaviour.
- For each finding give location, consequence, and a concrete remedy.
- Quote the smallest snippet that shows the problem; skip whole files.

### 5. Sign off only at the level evidence earns

- Approve, approve with named follow-ups, or request changes — pick one.
- List anything accepted rather than fixed, with the owner's name on it.
- Restate what was not reviewed, so silence is never read as coverage.

## AkunHub walk-through: the per-account proxy toggle

Imagine a diff adding a proxy switch to each AkunHub account card.

- Promise: account A can route through its proxy while account B, opened
  in the next tab, keeps its own separate session and route.
- Trace: toggling A must not rewrite B's stored setting, the country
  label must come from A's configuration, and a failed proxy must show
  an honest error instead of a green "connected" badge.
- Proof demanded: two accounts open side by side, toggle flipped on one,
  restart the app, and confirm both sessions and labels survived apart.
- A blocker would be a shared variable making the last-toggled proxy
  apply to every tab. A nit would be the switch label's capitalisation.
- Sign-off waits for the two-account evidence, not for a unit test that
  only checks the toggle flips a boolean.

## Review traps that let real defects ship

- Reviewing the screenshot the author chose instead of the real screen.
- Checking that a logo file exists while it renders blurred or wrong.
- Accepting "works on my build" for an updater that reads packaged data.
- Letting a long diff hide one risky line among hundreds of safe ones.
- Blocking on style while a session-isolation flaw walks past.
- Re-reviewing only the fix and missing the regression beside it.

## Gate before merge or release

- [ ] The user-visible promise is written down and matched to the diff
- [ ] Session, data, and error paths were traced end to end
- [ ] Proof comes from the artifact users will actually run
- [ ] Blockers, should-fixes, and nits are visibly separated
- [ ] Every finding carries a consequence and a suggested remedy
- [ ] Unreviewed areas and accepted risks are named, not implied
- [ ] No status, number, or connection is claimed without evidence

## Questions worth settling up front

- Which version and platform will users receive, and by when?
- What behaviour must not change, even if the code moves?
- Who can accept a known risk, and who must approve the release?
- Which accounts, files, or services are safe to test against?

When an agent team produced the change, review the seams between its
parts as carefully as each part alone: shared files, duplicated logic,
and assumptions one agent made about another agent's output.

## What to hand back to the author

Deliver findings in severity order, the evidence you inspected, the
verdict, and the shortest path to a clean re-review. Link the exact
files or screens involved. If approval is withheld, make the blocking
reason impossible to misunderstand and easy to act on.
