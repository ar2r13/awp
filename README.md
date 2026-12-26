# Agent Workspace Protocol

AWP helps a coding agent set up a project workspace with local instructions and documentation.

1. Download [bootstrap/AGENTS.md](bootstrap/AGENTS.md) and save it as `AGENTS.md` in your new project folder. Set `Protocol base` in that copy to use a different pinned revision or local checkout.
2. Open that folder in your coding agent. Ask it to read `AGENTS.md` and describe what you want to build.

The agent sets up the workspace and replaces the starter file with your project instructions. Future sessions use the local files. AWP does not fetch remote instructions during ordinary work.

Start in a parent folder outside your code repositories. The workspace owns
agent memory, workflows, skills and module rules in `docs/modules/<module>/AGENTS.md`.
Keep code checkouts free of agent files. If you sync the workspace, use your
own private repository and exclude the checkouts and local runtime state.

For an existing workspace, select a new pinned AWP revision or local checkout and ask your agent to [update the workspace in place](protocol/update.md).

The workspace's root `AGENTS.md` holds the rules that always apply: how to
make decisions and where project knowledge lives. Procedures are skills that an
agent reads only when their trigger applies:

| Skill | Purpose |
| --- | --- |
| [beads-tasks](templates/workspace/skills/beads-tasks/SKILL.md) | Track work in [Beads](https://github.com/gastownhall/beads) |
| [project-manager](templates/workspace/skills/project-manager/SKILL.md) | Capture ideas, plan work, change priorities, start selected work, report status, rotate autonomous PM sessions |
| [delegate-step](templates/workspace/skills/delegate-step/SKILL.md) | Delegate a bounded step when useful and verify the result |
| [design-implement](templates/workspace/skills/design-implement/SKILL.md) | Implement pinned Figma and Canvas references using the application's existing stack |
| [external-executors](templates/workspace/skills/external-executors/SKILL.md) | Delegate to other coding CLIs, providers, or the top model tier through Agent Workspace; launch directly only on the user's explicit request |
| [detached-dispatch](templates/workspace/skills/detached-dispatch/SKILL.md) | Run an issue in the background; it reports only in the issue |

Work directly by default. Hand a separate issue to a native session by its
Beads ID or use an authorized coding CLI. Optional launchers and their skills
live outside AWP.
