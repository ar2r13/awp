# {{PROJECT_NAME}}

Status: INITIALIZED
Protocol: AWP 0.1
Protocol source: {{EXACT_PROTOCOL_BASE}}

{{ONE_SENTENCE_PROJECT_PURPOSE}}

Read the target module's `AGENTS.md` before changing it. Use the
[documentation map](docs/index.md) when you need to find project context, and the
[working rules](docs/agents/workflow.md) for guidance relevant to the task.

Before starting or resuming project work, follow the
[required Beads workflow](docs/agents/beads.md).
For ideas, backlog changes, planning, or status, use the
[Project Manager skill](skills/project-manager/SKILL.md).

{{MODULE_LINKS_WITH_ONE_LINE_RESPONSIBILITIES}}

Use confirmed requirements; keep proposals and unknowns explicit. Follow existing
style and make focused changes. Preserve other agents' and the user's work.
Keep durable knowledge in its owning document, not in a session log.
Agent-maintained context belongs at the workspace level, outside code repositories.
Keep module notes in workspace `docs/modules/<module>/`, not inside the module.

Default to English for project documentation, following any user requirement
or established convention for the intended readers.

Reply language: {{USER_REPLY_LANGUAGE}}

For replies and updates addressed to the user, use the language they request
for the reply or task, then any explicit ongoing reply preference, then the
language of the current request. Use the recorded language if the request's
language is unclear. If the entry is unset, record the language inferred from
the user's first clear prompt or their explicit ongoing preference. Update the
entry when the user changes their ongoing preference. Apply one-off requests
only to the requested reply or task.

Follow the [language rules for agent communication](docs/agents/delegation.md#language)
when coordinating work with other agents.

Delegate by default. In the session handling the user's request directly,
before each step of a task, ask whether a brief for it would be shorter than the
work: the spec exists or fits in a few lines, the files and the check can be
named, and the step does not need this conversation's context. If so, give the
step to a native subagent of this tool on the cheapest model that does it well,
naming the model, and do not do it yourself. Steps done one after another
qualify as much as parallel ones: the reason is the orchestrating model's token
cost, not speed. The test settles any doubt about whether to spawn. Native
subagents on the lower and middle model tiers need no permission, executor
inventory, or quota check. What stays in this session and which tier a step
gets are in the [working rules](docs/agents/workflow.md#delegation).

An `AWP_ROLE=delegate` marker in the task or environment identifies a delegated
session. Follow the handoff and do not delegate further unless it grants
remaining native depth. Only the session handling the user's request directly
may discover or launch other coding CLIs.

An `AWP_ROLE=worker` or `AWP_ROLE=reviewer` marker identifies a session started
on one Beads issue with nobody waiting for a reply. Follow the
[detached dispatch rules](docs/agents/delegation.md#detached-dispatch) and
report only in the issue.

Use the local rules for this initialized workspace. When asked to update AWP,
read `protocol/update.md` from the owner-selected target source.
