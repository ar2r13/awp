# Agent Workspace Protocol

AWP helps a coding agent set up a project workspace with local instructions and documentation.

1. Download [bootstrap/AGENTS.md](bootstrap/AGENTS.md) and save it as `AGENTS.md` in your new project folder. Set `Protocol base` in that copy to use a different pinned revision or local checkout.
2. Open that folder in your coding agent. Ask it to read `AGENTS.md` and describe what you want to build.

The agent sets up the workspace and replaces the starter file with your project instructions. Future sessions use the local files. AWP does not fetch remote instructions during ordinary work.

For an existing workspace, select a new pinned AWP revision or local checkout and ask your agent to [update the workspace in place](protocol/update.md).

Workspace agents hand clearly specified steps to native subagents on cheaper models by default, to save the orchestrating model's tokens. Other coding CLIs and providers are opt-in; see the workspace's [delegation rules](templates/workspace/docs/agents/delegation.md). A separate issue can also be handed to a detached worker that reports only in the issue; a launcher that supervises such runs is optional and lives outside AWP.

[Beads](https://github.com/steveyegge/beads) owns project tasks and handoffs.
Follow the [setup and migration guide](templates/workspace/docs/agents/beads-setup.md)
to activate it. Ask the [Project Manager](templates/workspace/skills/project-manager/SKILL.md)
to capture an idea, plan work, change priorities, start selected work, or report
project status.
