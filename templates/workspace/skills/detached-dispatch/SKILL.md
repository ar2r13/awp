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
issues. Never start one on your own initiative. Steps whose result this
conversation needs go through [delegate-step](../delegate-step/SKILL.md).

- Started with `AWP_ROLE=worker`: follow [worker.md](worker.md).
- Started with `AWP_ROLE=reviewer`: follow [reviewer.md](reviewer.md).

## Make the issue startable

The issue carries, in English:

- the outcome and constraints the user stated, quoting their wording where it
  matters;
- the project documentation language and the user's `Reply language`;
- acceptance criteria the worker can check itself, with a command or
  observation for each where one exists; `bd lint ID` must pass;
- a `module:NAME` label for each module it changes. Two issues with the same
  module label do not run at the same time; an issue that reshapes a module
  blocks the others in it with `bd dep add`;
- its kind and tier, below;
- for costly mistakes, the `needs-review` label and `review_executor` metadata.

Do not paste files or research into the issue; the worker has the same code
and documents.

## Kind and tier

Kind, one label; none means implementation from a settled description:

- `research`: finding and weighing information, with a written answer.
- `design`: interface design, layouts, and mockups.
- `open-ended`: the approach itself has to be found. Needs `top`; record why.

Tier, on the scale in [delegate-step](../delegate-step/SKILL.md#the-tier):
`work` is the default; `fast` when the issue already settles what to change,
where, and how to check it; `top` for `open-ended` work or when the user asks.
Record a tier other than `work` in `dispatch_tier` metadata. Never raise
reasoning effort above what the user's saved profiles set.

Which provider and model fill each tier is the user's choice: read it from
`.local/agents/delegation.md`, then `~/.awp/executors.md`; with nothing saved,
choose by [external-executors](../external-executors/SKILL.md).

## Review

Add `needs-review` only where a mistake is costly or the criteria cannot be
checked mechanically: module boundaries, public interfaces, data migrations,
security-sensitive code. Set `review_executor` metadata to the executor and
model that should review, at or above the worker's tier and preferably from
another provider. Routine work closes on the worker's own checks.

## Start the run

If `.local/agents/delegation.md` records a launcher, run its command and add
its queue label (`dispatch` unless it says otherwise). Set the kind and tier
and leave `dispatch_executor` unset so the launcher picks; set it only when the
user names an executor. The launcher claims the issue for the run, renews the
lease, and reports failures in the issue.

Without a launcher, start the permitted CLI yourself as a process that outlives
this session, with output going to a log under `.local/` and not back to you.
Its prompt starts with `AWP_ROLE=worker`, the issue ID, and the workspace path.

An issue waiting under the `review` label is started the same way with
`AWP_ROLE=reviewer`, on the executor named in `review_executor`. Without a
launcher, nothing starts it automatically; the Project Manager status report
lists it for the user.

If the right executor for a kind cannot run detached, for example because it
needs a tool only an interactive session has, do that work in an interactive
session instead.
