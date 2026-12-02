# Project tasks in Beads

Beads owns tasks, priorities, dependencies, assignments, progress, and handoffs.
Use the same workspace store from every module and worktree. From the workspace
root, use `bd where` to confirm the selected store. See [setup](beads-setup.md)
if the CLI is missing, the store is unavailable, or legacy task state is still
live. Complete any pending migration before treating the Beads queue as complete.

Follow the [language rules for agent communication](delegation.md#language)
when writing issue briefs, progress notes, and handoffs for other agents.

## Find work

- For a known ID, start with `bd show ID`. Otherwise use
  `bd search "specific terms" --status open,in_progress,blocked,deferred --limit 10`.
  Refine the terms if capped. Open only plausible matches and check related
  active work for ownership or overlapping files. Load comments and
  dependencies only when needed for the current task.
- Keep routine task context scoped to that issue. Consult closed issues
  only for a specifically requested ID or relevant prior work needed for
  the task. Keep closed issues closed and respect active assignments. Use
  broader queue views for backlog, planning, or status requests.
- Reuse an issue for the same outcome. Recheck before creating or retrying a
  write. Coordinate concurrent intake so one session creates issues for any
  overlapping scope. Search followed by create does not reserve that scope.
- Before starting requested work, find its issue or create one with the goal,
  material constraints, and acceptance criteria. Questions and discussions
  without a request to do work need no issue. Leave filing and planning requests
  queued without claiming them.

## Start, update, and finish

1. Check dependencies, explicit blockers, and the current assignee before
   starting. The session doing the work claims it with
   `bd update ID --claim --actor SESSION` before editing. Use a distinct
   session ID as the actor on all issue writes. Keep one owner per issue and
   use child issues for independent parallel work. If a claim fails, reread
   the issue and coordinate with its owner. While working, renew the lease
   with `bd heartbeat ID --actor SESSION` before its TTL elapses. If ownership
   is lost, stop and reread the issue.
   After claiming, write the executor's [session details](#session-details)
   to the issue with
   `bd update ID --if-assignee SESSION --if-status in_progress --actor SESSION --set-metadata "awp_last_executor=DETAILS"`
   and add a short claim comment. Update the metadata and comment if the
   active model or reasoning settings change.
2. Tell the user the ID and begin authorized, unblocked work in the same
   session. A native subagent doing a step of the claimed issue works under
   it: the claiming session stays the owner and records the subagent's model
   in one comment. For delegated work on a separate issue, the Project Manager
   finds or creates the issue, checks readiness and ownership, and follows the
   [delegation rules](delegation.md) to launch a permitted executor with the
   ID, scope, and acceptance criteria. The executor claims under its own
   session ID so the issue shows the actual executor. If a launcher started
   the executor with `BEADS_ACTOR` set and the issue's assignee equals that
   value, it is the executor's session ID and the launcher holds the claim
   and its lease: use it as the actor and skip
   the claim, heartbeat, and `awp_last_executor` write. A
   [detached run](delegation.md#detached-dispatch) reports only in the issue.
3. Add a few lines with `bd comments add ID "…"` after the first verified
   result, at meaningful milestones, when blocked, and before handoff. Write
   notes as work progresses, while there is still session capacity. Record
   what changed, the repository and branch or worktree, important files,
   and where to find uncommitted work. Include checks run and their results,
   decisions or constraints that affect the next step, remaining acceptance
   checks, and the next concrete action. Keep chat transcripts, raw logs,
   and file contents out of comments.
   For a task dependency use `bd dep add WAITING_ID PREREQUISITE_ID`.
   For an external blocker, record the reason and unblock condition in a comment
   and set the issue to `blocked`. Clear the blocker and restore the appropriate
   status when work can resume.
   For a decision only the user can make, when nobody is there to answer,
   follow [Questions for the user](#questions-for-the-user).
4. After verifying the acceptance criteria, record the outcome and checks
   and close with `bd close ID --reason "Outcome and checks"`. Save durable
   decisions in their [owning docs](memory.md) and link to them from the issue.

## Session details

Start every task comment with the author's session ID, executor, exact
provider-reported model ID or version, and configured reasoning effort or
mode. Include other execution settings only when they affect the work.
Record the settings actually used. If the runtime exposes only a model
alias, record it as an alias and mark the exact version unknown. Mark any
unavailable setting as unknown.

`awp_last_executor` carries the same details for the last session that claimed
the issue. Read it with `bd show ID --json`. The assignee identifies the
current owner. Keep previous sessions' details in their claim and progress
comments.

## Questions for the user

A session that cannot ask the user directly parks the question on a gate. A
gate is a Beads issue that blocks another one: while it is open, the blocked
issue stays out of `bd ready`, and nothing has to restore a status afterwards.

- To ask: add a comment with the question, the options considered, and what
  each would change. Create the gate with
  `bd gate create --type=human --blocks ID --reason "QUESTION" --actor SESSION`,
  then release the claim as in a planned handoff and stop.
- To answer: the session that has the user's answer adds it to the blocked
  issue as a comment, then runs `bd gate resolve GATE --reason "ANSWER"`. The
  issue is ready again for any session or launcher queue.
- `bd gate list` shows the open questions. In `bd show ID` a gate appears under
  the issue's dependencies.

Use only human gates. Timer and GitHub gates close only when something runs
`bd gate check`, which AWP does not schedule.

## Hand off and resume

- For a planned handoff, the outgoing session records progress, stops editing,
  and releases its claim with
  `bd unclaim ID --if-assignee SESSION --actor SESSION`. The release happens
  only while that session still holds the issue; a nonzero exit means the
  claim has moved or the issue is closed, so reread the issue. If blocked, use
  `bd update ID --assignee "" --if-assignee SESSION --if-status blocked --actor SESSION`
  instead, which keeps the blocked status. Give the next session the ID.
- After an unexpected stop, use `bd reclaim --id ID` on the store that granted
  the lease. Let Beads enforce expiry and its grace period. Reread the issue
  and keep an active owner's assignment. If recovery is unavailable, report
  the blocker and coordinate with the owner or store operator.
- To continue by ID, read `bd show ID` and the latest `bd comments ID`. Check
  current files, Git status, and diff in the recorded repository and branch
  or worktree. Check blockers and ownership, claim as above, then continue
  from the nearest unfinished step.

Claims apply to one shared database. Where agents use separate databases that
sync through a Dolt remote, assign nonoverlapping issue and edit scopes before
dispatch. See [collaboration](collaboration.md) for overlapping file edits.

If Beads is unavailable, report the blocker and recover the selected store
before starting project work or changing the backlog. Keep task updates out
of Markdown even during an outage.

Use `bd COMMAND --help` for version-specific syntax. Use
`bd prime --no-memories` when Beads workflow context is needed, such as after a
context reset. AWP's rules govern execution authorization, sync, and memory.
