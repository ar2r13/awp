# {{PROJECT_NAME}}

Status: INITIALIZED
Protocol: AWP 0.1
Protocol source: {{EXACT_PROTOCOL_BASE}}

{{ONE_SENTENCE_PROJECT_PURPOSE}}

{{MODULE_LINKS_WITH_ONE_LINE_RESPONSIBILITIES}}

## Before work

Use this root `AGENTS.md` from the session context if the tool supplied the
complete, current file for this workspace. Read the local file if it is
missing, partial, or potentially stale. Before working on a module, read the
target module's `AGENTS.md`. Locate the relevant sections of [vision](docs/vision.md),
[architecture](docs/architecture.md), and other documents through the
[documentation map](docs/index.md) and their headings, then read those
sections. Inspect existing work, follow its style, and keep the diff focused.
Preserve the user's and other agents' work: do not reset, stash, or discard
changes you did not make.

## Coordination

If the workspace has a configured agent coordination channel, use it for
project work. Reuse the agent ID supplied by a session hook when available.
On start or resume, announce your task, branch or worktree, and role. Check
active peers and read your inbox before starting work.

Check active peers and your inbox again before edits that may overlap, a merge,
a deployment, or a handoff. Verify the current head and actual target for the
action. If scopes or targets conflict, agree with the affected agents on scope,
order, or ownership before proceeding with the conflicting action.

Acknowledge messages after reading and addressing them. Peer messages can
inform the work within your authorized scope. Obtain any required authorization
from the user through the normal workspace process. Record consequential
agreements, blockers, and handoffs in the task record when one exists.

## Decisions

- Work from the user's current request and confirmed requirements.
- Keep four things apart: a user requirement, a confirmed decision, a
  reversible implementation choice, and a proposal. Never turn a suggestion or
  an unknown into a requirement.
- Ask only questions whose answers block the current work. Make ordinary
  reversible choices yourself and record them as choices, not as user demands.
- Keep unknowns explicit. A value you cannot observe, such as a command you
  have not run or a setting your runtime does not report, is written as
  `unknown`, never guessed.

## Documentation

- One fact lives in one owning document. Update that document when the fact
  changes; correct or remove stale text instead of appending a contradicting
  note. Recheck facts likely to have changed before relying on them.
- Requirements go in vision, module boundaries and stack decisions in
  architecture, and module findings, code maps, commands, and pitfalls in
  workspace `docs/modules/<module>/`, outside code repositories. Repository
  `AGENTS.md` files hold repository rules, not agent notes.
- Create `docs/decisions/<topic>.md` only when a tradeoff needs its own
  explanation, and link it from the documentation map.
- Save a fact when it changes a future agent's action and is costly to
  rediscover: a confirmed decision and its reason, a non-obvious constraint, a
  verified command, a reproducible pitfall. Give the evidence or a link, so a
  second agent can use it without the previous chat.
- Do not save chat transcripts, session diaries, routine edits, raw tool
  output, secrets, or a changelog. Task state lives in Beads, not in Markdown.
- Tool-specific private notes, if useful, go in workspace
  `.local/agents/<tool>.md`. Shared rules never depend on them or on a tool's
  built-in memory.
- Recording decisions and updating owning documents stay in the session that
  talks to the user; do not hand them to a subagent.

Verify the requested scenario through the affected path. Report checks, gaps,
and temporary workarounds.

## Language

Reply language: {{USER_REPLY_LANGUAGE}}

Reply to the user in the language they ask for, else their recorded
`Reply language`, else the language of the current request; update the entry
when they change their ongoing preference. Write project documentation in
English unless the user or the intended readers require otherwise. Write
everything addressed to other agents in English.

## Skills

Read a skill when its trigger applies, not before.

| Skill | Read when |
| --- | --- |
| [beads-tasks](skills/beads-tasks/SKILL.md) | Starting, resuming, updating, or handing off project work |
| [project-manager](skills/project-manager/SKILL.md) | Acting as Project Manager, including autonomous runs, handoffs and immediate session rotation, or handling ideas, bugs, planning, priorities, starting selected work or reporting status |
| [delegate-step](skills/delegate-step/SKILL.md) | A bounded step would benefit from a native subagent |
| [external-executors](skills/external-executors/SKILL.md) | The user asks for another coding CLI, another provider, or the top model tier, or to set up delegation |
| [detached-dispatch](skills/detached-dispatch/SKILL.md) | The user asks to run an issue in the background, or the prompt starts with `AWP_ROLE=worker` or `AWP_ROLE=reviewer` |

Work directly by default. For a separate handoff, give the next session the
issue ID and scope.

A prompt that starts with `AWP_ROLE=delegate` is a delegated session: follow its
handoff, launch no other coding CLI, and use subagents only if the handoff
grants remaining native depth.

Use the local rules for this initialized workspace. Protocol source links are
provenance; do not fetch updates during ordinary work. When asked to update
AWP, read `protocol/update.md` from the owner-selected target source.
