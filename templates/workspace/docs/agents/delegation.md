# Bounded delegation

Delegate a step whenever a brief for it costs less than doing it, whether the
steps run one after another or in parallel. When to delegate, what stays in the
primary session, and which model tier a step gets are in the
[working rules](workflow.md#delegation).

Native subagents of the session's own tool on the lower and middle model tiers
are permitted by default in every AWP workspace; the user narrows this only in
the current prompt or with an explicit restriction saved in
`.local/agents/delegation.md`, and a missing file is no restriction. For these
subagents, skip "Set up delegation once" and the quota checks below: start the
prompt with the role marker and `Remaining native depth: 0`, name the model,
give the brief, and record the model in one task comment as described under
"Dispatch and review". The setup, saved permissions, and quota checks apply to
external coding CLIs, other providers, and the top model tier. Read the rest of
this guide before using those, or when the user asks to configure delegation.

## Session roles

The session handling the user's request directly is the orchestrator. Start
every child's task prompt with `AWP_ROLE=delegate`, including for native
subagents. For a CLI child, also set `AWP_ROLE=delegate` in the child process
environment where supported. A delegate marker in either place takes precedence
over shared workspace instructions that invite delegation. A delegate never
discovers or launches another coding CLI, even from the same workspace. Keep
executor selection and cross-provider launches in the orchestrator. A delegate
that needs another provider returns the request to the orchestrator.

## Set up delegation once

When an external executor or the top tier first looks worthwhile, or the user
asks to set up delegation, check the
saved inventory for the intended environment. If there is none, ask whether you
may look for installed coding agents and available models and save the results
for reuse. If the user declines, continue directly. Skip this setup at bootstrap.

After approval, inspect native agent tools exposed by the session. For local
executors, check `PATH` with `command -v` and look in standard application, user
bin, and package-manager install locations for the OS. Look for known tools such
as `codex`, `claude`, and `gemini` and recognize other coding-agent launchers in
those locations. The user may supply another name or path. Use version and help
output, model pickers, and installed model runtimes' listing commands where
available. An installed CLI, an installed local model, and a provider model
available to the current account are distinct facts. Mark unknown availability
and show a configured default as such. Keep the scan read-only. Skip credentials,
unrelated files, installs, and test runs that could incur charges.

Save the short inventory in the user's private `~/.awp/executors.md`, grouped by
execution environment, with paths, versions, discovered models or defaults, and
the scan date. Reuse it across projects and sessions, including when the scan
finds nothing. Check native tools against the current session. Refresh the
inventory on request. If a selected executor stops working, check that executor only.

When setting permissions for the first time or at the user's request, show the
relevant executors and models together and ask which to allow and whether to
save that choice. For a saved choice, use the workspace's private
`.local/agents/delegation.md`. Record allowed executors, environments, model IDs
or explicitly allowed defaults, data, tools, and write scope, plus any effort,
spend, concurrency, or nesting limits the user sets. Keep both files free of
credentials. Inventory entries do not grant permission to delegate.

## Choose an executor

Apply the current prompt first. "Do not delegate" skips delegation and discovery
for the task. "Use only Claude with this model" limits the task to that choice
and can authorize it for this task. Saved workspace choices apply otherwise.
Save a new choice only when the user asks. Use existing tool permissions in
every case. Native subagents on the lower and middle tiers are authorized by
default (see above). If no other suitable choice is authorized, use such a
subagent or work in the primary session.

Compare direct work, native tools, and approved external executors. First
filter by task fit: required tools and context, ambiguity, consequences of
errors, and how easily the result can be verified. Pick the tier by the
[working rules](workflow.md#delegation); raise the tier or effort after a
failed verification. Among capable options, minimize expected total
cost, including context, reasoning, verification, retries, and coordination.
Choose an explicit model and supported effort where the executor exposes both.

For external executors, other providers, and the top tier, check fresh, read-only quota information for shortlisted
candidates when available through the approved environment. Match it to the
actual provider, account or workspace, billing mode, and model bucket. Check
all applicable windows (including five-hour and weekly limits), reset times,
and the effect of parallel runs sharing the same allowance. For API billing,
check available spend budget and rate limits. Treat subscription headroom
and API spend as separate signals. Usage percentages do not translate into
an exact token budget for a task.

Use existing [Claude Code status line data](https://code.claude.com/docs/en/statusline#available-data)
or [Codex usage status](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
when accessible. An approved Codex App Server client can read subscription
limits via [`account/rateLimits/read`](https://learn.chatgpt.com/docs/app-server).
Treat missing, stale, or mismatched quota and pricing as unknown. Use
documented sources or a current user-provided reading. Skip paid probes and
keep live account usage out of saved executor inventory and Beads.

Prefer a capable option with enough observed headroom to finish and verify.
When headroom is low or unknown, use another permitted, capable option with
verified capacity or bound the run to a checkpoint. Honor hard spend limits
through executor controls. If no capable option fits, report the limiting
window and reset time if known. On a limit error, confirm the previous run
has stopped, then follow the [Beads handoff rules](beads.md#hand-off-and-resume)
and continue from the checkpoint with an authorized executor or after reset.
Keep paid overflow, credit purchases, billing-mode changes, and automatic
fallbacks within the user's authorization.

## Dispatch and review

- A native subagent on the lower or middle tier that does a step of the
  orchestrator's claimed issue works under that issue: the orchestrator keeps
  the claim and adds one comment naming the subagent's model, effort, and step.
  The bullets below otherwise apply to every child.
- Give each child a unique task ID (for a step of the orchestrator's issue,
  its ID and a step label), goal, relevant project rules and sources,
  allowed tools and edit scope, expected result, and verification criteria.
  For a separate issue, follow the [Beads dispatch rules](beads.md): the worker
  claims its own issue. Record the chosen provider, model, effort, and a brief
  reason for the choice in a Beads comment. The worker records the settings
  actually used.
  Read-only review of an active issue returns findings to its owner.
  Include the applicable documentation language and effective `Reply language`
  in each handoff. Delegates use the reply language for user-facing output and
  pass both language requirements on in any authorized nested handoff.
  Share the minimum context with the approved provider and environment. Include
  the revision and file mapping for remote work and verify any returned patch
  against the intended base. Keep credentials and unrelated workspace data out
  of handoffs. Use the narrowest available permissions and sandbox.
- Give independent tasks separate owners and run them in parallel only when
  worthwhile. Read [collaboration.md](collaboration.md) before concurrent edits.
  Use disjoint write scopes or existing branch/worktree isolation. When scopes
  overlap, sequence the edits or assign one child a read-only review.
- Put the role marker and `Remaining native depth: 0` in each handoff by
  default. Use native nesting only when useful, authorized, and supported.
  Set finite depth and run limits and pass ancestor task IDs and goals, the
  remaining native depth, and a share of the remaining runs and budget. Each
  hop reduces the depth and passes on the delegate role. Native children may
  only take smaller, distinct subtasks. Use native tool restrictions where
  supported to disable delegation in leaf sessions. The orchestrator owns the
  total allocation across concurrent branches.
- Track each run until it completes, fails, or is stopped. Check its status and
  edits before retrying. Stop a stalled run before reassigning its write scope.
  Collect a concise result, evidence, checks, and unresolved issues. Verify
  consequential claims and changes before integrating them. Avoid repeating the
  delegated investigation in the primary session.

## Existing CLI entry points

An orchestrator can invoke another provider's CLI when permitted. Claude Code
can launch `codex exec` or use OpenAI's [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc)
with `/codex:rescue --fresh --model MODEL --effort EFFORT` for a new bounded
handoff. Codex can launch `claude -p`. Use the installed version's help to
check model, effort, and tool controls. Pass the Beads ID and bounded prompt
with the delegate marker. Use a launch route only if it preserves the
approved permissions, billing mode, and role guard. Keep handoffs scoped to
the issue and its relevant files. [Codex CLI](https://learn.chatgpt.com/docs/non-interactive-mode)
[Claude Code CLI](https://code.claude.com/docs/en/cli-reference)
