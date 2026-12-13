---
name: project-manager
description: Capture raw ideas, bugs, feature requests, and requirements in Beads. Use when the user wants backlog intake, task planning, reprioritization, a project status report, or to start selected work.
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
