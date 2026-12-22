---
name: external-executors
description: Find, permit, and choose another coding CLI, another provider, or the top model tier, and hand it a bounded step. Use only when the user asks for one of these or asks to set up delegation.
---

# External executors

Only the orchestrator, the session that talks to the user, discovers or
launches another coding CLI. A delegate, worker, or reviewer never does.

## Apply the current prompt first

"Do not delegate" skips delegation and discovery for the task. "Use only
Claude with this model" limits the task to that choice and authorizes it for
this task. Otherwise saved choices apply. Save a new choice only when the user
asks. Tool permissions apply in every case. If no suitable executor is
permitted, use a native subagent or work directly.

## Inventory, once

When an external executor first looks worthwhile, check the user's private
`~/.awp/executors.md` for the current environment. If there is none, ask
whether you may look for installed coding agents and models. If the user
declines, continue without them.

After approval, scan read-only: native agent tools of this session, `command -v`
for `codex`, `claude`, `gemini`, `agy`, or a name the user gives, standard
install locations, version and help output, and model listings. An installed
CLI, an installed local model, and a model available to the current account
are separate facts; mark what you could not confirm as `unknown`. Skip
credentials, installs, and anything that could incur charges.

Save a short inventory in `~/.awp/executors.md`, grouped by environment, with
paths, versions, models or defaults, and the scan date. Reuse it across
projects. Refresh it on request, or check one executor when it stops working.

## Permission

The inventory grants nothing. Show the relevant executors and models and ask
which to allow and whether to save the choice. A saved choice goes in the
workspace's private `.local/agents/delegation.md`: allowed executors,
environments, model IDs or explicitly allowed defaults, data, tools, write
scope, and any effort, spend, concurrency, or nesting limits. No credentials in
either file.

## Choose

Filter by fit first: required tools and context, ambiguity, cost of errors, and
how easily the result can be verified. Among capable options, pick the lowest
expected total cost, counting context, reasoning, verification, retries, and
coordination. Choose an explicit model and effort where the executor exposes
them.

Check quota only when you can read it, for example from Claude Code status line
data or Codex usage status, and only read-only. Treat missing or stale quota as
`unknown`; never run a paid probe. If headroom is low or unknown, prefer
another permitted option or bound the run to a checkpoint. On a limit error,
confirm the run stopped, hand off by the
[Beads rules](../beads-tasks/handoff.md), and continue later or with another
permitted executor. Paid overflow, credit purchases, and billing changes need
the user's authorization.

## Hand off

Use the brief from [delegate-step](../delegate-step/SKILL.md), with
`AWP_ROLE=delegate` also set in the child's environment where supported.
Record the chosen executor, model, effort, and a one-line reason in an issue
comment. Give the revision and file mapping for remote work, and verify a
returned patch against the intended base. Use the narrowest permissions and
sandbox available.

Known entry points; check the installed version's `--help` for model, effort,
and tool flags, and its current official documentation for behavior the help
does not settle:

- Claude Code can run `codex exec`, or use the Codex plugin for Claude Code
  with `/codex:rescue --fresh --model MODEL --effort EFFORT`.
- Codex can run `claude -p`.

Use a route only if it keeps the approved permissions, billing mode, and role
marker.
