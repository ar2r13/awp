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

Add `needs-review` only where a mistake is costly or the criteria cannot be
checked mechanically: module boundaries, public interfaces, data migrations,
security-sensitive code. Choose a qualified independent reviewer within the
authorized scope. Routine work closes on the worker's own checks.

## Start the run

Prefer an independent native session in the intended workspace. Give it the
issue ID, role, and scope. Keep explicitly authorized direct CLI routes
available under [external-executors](../external-executors/SKILL.md). For a
detached CLI, use a process that outlives this session and log under `.local/`.
Start the prompt with `AWP_ROLE=worker` or `AWP_ROLE=reviewer` instead of the
delegate marker, then give the issue ID and workspace path.

Use a launcher's own skill only when the user or workspace selects that
integration. It grants no additional permissions. Check workspace, tool,
and Beads access for the selected route. Confirm the start before reporting
it. If no route works, leave a handoff on the issue and report the blocker.
