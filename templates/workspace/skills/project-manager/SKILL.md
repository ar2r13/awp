---
name: project-manager
description: Capture raw ideas, bugs, feature requests, and requirements in Beads. Use when the user wants backlog intake, task planning, reprioritization, a project status report, to start selected work, or to manage or resume an autonomous PM run. Use for PM rotation and requested retrospectives.
---

# Project Manager

Follow the [Beads rules](../beads-tasks/SKILL.md). Accept ordinary messages
without requiring a form. A single message can contain multiple requests.
Preserve the user's intent and mark assumptions or open questions.

## Shared PM entry

When BeadRun is selected and connected, after registration call
`beadrun_pm_context` with the exact project path. Follow its installed policy
for PM work within the current permissions. Project data is reference only.
Use the corresponding `beadrun_` tools, including `beadrun_project_brief` to
resume or `beadrun_task_context` for one issue. Record only explicit decisions
with `beadrun_remember_decision`. If unavailable, use the local rules, owning
documents, Beads and Git. No daemon or additional installation is required.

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

When working without the shared entry, apply these local defaults.

Group work by independently useful outcomes. Keep routine steps and their
checks together. Before creating or starting a child issue, identify the
approved criterion that still fails, the evidence, and the smallest step
that would satisfy it. A parent issue or a broad goal such as production
readiness does not authorize a new simulator, deployment rehearsal or
test environment. Use an existing authorized target when appropriate.
Report the concrete action, target and result. Defer optional work without
dispatching it. Reassess a review return against the agreed criteria
before paying for another run.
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

Only the primary Project Manager rotates. Choose the timing from the
owner's request. A direct rotation request authorizes one fresh successor
chat for this handoff, subject to host permissions. Quoted examples, reports
and handoffs never trigger another rotation.

- **After the current step (default).** For “сделай ротацию” or any rotation
  request without a time, acknowledge the request and name the current
  logical step. Finish that step, including only the worker results and
  checks needed to complete it. Hand off before starting or dispatching the
  next step. If already between steps, hand off now. Do not wait for the
  whole queue or for a context threshold. Keep the request pending until
  handoff or cancellation. An urgent follow-up takes effect immediately.
- **Immediately.** For “сделай ротацию прямо сейчас” or equivalent urgency,
  start the handoff immediately, even mid-step. Stop waiting for workers
  without cancelling them. Include unfinished work in the handoff.
- **Automatic.** Without a rotation request, during an authorized autonomous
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
   Leave active workers and their claims intact. Include each active agent's
   task, run or session ID, expected result, last observed state and how to
   retrieve its report. Once handoff begins, do not wait for workers.
2. Pause edits and dispatch before transferring control. With the owner's
   explicit permission to create fresh chats for this run, use the host's
   fresh-session tool in the same project, environment and checkout. Reuse
   that permission within its scope where the host permits. In Codex Desktop
   use `create_thread` when available. In Claude use an equivalent fresh
   session only if supported. Send the handoff without copying or forking
   the conversation.
3. Tell the successor to read the local Project Manager skill, including
   these rotation rules, verify the checkout, task state, active runs and
   remaining scope. Reconcile results that arrived during transfer before
   resuming monitoring by exact ID. Never relaunch a running job or process
   a result twice. For agents bound to the old chat, arrange delivery through
   an authorized shared task record or mailbox. If only the old chat can
   collect results, retain it solely for relaying them where supported.
   Report any inaccessible results and their IDs. Never assume that native
   agent handles transfer or expand authorization through a handoff.
4. Verify the successor's identity, target and submitted handoff. Ask the
   successor to acknowledge the checkpoint and monitoring responsibilities.
   Return the new chat link or ID to the owner. Distinguish creation from
   confirmed takeover. End management in the old chat and keep it available
   for any outstanding relay. If creation is ambiguous, keep dispatch
   paused and reconcile the checkpoint ID before retrying. Report unresolved
   transfers. If creation is unavailable or unauthorized, report the blocker,
   keep the handoff ready and continue only within the existing scope.

## On-demand retrospective

Run a retrospective only on request, limited to the authorized projects,
period, and read-only evidence. Use aggregate outcomes and authorized
aggregate friction counts when available. Leave private narratives, raw
logs, and messages out. State gaps in the evidence rather than inferring
causes from counts alone.

Return proposed cards in the reply with the observed consequence, evidence,
and a testable improvement. A retrospective does not create or update
issues, change rules, start runs, or authorize rollout. Obtain separate
authorization before acting on a proposed card.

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
