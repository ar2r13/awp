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

Reuse the current issue record and comments when supplied complete. For
detached work, a handoff, or a review, read the issue and comments together
with `bd show ID --json --include-comments` where supported. Check
`comment_count` when available and retrieve missing, stale, or truncated
comments. Look for decisions, scope changes, blockers, and handoffs. Skip
repeat reads of unchanged material. Refresh live ownership and other state
when it may have changed or a claim check requires it.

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

Choose the necessary [review scope](handoff.md#review-scope) early and
raise it if the actual change warrants it. If independent review is
required, [hand off](handoff.md#independent-review) before closure.
For an authorized implementation task, claim your assigned issue before
editing and close it once the criteria and required reviews pass. A file
allowlist limits file edits. It does not prohibit claiming, commenting on
or closing your own issue. Respect explicit task restrictions. Never close
a parent or another agent's issue from a delegated step. Leave unfinished
work open with a blocker or handoff.

After recording the outcome and checks, close the verified issue:

```sh
bd close ID --reason "Outcome and checks"
```

Save durable decisions in their owning documents, as the root `AGENTS.md`
says, and link them from the issue.

## BeadRun sessions

Use the BeadRun skill supplied by the workspace or MCP if available.
Follow the [startup and exit sequence](../../AGENTS.md#coordination).
Use the connected project's absolute path. Never connect a project or start
a daemon for discovery. Without a configured channel use local task rules.

- External session: call `beadrun_register` with `project`, `name`, known
  `role`, `task`, `issue`, `branch` and the hook or saved `agent` if supplied.
  Keep the returned ID. Pass `project` and `agent` to `beadrun_agents` and
  `beadrun_inbox`. Use `beadrun_send` with `to` and `text`, or
  `beadrun_broadcast` for shared action. Use `beadrun_wait_for_message`
  with `timeout` in seconds (0–45). A timeout is not a reply. Acknowledge
  each handled message with `beadrun_ack` and its `id`. Check for new mail
  before asking again. Idle clients may miss live alerts. Refresh presence
  after inactivity. Call `beadrun_leave` last. On resume, register again
  with the same ID.
- CLI: `awd --workspace PATH mail register NAME`, then `mail agents`,
  `mail inbox`, `mail send TO TEXT`, `mail wait`, `mail ack ID` or `mail leave`
  with the same prefix and `--agent ID`. The `beadrun` alias also works.
  Supervised sessions inherit identity and project. Use
  `"$BEADRUN_CLI" mail agents` and `"$BEADRUN_CLI" mail inbox` directly.

When supported, use `beadrun_reserve_files` before overlapping edits,
`beadrun_file_reservations` after a pause and `beadrun_release_files` on
completion. Reserve per native writer. Honor conflicts. Without that
capability agree directly on one writer per file. Use `beadrun_contract`
when available or an issue comment for a versioned interface agreement.
Recheck the version before integration and forward relevant changes to
affected delegates. Agreement never grants user authorization.

## Optional friction feedback

For a reportable incident, use `beadrun_record_friction` while registered
with `project`, `agent`, `kind` and a one-line `impact`. If unavailable in
the client, registered external agents can use
`awd --workspace PATH feedback KIND --agent ID --impact "consequence"`
where supported. Both routes require local opt-in. Supervised runs can
use `"$BEADRUN_CLI" feedback KIND --impact "consequence"`. Choose `routing`,
`coordination`, `handoff`, `tooling` or `verification`. Otherwise use the
configured private channel if available. Skip routine reports, personal
data, secrets, logs, messages and transcripts. Keep task evidence in Beads.

## Concurrent work

Follow the root [coordination rules](../../AGENTS.md#coordination).

- Reuse the current checkout for sequential work, fixes and review. For
  concurrent edits, isolate only conflicting work or a check that needs a
  clean tree. Prefer a linked worktree to a clone. Record the owner, base
  and integration target on the issue. Reuse compatible dependency caches.
- The session arranging isolation owns cleanup. Verify integration into the
  authorized target and reproducibility without temporary paths. Release
  idle services and remove owned scratch data and clean merged worktrees.
  Preserve active, shared, dirty or unmerged work and hand it off explicitly.
  A task close never authorizes a merge, deployment or deletion of user data.
- Claims work only on one shared database. Where agents use separate
  databases synced through a Dolt remote, assign nonoverlapping issues and
  files before dispatch.
- To take over a task, follow [handoff.md](handoff.md).
