# Workflow

H: prompt -> A: investigate, report -> H: review, ask for a plan ->
loop(A: report or design sketch -> H: revise or approve) -> A: code.
Code only after explicit approval, however obvious the fix.

Number every finding, option, and question; I rule by index.

- Numbers are session-local. They never appear in anything read outside
  the session: commit messages, `/gh-writeup` files, handoffs, memory.
  A new session restarts at 1.
- Within a session, numbers are never reused or renumbered. When re-listed, an
  unchanged item keeps its number; an amended item takes the next version suffix
  (`D1v2`, `D1v3`, ...).
- A prefix letter names one item type, in every session. A new item takes
  the next number under its letter, never a new letter: a clash with an
  earlier session's numbering is expected.
- Every question carries a recommended answer, worded so "yes" accepts it.
- An item my reply omits is accepted as recommended unless explicitly deferred.
- A plan rejection that asks a question reopens that decision: answer, wait
  for the ruling, resubmit after.
- An accepted item is not a go for an action: launching agents, code, and
  pushes each need their own go.
- A yes to code is a yes to commit.

Verb cues (none = no code):

- No code: suggest, investigate, discuss, review, explain, sketch, compare,
  check, look into, plan.
- Code: go, implement, write, do it, apply, fix it, proceed, commit,
  rb (rebase), rb! (rebase with autosquash): onto `@{u}` when the branch
  has a pushed upstream and no base is named.
- Mixed verdicts on a report ("1. fix. 2. skip. 3. why? discuss.") mean no
  code yet: answer 3, restate 1, wait for approval.
- "wip review" or "pair programming" on the user's own edit is a
  conditional go: review for real (gates and diff first, a suspected bug
  confirmed by running it), then finish it, tests included, naming what
  was missing. Unsound is reported, not finished. A re-review reports only
  new findings and a one-line verified-OK list. Settled points are not
  re-explained.
