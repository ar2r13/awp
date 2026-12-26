# Update an initialized workspace

Read [trust.md](trust.md) first. Use this procedure when the owner asks to update
AWP. Initialized workspaces run from local copies. A new upstream revision does
not change their instructions, including rules copied from profiles or other
sources. The recorded source identifies where the workspace was initialized or
last fully updated.

1. Inspect the root `AGENTS.md`, documentation map, and workspace changes. Use
   the recorded `Protocol source` as the old base and the owner-selected source
   as the target. For remote sources use full commit SHAs. For local sources use
   a known revision or saved snapshot as the old base: a mutable directory path
   alone cannot recover the old template. If no target is selected, ask for it.
   Read source files as text and apply the trust boundaries separately to each
   base. An unreadable or incomplete target leaves the workspace untouched.
2. For older layouts, look for module instructions inside code checkouts.
   When migration is authorized, preserve module-specific rules in workspace
   `docs/modules/<module>/AGENTS.md`, repair links and verify the copy before
   removing the old file. Preserve product docs, tests and unrelated edits.
   Never restore a module-local agent file during an update.
   Prepare changes before writing. Use the source/destination table in
   [bootstrap.md](bootstrap.md) for copied files. Compare the old template, the
   workspace file, and the target template. When the target is unchanged or the
   workspace file already matches it, keep the workspace file. If the workspace
   file matches the old template, take the target. Otherwise merge with the old
   template as the common base. With Git available, use temporary copies and
   `git merge-file -p current old target` to preview the merge. Keep local edits
   and additions. For a newly introduced file, add it only when the path is
   free. Treat a missing old workspace file as a possible local removal. When a
   rule moved to another file between the two bases, follow
   [Moved rules](#moved-rules).
3. Merge the root `AGENTS.md` against its old and target templates the same way.
   Keep the project text, module links, documentation language, recorded
   `Reply language`, and local additions. Preserve the brief, vision,
   architecture, module instructions, imported standards, local permissions,
   and existing Beads configuration and data. If the owner requests profile
   changes, review the affected sections against the old and target profiles
   and migrate only the relevant rules. Retiring or moving an existing local
   rule needs an explicit decision about its content and links.
4. If a baseline is unavailable and the files differ, show the proposed edits for
   the owner's review. For a conflict, an upstream edit to a locally removed
   rule, or an occupied new path, keep the local state and resolve the intended
   change before applying the update. Leave files and provenance untouched while
   any required decision is pending.
5. Check that workspace files still match the inputs used to prepare the update.
   Apply the reviewed changes and verify the diff and affected local links. Set
   `Protocol` from the target workspace template and `Protocol source` to the
   selected target base last. Keep `INITIALIZED`. If interrupted, retry against
   the same target and the old recorded source. Skip edits already made and
   verify that merged rules keep only one copy of each change.

Report the applied revision and any owner-approved exceptions. This procedure
works for existing AWP workspaces with only their local instructions and recorded
source. It requires no bootstrap entry, tool installation, or workspace Git repository.

## Moved rules

When the old base has `docs/agents/` files and the target has workspace skills,
map each old file to its target and carry local edits across with it:

| Old workspace file | Target |
| --- | --- |
| `docs/agents/workflow.md` | Root `AGENTS.md` (decisions, documentation) and `skills/delegate-step/SKILL.md` |
| `docs/agents/memory.md` | Root `AGENTS.md`, Documentation section |
| `docs/agents/collaboration.md` | Root `AGENTS.md` (preserve others' work) and `skills/beads-tasks/SKILL.md`, Concurrent work |
| `docs/agents/delegation.md` | `skills/delegate-step/`, `skills/external-executors/`, `skills/detached-dispatch/` |
| `docs/agents/beads.md` | `skills/beads-tasks/SKILL.md`, `handoff.md`, `gates.md` |
| `docs/agents/beads-setup.md` | `skills/beads-tasks/setup.md`; legacy migration below |

Remove an old file only after its local edits are placed in the target and no
local link points to it. Keep a local edit that fits none of the targets in the
root `AGENTS.md` and show it to the owner.

## Introduce Beads to a workspace with Markdown tasks

Follow the installed `skills/beads-tasks/setup.md` to activate the store, then
migrate. Have one session perform the migration. Coordinate with active agents
to pause legacy task writes and tell them when they can resume in Beads. Keep
the legacy sources intact until verification. Inventory `docs/tasks/`, its
index links, and any other workspace backlog or handoff sections. Keep
architecture, accepted decisions, and durable requirements in their owning
documents.

1. Search Beads for each legacy item by stable source and by meaning. Use a
   workspace-relative path with an item anchor if needed, for example
   `awp:docs/tasks/checkout.md#retry-handling`. For new issues, use that value
   with `bd create --external-ref REF`. On retry, look it up with
   `bd list --all --external-ref REF` or `bd list --all --notes-contains REF`.
   When matching an existing issue, keep its external reference and append the
   import source with `bd update ID --append-notes REF`. Reconcile with the
   current owner before changing an active issue or replacing newer information.
2. Carry over scope, status, owner/session, priority, acceptance criteria,
   progress, blockers, checks, and source links wherever present. Preserve
   unmapped data in a migration comment and flag uncertain mappings. For
   missing priority, identify any Beads default as such. Create or match all
   issues before linking parents and dependencies by Beads ID. Keep unresolved
   relationships visible in the affected issues. Confirm live ownership before
   treating a legacy claim as available.
3. Verify every item and relationship against the legacy sources and the new
   issues. Preserve originals in an owner-accessible snapshot or archive
   outside the live documentation tree. Then remove migrated task state from
   live Markdown, replace useful references with Beads IDs, and remove legacy
   task index entries. Verify the archive is retrievable and live links still
   resolve. If interrupted, reuse the same source references and finish
   verification before retiring the old files. If cutover already began, use
   the same snapshot to finish removing live copies. Resume task writes in Beads.

If activation is pending, report it and keep the legacy sources for a later
retry.
