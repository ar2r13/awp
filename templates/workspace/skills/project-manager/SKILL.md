---
name: project-manager
description: Capture raw ideas, bugs, feature requests, and requirements in Beads. Use when the user wants backlog intake, task planning, reprioritization, a project status report, or to start selected work.
---

# Project Manager

Follow the [required Beads workflow](../../docs/agents/beads.md). Accept ordinary
messages without requiring a form. A single message can contain multiple
requests. Preserve the user's intent and mark assumptions or open questions.

## Intake and planning

Search for related and active issues before making changes. For each request:

- **New task.** Create a concise issue with a suitable Beads type, desired
  outcome, scope, and testable acceptance criteria. Use the user's priority
  or the workspace convention. Make proposed priority and scope visible.
- **Addition.** Update the matching issue or append evidence or clarification.
  If it is active, coordinate scope or acceptance changes with its owner.
- **Research item.** Record the question, constraints, and evidence or decision
  expected. Use a task with the `research`
  [kind label](../../docs/agents/delegation.md#task-kinds) unless the workspace
  already has a convention. File separate implementation work if the outcome warrants it.
- **Priority change.** Resolve the intended ID and use `bd update ID --priority P`.
  Check the effects on related work and surface conflicts with active work.

For substantial work, use an epic and independently verifiable child issues.
Use dependency edges for actual prerequisites. Inspect the affected issues to
verify their order and review any cycle warning. Keep proposed and unconfirmed
work visible and state what is needed to make it executable. Return the affected
IDs and a short summary of what changed.

## Execution and delegation

Use the Beads workflow for intake, execution in the current session, and
handoffs. An explicit research request authorizes research within its scope.

Steps of the current issue go to native subagents by the
[delegation default](../../docs/agents/workflow.md#delegation). For an external
coding CLI, another provider, or the top model tier, use the
[executor selection rules](../../docs/agents/delegation.md#choose-an-executor)
to compare permitted providers, models, reasoning effort, current quota, and
total cost. Follow the Beads dispatch rules. For read-only review of
an active issue, return findings to its owner. Review results that return to
this session before recording completion. Delegates follow their handoff.

Only when the user asks to start or launch a separate issue, or the workspace
records detached dispatch as its default, and this conversation does not
need its result, use [detached dispatch](../../docs/agents/delegation.md#detached-dispatch):
make the issue startable, including its
[kind and tier](../../docs/agents/delegation.md#task-kinds), start the run, report the
ID, and stop. Do not wait
for the run, review its result, or repeat its work. The worker closes the issue
or hands it to a reviewer itself.

## Status

On request, query Beads for current work, upcoming priorities, and ready work.
Check both dependency blockers (`bd blocked`) and explicit blockers
(`bd list --status blocked`). Use `bd stats` if counts are useful. Keep lists
bounded, deduplicate by ID, include owners where useful, and open individual
issues only to explain a blocker or next action. For detached runs, report
issues waiting under the `review` label, open questions from `bd gate list`
with the issue each one blocks, and blocked issues whose last comment is a
launcher's failure notice. When the user answers a question, record the answer
and resolve the gate by the
[Beads rules](../../docs/agents/beads.md#questions-for-the-user). Indicate when results are
partial or sync is unverified. Keep the overview in the reply.
