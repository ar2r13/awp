---
name: detached-dispatch
description: Start a separate Beads issue as a background run that reports only in the issue. Use when the user asks to run issues in the background, or when the workspace records detached dispatch as its default. A session started with AWP_ROLE=worker or AWP_ROLE=reviewer reads worker.md or reviewer.md instead.
---

# Detached dispatch

A detached run works one Beads issue. For a launch-only request, confirm
the actual state, report the issue ID and stop. If the user asks to monitor
or finish the work, follow it through the requested outcome. Workers and
reviewers always report in the issue.

Use it only when the user asks in the current prompt, or when
`.local/agents/delegation.md` records it as the workspace default for separate
issues. Never start one on your own initiative. For steps of this session's
issue, use [delegate-step](../delegate-step/SKILL.md) when useful.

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

When selected, use the installed BeadRun skill and current tool schema.
Find existing work with `beadrun_list_tasks` or Beads. Leave the issue open
and unassigned for the launcher. Check dependencies, gates, active runs
and edit scope. Use `worktree` for a selected linked checkout. Only add
workspace-relative `path:` labels when the entire edit scope is known.
Keep the checkout through review. A manual start needs no queue label.
Adding `dispatch` or `review` in automatic mode can launch work immediately.
Never use a workspace-wide `tick` to start one issue.

Record `complexity` and `risk` as `low`, `medium`, or `high` in Beads
metadata. Classify the change this issue asks for, never the project
domain, the words in the title, its size or urgency. Risk answers one
question: if the worker gets this wrong and it is merged, what is the
worst that realistically happens before someone notices, and does a revert
fix it? `high` when money, access, secrets or stored data can be lost,
exposed or misdirected, or a revert cannot undo the effect; give
`risk_reason` as "If <defect>, then <loss or exposure>". `medium` when users
or other modules see wrong behaviour until a revert restores everything.
`low` when nothing outside the task breaks: a report, a test, a document,
a visual change, a tool. When unsure choose `medium` and say what is
unknown; the worker or reviewer raises it on evidence. Complexity is
separate: `low` for a known pattern in one place, `medium` for local
decisions in one module, `high` for cross-module design or unclear
requirements. Split the sensitive core from surrounding work so only the
core is high. If more than about a third of a batch is high, recheck it.
Leave `dispatch_tier` unset unless the owner asked for a tier. High risk
gets an independent `top` review. An installed dispatcher's own
classification skill takes precedence over this summary. Set
`independent_review` to a boolean. When it is `true`, add the `needs-review` label. Choose `review_tier`
from `fast`, `work`, or `top` by review scope and risk independently of the
worker. Prefer one review per completed result. Preserve owner requirements
and high-risk gates.

For an authorized start use `beadrun_start_task` with absolute `project`
and `issue`, or `awd --workspace PATH run ID --json`. Let the router choose
executor, provider, model, reasoning and billing. Resolve stale pins first.
Honor scoped owner choices. Otherwise specify a model only if permitted
and a concrete need cannot be expressed by tier or risk, such as reproducing
a model-specific failure. Record the issue, stage and reason before launch.
Set only the required fields. Preserve billing restrictions and review.
Keep `dispatch_executor` and `review_executor` unset for automatic routing.
Check `beadrun_catalog` and freshness of `beadrun_limits` for availability.
Keep `xhigh` out of automatic routing. Report a blocked tier without lowering it.

Check the installed launcher's handoff behavior before enabling follow-through.
A review request alone does not authorize automatic corrections. Use an
explicitly permitted review policy when available. Keep one-run exceptions
to a single run. Preserve release gates.

- `queued: true` means waiting. Check `pending_runs` in `beadrun_task_detail`
  and look for the eventual session, including after a lost response. Never
  duplicate a pending or active start.
- When monitoring, use `beadrun_wait_for_run` for one session or
  `beadrun_wait_for_event` for the issue across sessions, advancing the
  returned cursor from the launch response. Continue on timeout. Verify
  final issue state, evidence, review and blockers after a handoff.
  CLI equivalents under `awd --workspace PATH` are `wait --session SESSION`
  and `events ID --cursor N --once`. Verify results even on exit code zero.
- Use `beadrun_comment` for progress and `beadrun_answer` with the exact
  human gate and user's answer for a decision that may resume work.
  For an authorized cancellation use `beadrun_stop_task` and verify release.
  Before retrying, inspect partial edits and the failed attempt. An exact
  retry reuses that attempt's model and parameters.

## Start the run

Without a selected launcher, prefer an independent native session in the
intended workspace. Give it the issue ID, role, and scope. Launch a CLI
directly only when the user explicitly asks for it, by the
[external-executors](../external-executors/SKILL.md) order. For a detached CLI,
use a process that outlives this session and log under `.local/`.
Start the prompt with `AWP_ROLE=worker` or `AWP_ROLE=reviewer` instead of the
delegate marker, then give the issue ID and workspace path.

Check workspace, tool and Beads access for the selected route. If no route
works, leave a handoff on the issue and report the blocker.
