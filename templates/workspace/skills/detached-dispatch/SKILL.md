---
name: detached-dispatch
description: Start a separate Beads issue as a background run that reports only in the issue. Use when the user asks to run issues in the background, or when the workspace records detached dispatch as its default. A session started with AWP_ROLE=worker or AWP_ROLE=reviewer reads worker.md or reviewer.md instead.
---

# Detached dispatch

A detached run works one Beads issue with nobody waiting for its reply. The
issue is the whole brief and the only record. The session that starts the run
writes the issue, starts the run, tells the user the ID, and stops: it does not
wait, collect a report, or review the result. Any later session reads the
outcome from Beads.

Use it only when the user asks in the current prompt, or when
`.local/agents/delegation.md` records it as the workspace default for separate
issues. Never start one on your own initiative. Keep work this conversation
needs in the current session or use [delegate-step](../delegate-step/SKILL.md)
when useful.

- Started with `AWP_ROLE=worker`: follow [worker.md](worker.md).
- Started with `AWP_ROLE=reviewer`: follow [reviewer.md](reviewer.md).

## Make the issue startable

The issue carries, in English:

- the outcome and constraints the user stated, quoting their wording where it
  matters;
- the project documentation language and the user's `Reply language`;
- acceptance criteria the worker can check itself, with a command or
  observation for each where one exists; `bd lint ID` must pass;
- the edit scope and dependencies needed to avoid conflicting work;
- for work needing independent review, the `needs-review` label and checks
  expected from the reviewer.

Do not paste files or research into the issue; the worker has the same code
and documents.

## Review

Choose [self, focused, or full review](../beads-tasks/handoff.md#review-scope)
at intake and confirm it against the actual change. Add `needs-review` for
focused or full independent review and name the checks for a qualified
reviewer within the authorized scope. Routine work closes on the worker's
own checks.

## Route through BeadRun

When the user or workspace selects the Agent Workspace daemon (BeadRun)
for this run, use its optional skill to start the issue. Existing BeadRun
tool names and queue labels still apply. Let its router choose the executor, provider, model,
reasoning, and billing mode within the configured permissions. Pass an
override only when the user explicitly requests it. Leave
`dispatch_executor` and `review_executor` unset for automatic routing.

Record `complexity` and `risk` as `low`, `medium`, or `high` in Beads
metadata. Set `dispatch_tier` to `fast` for simple low-risk work, `work` for
ordinary work, or `top` for architecture or complex work. Money, security,
and irreversible changes have `risk=high` and require at least `work` for
implementation and independent `top` review. Set `independent_review` to a
boolean. When it is `true`, add the `needs-review` label and set `review_tier`
to `fast`, `work`, or `top` at or above the worker's tier.

For an authorized launch, use `beadrun_start_task` with the connected
project's absolute path and issue ID. Store the routing fields on the issue
or pass them to the tool. Omit `executor`, `provider`, `model`, and
`reasoning` for automatic selection. Check for old executor overrides on
existing issues. Preserve explicit owner choices and resolve unexpected
pins before launch. Do not start a second run if the first response is lost.

Keep `xhigh` out of automatic routing. If no eligible profile is available
at the required tier, keep that tier and report the blocker.

## Start the run

Without a selected launcher, prefer an independent native session in the
intended workspace. Give it the issue ID, role, and scope. Keep explicitly
authorized direct CLI routes available under
[external-executors](../external-executors/SKILL.md). For a detached CLI,
use a process that outlives this session and log under `.local/`.
Start the prompt with `AWP_ROLE=worker` or `AWP_ROLE=reviewer` instead of the
delegate marker, then give the issue ID and workspace path.

Use a launcher's own skill only when the user or workspace selects that
integration. It grants no additional permissions. Check workspace, tool,
and Beads access for the selected route. Confirm the start before reporting
it. If no route works, leave a handoff on the issue and report the blocker.
