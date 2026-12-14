---
name: beads-tasks
description: Find, claim, update, and close project tasks in Beads, the workspace task store. Use when starting, resuming, updating, or finishing project work. handoff.md covers releasing and resuming, gates.md questions for the user, setup.md installing or connecting the store.
---

# Project tasks in Beads

Beads owns tasks, priorities, dependencies, assignments, progress, and
handoffs. Use one workspace store from every module and worktree; run `bd`
from the workspace root and confirm the store with `bd where`. Write issues and
comments in English. Use `bd COMMAND --help` for version-specific syntax.

Questions and discussions without a request to do work need no issue.

## If Beads is unavailable

If `bd` is missing or the store does not answer, tell the user and do the
requested work without an issue. Keep no task state in Markdown and never
invent an issue ID. Follow [setup.md](setup.md) when the user wants the store
fixed, and file the issue once it works.

## Find the issue

- For a known ID, use the [current issue record](#read-the-current-issue-record)
  for detached work or handoffs. For a quick lookup, use `bd show ID`.
  Otherwise search:
  `bd search "specific terms" --status open,in_progress,blocked,deferred --limit 10`.
  Open only plausible matches. Load comments and dependencies only when the
  task needs them.
- Reuse an issue for the same outcome. Recheck before creating; a search does
  not reserve anything, so when several sessions take intake, one creates the
  issues for overlapping scope.
- If none fits, create one with the goal, material constraints, and acceptance
  criteria. Leave filing and planning requests queued without claiming them.
- Consult closed issues only for a requested ID or prior work the task needs.
  Keep closed issues closed and respect active assignments.

### Read the current issue record

For detached work or a handoff, read the current issue and full comment
history once together with `bd show ID --json --include-comments` where
supported. Compare the number of returned comments with `comment_count`
when available. Read them for decisions, scope changes, blockers, and
handoffs as well as progress. Use `bd comments ID` only if the comments are
missing, stale, or truncated, including when the installed version cannot
return full comments with the issue. Refresh the relevant state when it may
have changed or a claim check requires it.

## Claim

Check dependencies, open gates, and the current assignee first. Look at active
issues that touch the same files; a claim reserves one issue, not files, so
coordinate with the other owner before editing overlapping files.

If a launcher explicitly holds and renews the claim for you, verify that
`BEADS_ACTOR` matches the assignee. Stop on mismatch. Use that session ID for
writes and skip the claim and heartbeat. Record missing session details
without duplicating the launcher's record.

Otherwise claim before editing:

```sh
bd update ID --claim --actor SESSION
```

`SESSION` is the session ID your tool exposes. If it exposes none, create one
once as `TOOL-YYYYMMDD-HHMMSS` in UTC and use it for every write in this
session. If the claim fails, reread the issue and coordinate with its owner.

Add a claim comment that starts with your session details: session ID, tool,
model ID as the runtime reports it, and reasoning effort or mode. Write
`unknown` for anything the runtime does not report; write a model alias as an
alias. Update the record when settings change. Tell the user the ID, then
begin authorized, unblocked work in the same session.

Renew the lease with `bd heartbeat ID --actor SESSION` whenever you add a
progress comment and before a long-running command. Beads enforces the lease
length. If you lose ownership, stop and reread the issue.

Keep one owner per issue. Native subagents doing steps of your issue work under
your claim. Independent parallel work gets child issues.

## Update

Add a few lines with `bd comments add ID "…"` after the first verified result,
at milestones, when blocked, and before handoff, while you still have capacity.
Record what changed, the repository and branch or worktree, where uncommitted
work is, checks and results, decisions that affect the next step, remaining
acceptance checks, and the next action. No transcripts, raw logs, or file
contents.

- A prerequisite task: `bd dep add WAITING_ID PREREQUISITE_ID`.
- A decision only the user can make, or a blocker someone outside must clear:
  a [gate](gates.md).

## Finish

If independent review is required, [hand off](handoff.md) before closure.
After verifying the acceptance criteria and completing any required review:

```sh
bd close ID --reason "Outcome and checks"
```

Save durable decisions in their owning documents, as the root `AGENTS.md`
says, and link them from the issue.

## Concurrent work

Follow the root [coordination rules](../../AGENTS.md#coordination) when the
workspace has a configured channel. Record consequential coordination outcomes
in the issue.

- Prefer separate modules or files. For concurrent edits in one repository,
  use separate branches or worktrees; worktrees do not coordinate separate
  module repositories.
- Claims work only on one shared database. Where agents use separate
  databases synced through a Dolt remote, assign nonoverlapping issues and
  files before dispatch.
- To take over a task, follow [handoff.md](handoff.md).
