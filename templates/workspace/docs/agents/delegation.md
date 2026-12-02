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

## Language

Write all communication between agents in English. This includes briefs,
prompts, progress updates, clarifications, questions, reviews, and reports for
native subagents, external delegates, detached workers and reviewers, and
authorized nested delegates. Use English for records written for other agents,
including Beads issue briefs, comments, handoff notes, and review findings.
Keep quoted user text, exact identifiers, and source material in their original
form where needed.

State the applicable project documentation language and the effective
user-facing `Reply language` separately in each handoff. Use the project
documentation language when editing its docs. Determine the effective
`Reply language` using the root `AGENTS.md` and use it for messages addressed
to the user. Delegates use the settings supplied in their handoff and pass
both on with any authorized nested handoff.

## Session roles

The session handling the user's request directly is the orchestrator. Start
every child's task prompt with `AWP_ROLE=delegate`, including for native
subagents. For a CLI child, also set `AWP_ROLE=delegate` in the child process
environment where supported. A delegate marker in either place takes precedence
over shared workspace instructions that invite delegation. A delegate never
discovers or launches another coding CLI, even from the same workspace. Keep
executor selection and cross-provider launches in the orchestrator. A delegate
that needs another provider returns the request to the orchestrator.

A session whose prompt starts with `AWP_ROLE=worker` or `AWP_ROLE=reviewer` was
started on one Beads issue with nobody waiting for its reply. It follows
[Detached dispatch](#detached-dispatch). It may hand steps of its issue to
native subagents as an orchestrator would, and it never launches another coding
CLI or another detached run.

## Set up delegation once

When an external executor or the top tier first looks worthwhile, or the user
asks to set up delegation, check the
saved inventory for the intended environment. If there is none, ask whether you
may look for installed coding agents and available models and save the results
for reuse. If the user declines, continue directly. Skip this setup at bootstrap.

After approval, inspect native agent tools exposed by the session. For local
executors, check `PATH` with `command -v` and look in standard application, user
bin, and package-manager install locations for the OS. Look for known tools such
as `codex`, `claude`, `gemini`, and `agy` and recognize other coding-agent launchers in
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
  Follow the [language rules](#language) for each handoff and subsequent
  communication.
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
- Track each run whose result returns to this session until it completes,
  fails, or is stopped. Check its status and
  edits before retrying. Stop a stalled run before reassigning its write scope.
  Collect a concise result, evidence, checks, and unresolved issues. Verify
  consequential claims and changes before integrating them. Avoid repeating the
  delegated investigation in the primary session. A
  [detached run](#detached-dispatch) is not tracked or reviewed by the session
  that started it.

## Detached dispatch

Detached dispatch is opt-in. Use it only when the user asks for it in the
current prompt (to start or launch issues, run them in the background, or hand
them to a detached worker), or when `.local/agents/delegation.md` records it as
the workspace default for separate issues. Otherwise do the work in this
session and delegate steps to native subagents as usual; never start a
detached run on your own initiative.

It suits a separate issue whose result this conversation does not need.
The issue is the whole brief and the only record. The session that starts the
run writes the issue, starts the executor, tells the user the ID, and is done:
it does not wait, collect a report, or review the result. Any later session
reads the outcome from Beads. This avoids a cheaper orchestrator spending
tokens to supervise and second-guess a stronger executor.

Steps of the orchestrator's own issue and anything the conversation needs back
still go to native subagents under "Dispatch and review".

### Make the issue startable

Before starting a run, the issue carries:

- the outcome and constraints the user stated, preserving their exact wording
  when needed under the [language rules](#language);
- the project documentation language and effective `Reply language` for both
  the worker and any later reviewer;
- acceptance criteria the worker can check itself, with the command or
  observation for each where one exists. `bd lint ID` must pass: it reports a
  missing acceptance criteria section, not the quality of the criteria;
- a `module:NAME` label for each module it changes. Two issues sharing a module
  label are not run at the same time. An issue that reshapes a module blocks
  the others in it with `bd dep add`;
- its kind, by the [task kinds](#task-kinds) below;
- for work that needs a second look, the `needs-review` label and
  `review_executor` metadata.

Leave the rest of the context to the worker: it has the same code and
documents and gathers what it needs. Do not paste files or research into the
issue.

Add `needs-review` only where a mistake is costly or the acceptance criteria
cannot be checked mechanically: changes to module boundaries or public
interfaces, data migrations, and security-sensitive code. Give the review to a
model at or above the worker's tier, preferably from another provider. Routine
work closes on the worker's own checks.

### Task kinds

The kind of a detached issue decides which executors suit it. Mark it with one
label; an issue with none is implementation work.

- `research`: finding and weighing information, with a written answer.
- `design`: interface design, layouts, and mockups.
- `open-ended`: unclear or exploratory work where the approach itself has to
  be found. Use it only when the task warrants a top-tier model, and record
  the reason in the issue.
- no kind label: implementation from a settled description.

Detached issues are sized by model tier, not by model:

- `top`: the strongest model each provider offers. For `open-ended` work, or
  when the user asks for it.
- `work`: the main model one step below the top. The default.
- `fast`: a quicker, cheaper model. For implementation whose description
  already settles what to change, where, and how to check it.

For an issue with no kind label, judge the tier from how complete the issue
and the available documentation are: the more is left for the worker to work
out, the higher the tier. Record a tier other than `work` in `dispatch_tier`
metadata. Never raise reasoning effort above the level the user's saved
profiles set.

Which providers and models fill each tier, and which provider each kind
prefers, is the user's choice, not a project rule. Read it from
`.local/agents/delegation.md`, then from the user's private
`~/.awp/executors.md`. Record a preference there when the user asks to save
one. With no preference saved, use [Choose an executor](#choose-an-executor).

If a launcher routes by these labels, set the kind and tier and leave
`dispatch_executor` unset so the launcher picks and balances executors. Set
`dispatch_executor` only when the user names an executor for this issue, or
when there is no launcher. If the preferred executor for a kind cannot run
detached, for example because it needs a tool only an interactive session has,
do that work in an interactive session instead.

These preferences apply to detached runs. Native subagents keep the tiers in
the [working rules](workflow.md#delegation).

### Start the run

A launcher is an optional program outside AWP that starts and supervises
detached runs. If `.local/agents/delegation.md` records one, use its command
and add its queue label (`dispatch` by default) so its watchdog can restart the
issue. A profile the user configured in the launcher is their permission for
that executor and model. A launcher that fits AWP:

- claims the issue under a new session ID, exports it to the executor as
  `BEADS_ACTOR`, and writes `awp_last_executor`;
- renews the lease while the executor's process is alive and stops the process
  on a timeout;
- if the process ends with the issue still claimed, comments with the exit
  status and log location and releases the claim;
- waits between retries and sets the issue to `blocked` after repeated failed
  runs.

Without a launcher, start the permitted CLI yourself as a process that outlives
this session, with output sent to a log file under `.local/` and not returned
to you. Start its prompt with `AWP_ROLE=worker`, the issue ID, and the workspace
path. Use the issue's brief and language settings for the handoff. The worker
then claims the issue and renews its own lease by the
[Beads rules](beads.md#start-update-and-finish). A run that dies leaves a lease
that expires; any session can pick the issue up with the
[resume rules](beads.md#hand-off-and-resume).

### Worker

- Read `bd show ID` and its comments, then the documents and code the work
  needs. If `BEADS_ACTOR` is set and `bd show ID` reports its value as the
  assignee, it is your session ID and a launcher holds the claim for you: do
  not claim or renew. Otherwise claim and renew as usual.
- Do not ask the session that filed the issue for clarification; nobody is
  there. Make reasonable reversible choices and record them. For a decision
  only the user can make, park it on a gate as
  [Questions for the user](beads.md#questions-for-the-user) describes, and
  stop. The issue keeps its queue label and becomes ready again when the gate
  is resolved.
- Comment as the [Beads rules](beads.md#start-update-and-finish) describe, so
  that a different agent could continue from the issue alone if this run stops.
- When every acceptance criterion is verified, record the checks and results.
  Without `needs-review`, close the issue. With it, add the `review` label,
  remove `dispatch` if present, and release the claim with the planned-handoff
  command.
- Write no final report beyond the issue.

### Reviewer

A session started with `AWP_ROLE=reviewer` on an issue labelled `review` checks
the recorded work against the acceptance criteria. Use the issue's language
settings when handing it to the reviewer. The reviewer does not edit project
files. It records findings in a comment. If the work passes, it removes the
`review` and `needs-review` labels and closes the issue. If not, it records
what must change, removes `review`, adds `dispatch` if a launcher queue is in
use, and releases the claim.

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
