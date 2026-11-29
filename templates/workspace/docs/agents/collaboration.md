# Concurrent work and handoffs

Use [Beads](beads.md) for shared task state and claims.

- Inspect existing changes and relevant active tasks before editing. Preserve work
  that belongs to someone else. Do not reset, stash, or discard it to get a clean tree.
- Prefer separate modules or files. For concurrent edits in one repository, use
  separate branches/worktrees where the environment supports them. Worktrees do
  not coordinate separate module repositories automatically.
- Check for overlapping file scopes before claiming work. A Beads claim reserves
  one issue. Coordinate with the other owner before editing overlapping files.
- Follow the Beads handoff and lease recovery rules before taking over a task.
- Tool adapters contain only entry-point references and tool-specific mechanics.
  Do not duplicate product rules or maintain separate competing project memories.
