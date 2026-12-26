# Initialize a workspace

Read [trust.md](trust.md) first. Paths below are relative to the selected protocol
base. Template braces are instructions to fill, not text to leave in the output.
Default to English for project documentation, following any user requirement
or established convention for the intended readers. Preserve the original brief
in its supplied language.

## 1. Understand the project

Inspect the current folder and existing instructions before writing anything.
Reuse `docs/brief.md` on retry and apply the user's current instructions. Ask for
the project description only if neither the saved brief nor the conversation
provides it.

Separate explicit requirements, confirmed decisions, proposed decisions, and open
questions. Keep the original product brief in `docs/brief.md`, excluding secrets
and unrelated conversation. Do not turn suggestions or unknowns into requirements.
Ask only questions whose answers block the current work. Ordinary reversible
implementation choices may be made and recorded as such, not as user demands.

## 2. Choose only necessary modules

Read [profiles/index.md](../profiles/index.md), then only relevant profiles.
Reuse existing names, code, repositories, standards, and documentation. Explicit
user stack choices win. Use a documented profile fallback only when applicable;
otherwise leave undecided choices open. Do not copy a stack from an example.

If the user supplies existing standards or context, read [context.md](context.md)
and route only applicable material into the selected modules.

The root is a workspace; modules can be independent Git repositories. Create only
needed module folders. Keep agent-maintained context outside code repositories,
in workspace `docs/` or workspace `.local/agents/`. If the selected folder is a
code repository, resolve an external workspace location before writing context;
do not move existing code. Keep the root entry, module instructions, skills,
memory, agent harnesses and process files in the external workspace. Never write
them or symlink them into a code checkout. If the workspace uses Git, exclude
module checkouts, local state and secrets. Use only an owner-controlled private
remote for workspace material when publication is authorized.
Do not initialize Git, nested repositories, dependencies,
or application scaffolding solely to make the documentation look complete.
If application implementation was also requested, continue it after bootstrap.
Do not add an architecture approval gate unless the user requires one.

## 3. Materialize local instructions

Use these source files and destinations:

| Source | Workspace destination |
| --- | --- |
| `templates/workspace/docs/index.md` | `docs/index.md` |
| `templates/workspace/docs/vision.md` | `docs/vision.md` |
| `templates/workspace/docs/architecture.md` | `docs/architecture.md` |
| `templates/workspace/docs/brief.md` + user's description | `docs/brief.md` |
| `templates/workspace/skills/beads-tasks/SKILL.md` | `skills/beads-tasks/SKILL.md` |
| `templates/workspace/skills/beads-tasks/gates.md` | `skills/beads-tasks/gates.md` |
| `templates/workspace/skills/beads-tasks/handoff.md` | `skills/beads-tasks/handoff.md` |
| `templates/workspace/skills/beads-tasks/setup.md` | `skills/beads-tasks/setup.md` |
| `templates/workspace/skills/delegate-step/SKILL.md` | `skills/delegate-step/SKILL.md` |
| `templates/workspace/skills/design-implement/SKILL.md` | `skills/design-implement/SKILL.md` |
| `templates/workspace/skills/detached-dispatch/SKILL.md` | `skills/detached-dispatch/SKILL.md` |
| `templates/workspace/skills/detached-dispatch/reviewer.md` | `skills/detached-dispatch/reviewer.md` |
| `templates/workspace/skills/detached-dispatch/worker.md` | `skills/detached-dispatch/worker.md` |
| `templates/workspace/skills/external-executors/SKILL.md` | `skills/external-executors/SKILL.md` |
| `templates/workspace/skills/project-manager/SKILL.md` | `skills/project-manager/SKILL.md` |
| `templates/module/AGENTS.md` | `docs/modules/<module>/AGENTS.md` for each selected module |
| `templates/workspace/AGENTS.md` | Root `AGENTS.md`, written when workspace setup is complete |

Fill templates with the actual project context and remove unused sections and
unresolved braces. Set `Reply language` in the root entry from the user's first
prompt or their latest explicit ongoing preference. Leave the field empty if
the language is unclear. Copy the skills as written where absent;
their relative links are designed for their destination. The root `AGENTS.md`
routes to them through its skills table. If the owner wants a tool to discover
them natively (Claude Code reads `.claude/skills/`), link that folder to
`skills/` only with their approval. Executor discovery and permissions are left
to tasks that need them.

For each module, include only applicable guidance from its selected profile in
its local instructions. If the user selected additional standards, read and
materialize their necessary instruction dependencies locally, update links, and
record sources. Never leave a runtime rule dependent on the author's local paths
or on fetching the protocol. Link existing project docs rather than duplicate them.
Store imported context and module notes in workspace `docs/modules/<module>/`,
outside module repositories. Link each module entry from the workspace root
and documentation map. Resolve links relative to the entry in the workspace.
Pass its path to agents working from a separate checkout or worktree.

`docs/index.md` is a short map. Put real requirements in vision, structure and
stack decisions in architecture, and module-specific commands and conventions in
module instructions. Do not create empty memory, task, or decision-log files.

## 4. Complete without losing work

On interruption, keep the bootstrap entry until the required documents are ready.
On retry, inspect what already exists and fill gaps; do not reset user edits or
rewrite the original brief. Replacing this bootstrap entry is authorized by the
entry itself; replacing unrelated existing instructions is not.

Before replacing the root entry, verify:

- The project description is available locally and reflected accurately.
- Check that no agent files were added inside a code repository.
- All selected modules have instructions in the workspace, with unknown commands marked
  unknown rather than fabricated or reported as tested.
- Local Markdown links resolve; copied rules have no remote protocol dependency.
- No template placeholders remain. Proposed choices are visibly proposed.
- The generated root records AWP 0.1, the exact source base, and INITIALIZED.

Write the generated root immediately after these workspace checks, before
implementation, application tests, or browser validation. `INITIALIZED` marks
the workspace instructions as complete. Follow the local
`skills/beads-tasks/setup.md` to connect or initialize the workspace task store.
Use the installed CLI within the trust boundaries. If setup is pending, report
it separately from workspace initialization and continue the requested work by
the local Beads rules for an unavailable store.
