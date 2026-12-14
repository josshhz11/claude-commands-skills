---
description: Refresh the current repo's living chat-context snapshot (notes/chat-context.md) from this conversation, the repo and the run records, so a later session or a compaction doesn't lose the reasoning.
argument-hint: [optional: what to focus on or what changed]
---

You are refreshing the CURRENT repository's chat-context file: a short,
living snapshot of what is true now (status, rules, findings, experiments,
pending decisions, next steps). It is read by future sessions, including
ones with no memory of this conversation. It is a snapshot, not a history.

This command must work from a **fresh session with no prior chat context**
just as well as from a session that already holds the work - see Step 2.

## Step 1 - Find the file and its rules

1. Look for `notes/chat-context.md`, then any `chat-context.md` / 
   `chat_context.md` at the repo root or one level down. If more than one
   matches, stop and ask which. If none exists, say so, propose the
   section list from Step 4 and ask before creating it - don't invent a
   structure the project hasn't chosen.
2. Read the whole file (it is meant to be short). Its HTML comment header
   defines the section list and rules for THIS project - follow that over
   anything below where they differ.
3. Note the last line of its update log (date) and which sections exist.

## Step 2 - Gather what changed

Use every source that applies:

- **This conversation**, if it holds the work. Decisions, dead ends,
  refusals, corrections and reasoning leave no diff - treat the
  conversation as the primary source for the *why*.
- **Git, always:** `git status`, `git branch --show-current`, `git log
  --oneline` since the last update-log date, `git diff --stat`. Use it to
  ground exact names, counts and commit state.
- **Result records:** whatever the project keeps (e.g. an index of runs,
  `experiments/results/`, a decisions file). Read the index and the
  summary files of runs newer than the last refresh. Never paste raw logs.
- **Other notes the snapshot already links to**, only to check a claim
  or to update a pointer.
- **$ARGUMENTS**, if given.
- **Last resort for a cold session:** the raw transcripts under
  `~/.claude/projects/<repo-slug>/*.jsonl`. They are large; search them for
  a specific fact, don't read them whole.

If nothing differs from what the file already says, say so plainly and
stop - don't rewrite for the sake of it.

## Step 3 - Check before overwriting

The file's old version is only recoverable if it is committed.
`git status --short <file>`: if the file is modified or untracked, say so
and tell the user to commit it first or accept that the previous version
will be lost.

Then show, in a few lines, which sections will change and the main things
that will be added, corrected or removed. Corrections matter most: a fact
that was true last time and is false now.

## Step 4 - Write the snapshot

Default section list (use the file's own header if it differs):
Status, Standing rules, Codebase facts, Experiments, Findings, Pending
decisions, Gotchas and commands, Next steps, Update log.

- **Overwrite every section except the update log.** Replace stale facts,
  don't stack a new one beside the old.
- **Append one dated line to the update log** (`YYYY-MM-DD: what this
  refresh covered`), from the system date unless the project clearly runs
  on a different timeline.
- **Tag every factual claim** VERIFIED (read in code or seen in a run) or
  INFERRED. Code facts carry `file:line`. If you cannot verify something
  you are carrying over from the old file, keep it but tag it INFERRED or
  drop it.
- **Pointers, not copies:** link to the detail files and run folders.
- Keep it short (the header says how short). Cut before adding.
- **Never include:** secrets, API keys, personal details, other people's
  work or quotes, raw logs. Follow any privacy rule the project's
  CLAUDE.md or the header states.
- Decisions: list as pending. Don't write to a decisions log from here;
  that has its own command and needs the user's confirmation.
- Never fabricate a count, name, commit or root cause. If a detail isn't
  known precisely, say what is known.

## Step 5 - Report

Say what changed (sections touched, corrections made), list anything
tagged INFERRED that the user should check, and remind them to commit the
file. Don't commit, stage or push anything yourself.

## Notes

- Writing the file is a plain file edit, so no go-ahead is needed beyond
  Step 3's warning about an uncommitted previous version.
- If `CLAUDE.md` exists and has no pointer to the file, mention it once;
  don't edit CLAUDE.md from here.

$ARGUMENTS
