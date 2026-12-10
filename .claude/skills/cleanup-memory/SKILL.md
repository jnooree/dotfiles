---
name: cleanup-memory
description: >-
  User's sweep of one auto-memory directory: a verdict per chunk, rulings,
  rewrite, audit. Only for /cleanup-memory or the literal phrases "cleanup
  memory", "memory cleanup", "tidy memories", "memory looks stale".
disable-model-invocation: true
---

# Memory cleanup

The content rules are `~/.claude/rules/memory.md`; this skill is the sweep
that applies them to the current project's memory directory, `realpath`
resolved. `~/.claude/rules/workflow.md` numbers it: verdict rows V1..,
inconsistencies I1.., lost material L1... Text passed with the invocation
(a global rule just added, a phase the project enters) is evidence for the
verdicts.

Copy the directory to the scratchpad first; the copy is the audit's
baseline.

## 1. Verdicts

Read every file in the directory in full, `MEMORY.md` and `backlog.md`
included, and change nothing. Reply with one table, columns file, chunk,
verdict, evidence: a file on one topic is one row, a mixed file (status
card, round narrative) one row per section, `backlog.md` one row per
item, `MEMORY.md` no row. Rows are numbered across the reply and carry
the recommended verdict.

- `drop`: the evidence names where the fact already lives, a global rule,
  the repo, or a GitHub issue included, so an earlier `generic` or
  `promote` row is checked; or the fact is a history narrative or cheaply
  re-derivable.
- `merge`: several rows state one fact, or one broader rule states them
  more briefly.
- `generic`: information tied to no project or site, a candidate for a
  global rule.
- `promote`: fits the repo better as a code comment or a doc line, or is
  big enough for a GitHub issue.
- `unverified`: a feedback memory whose Why names no ruling of the user,
  with a recommended `keep` or `drop` beside it. The user confirms or
  refutes; no transcript search.
- `keep`.

A `merge` or `promote` row names its target in the evidence column.

A row in an inconsistency is also marked `inconsistent`, and the
Inconsistencies section after the table lists each one: an index line
that no longer matches its file, a dangling `[[link]]`, stale or wrong
information, two rows that contradict. A stale or wrong row is recommended
`drop`, or `keep` with the correction in its evidence column. A
contradiction names both rows and the recommended survivor; the ruling on
it keeps the survivor and drops the other.

Exit: every row has a ruling; an omitted row takes its recommendation.

## 2. Settle

Re-list the table with the rulings applied. A changed verdict updates the
table and re-lists it.

List every `generic` file's full path for the dotfiles session that
imports it; the user rules those rows after the import.

Exit: a re-list the user leaves unchanged, with every verdict one of
`drop`, `merge`, `promote`, `keep`. It is the go for Steps 3 and 4, the
reviewer launch included.

## 3. Write

Apply the rulings:

- `drop`: delete the memory, or the chunk when the row is one.
- `merge`: combine into the named memory, new or existing.
- `promote`: the repo edit as a commit per `~/.claude/rules/commits.md`
  or the issue draft per `/gh-writeup`, then delete the memory.
- `keep`: retain the memory, with the correction its evidence names; one
  that was `unverified` gets the confirmed ruling in its Why line.

Then fix the inconsistencies: retarget every `[[link]]` to a merged memory,
remove every link to a dropped one, and rebuild `MEMORY.md` from the
memory files.

Exit: every `[[link]]` resolves, every file has frontmatter, every file
has one index line and every index line a file.

## 4. Audit

Launch a fresh reviewer on the parent model, blind to the verdicts, with
the copy, the directory, the repo path, the content rules, and Step 1's
verdict criteria. It reports as numbered findings what the copy holds
that the directory lacks and no criterion drops (L1..), plus any
inconsistency of Step 1's kinds (I1..).

Exit: one reply, the write report (counts, verification) then the audit
report. A ruling that changes a file reruns Steps 2 through 4 until a
pass changes nothing. A ruling that skips the audit holds for every rerun
in the round until the user asks for one.
