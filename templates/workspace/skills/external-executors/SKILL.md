---
name: external-executors
description: Delegate to another coding CLI, provider or the top model tier. Agent Workspace is the default route and owns the limits; a direct CLI launch needs the user's explicit words. Read before launching codex, claude, agy, gemini or another agent CLI, and when the user asks for another model or a second opinion.
---

# External executors

Only the orchestrator, the session that talks to the user, delegates to another
coding CLI or provider. A delegate, worker, or reviewer never does. Native
subagents of your own tool follow [delegate-step](../delegate-step/SKILL.md).

## Order

1. **Agent Workspace by default** (AWD, also called BeadRun). It checks the
   user's limits and enabled providers, and shows the run to the user. Start
   whatever it allows.
2. **Directly from the shell only when the user explicitly says so** in the
   current conversation: to bypass Agent Workspace, or to run the CLI directly.
   This covers the named task, not later ones.

These are not permission for a direct launch:

- "Use all resources", "do it the most efficient way", or a similar general
  grant. It lets you choose among the routes Agent Workspace allows.
- "Use Codex", "ask GPT", or another named model. That names the executor;
  the route is still Agent Workspace.
- A saved choice in `.local/agents/delegation.md`, or an installed CLI or
  skill. It says what may be used, not that limits may be skipped.

If Agent Workspace is unavailable, does not serve this workspace, or refuses
the start because of a limit, a disabled provider or a pause, do not switch to
a direct launch yourself. Tell the user the reason and offer the choices: wait,
another permitted model, native subagents or this session, or a direct launch
on their word. During a release hold or pause follow the notice it gives.

"Do not delegate" skips delegation for the task.

## Through Agent Workspace

Read limits with `beadrun_limits` and available models with `beadrun_catalog`.
Every start needs an issue, so create a small one for a second opinion or a
review, with `task_kind` `research` or `analysis` when it changes no files.
Start it with `beadrun_start_task` and let the router choose the model and
billing unless the user named one. Follow
[detached-dispatch](../detached-dispatch/SKILL.md) for metadata and waiting.

## Choose

Filter by fit first: required tools and context, ambiguity, cost of errors, and
how easily the result can be verified. Among capable options, pick the lowest
expected total cost, counting context, reasoning, verification, retries, and
coordination. Treat missing or stale quota as `unknown`; never run a paid
probe. Paid overflow, credit purchases, and billing changes need the user's
authorization.

## Direct launch

Before the launch, read the remaining quota in Agent Workspace if it answers.
Name the model, effort and remaining quota (or `unknown`) to the user. If
little is left, say so and wait for their answer. A direct run is not counted
or stopped by Agent Workspace, so keep it to one bounded step.

Use the brief from [delegate-step](../delegate-step/SKILL.md) and set
`AWP_ROLE=delegate` in the child's environment. Always pass the model and
effort explicitly, use the narrowest permissions, and detach stdin or the CLI
may wait for input. Read-only forms:

```sh
codex exec -C DIR -s read-only -m MODEL -c model_reasoning_effort=EFFORT -o OUT.md "PROMPT" </dev/null
claude -p "PROMPT" --model MODEL --effort EFFORT --permission-mode plan --output-format json </dev/null
agy -p "PROMPT" --model MODEL --effort EFFORT --mode plan --sandbox --output-format json </dev/null
```

`claude` and `agy` work in the current directory. In Claude Code use the
`codex` skill for Codex when installed: its wrapper finds the current binary.
If a flag is rejected, check the installed version's `--help`, then its current
official documentation. Do not guess flags.

On a limit error, confirm the run stopped, hand off by the
[Beads rules](../beads-tasks/handoff.md), and tell the user. Verify the result
and any patch yourself. Record the executor, model, effort and the user's
request for a direct launch in an issue comment when the work has an issue.
