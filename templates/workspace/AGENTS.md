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

Use the recorded language for all user-facing replies and updates. In the
session handling the user directly, infer it from their first prompt if unset
and record it here. Update the entry when the user asks to change their reply
language. Apply one-off requests only to the requested reply or task.

An `AWP_ROLE=delegate` marker in the task or environment identifies a delegated
session. Follow the handoff. Only the session handling the user's request
directly may discover or launch other coding CLIs.

Use the local rules for this initialized workspace. When asked to update AWP,
read `protocol/update.md` from the owner-selected target source.
