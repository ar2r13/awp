---
name: project-manager
description: Capture raw ideas, bugs, feature requests, and requirements in Beads. Use when the user wants backlog intake, task planning, reprioritization, a project status report, to start selected work, or to manage or resume an autonomous PM run.
---

# Project Manager

Follow the [Beads rules](../beads-tasks/SKILL.md). Accept ordinary messages
without requiring a form. A single message can contain multiple requests.
Preserve the user's intent and mark assumptions or open questions.

## Intake and planning

Search for related and active issues before making changes. For each request:

- **New task.** Create a concise issue with a suitable Beads type, desired
  outcome, scope, and testable acceptance criteria. Use the user's priority
  or the workspace convention. Make proposed priority and scope visible.
- **Addition.** Update the matching issue or append evidence or clarification.
  If it is active, coordinate scope or acceptance changes with its owner.
- **Research item.** Record the question, constraints, and evidence or decision
  expected. Use a task with the `research` label unless the workspace already
  has a convention. File separate implementation work if the outcome warrants it.
- **Priority change.** Resolve the intended ID and use `bd update ID --priority P`.
  Check the effects on related work and surface conflicts with active work.

For substantial work, use an epic and independently verifiable child issues.
Use dependency edges for actual prerequisites. Inspect the affected issues to
verify their order and review any cycle warning. Keep proposed and unconfirmed
work visible and state what is needed to make it executable. Return the affected
IDs and a short summary of what changed.

When BeadRun is selected, include the
[routing requirements](../detached-dispatch/SKILL.md#route-through-beadrun)
at intake and check them again before launch. Classification alone never
authorizes dispatch. Do not add a queue label to a planning-only issue.

## Start selected work

An explicit research request authorizes research within its scope. To work an
issue in this session, claim it by the Beads rules and work directly by
default. For a useful native subtask, follow [delegate-step](../delegate-step/SKILL.md).
For an authorized coding CLI, follow [external-executors](../external-executors/SKILL.md).
For separate background work, follow [detached-dispatch](../detached-dispatch/SKILL.md).

## Rotating an autonomous session

Only the primary Project Manager rotates. During an authorized autonomous
run, checkpoint after an epic or a major decision. Prefer a fresh session
before a substantial new module, after a reported context compaction, or at
the next safe boundary when the host reports 20% or less context remaining.
If no reliable meter is available, use milestones and actual compaction
signals. Never infer remaining context from time or cumulative token usage.
These checks run during active turns. A skill cannot wake an idle host.

Rotate only if authorized work remains and no stop condition applies. Stop
when done, when the owner pauses the run, or when progress requires an owner
decision. A status or planning request alone never authorizes execution.

1. Record decisions in their owning documents and progress in the project's
   task system. Prepare a short handoff with a unique checkpoint ID, project
   and checkout, authorized scope, constraints, stop conditions, verified
   results, open questions, active workers and claims, and the next action.
   Use links and task IDs. Follow local handoff rules for your own claims.
   Leave active workers and their claims intact.
2. Pause edits and dispatch before transferring control. With the owner's
   explicit permission to create fresh chats for this run, use the host's
   fresh-session tool in the same project, environment and checkout. Reuse
   that permission within its scope where the host permits. In Codex Desktop
   use `create_thread` when available. In Claude use an equivalent fresh
   session only if supported. Send the handoff without copying or forking
   the conversation.
3. Tell the successor to read the local Project Manager skill, including
   these rotation rules, verify the checkout, task state, active runs and
   remaining scope, then continue without duplicating work. Never expand
   authorization through a handoff.
4. Verify the successor's identity, target and submitted handoff, then end
   management in the old session. If creation is ambiguous, keep dispatch
   paused and reconcile the checkpoint ID before retrying. Report unresolved
   transfers. If creation is unavailable or unauthorized, keep the handoff
   ready and continue in the current session while safe and authorized.

## Status

On request, query Beads for current work, upcoming priorities, and ready work.
Check dependency blockers (`bd blocked`), open questions (`bd gate list`, with
the issue each one blocks), and explicit blockers (`bd list --status blocked`).
Report pending reviews and recorded reasons for failures. Use `bd stats` if
counts are useful. Keep lists bounded, deduplicate by ID, include owners
where useful, and open individual issues only to explain a blocker or next action.
When the user answers a question, record the answer and resolve the gate by the
[gate rules](../beads-tasks/gates.md). Indicate when results are partial or
sync is unverified. Keep the overview in the reply.
