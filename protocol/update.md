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
2. Prepare changes before writing. Use the source/destination table in
   [bootstrap.md](bootstrap.md) for the four copied rules in `docs/agents/`
   (workflow, memory, collaboration, delegation). Compare the old template, the
   workspace file, and the target template. When the target is unchanged or the
   workspace file already matches it, keep the workspace file. If the workspace
   file matches the old template, take the target. Otherwise merge with the old
   template as the common base. With Git available, use temporary copies and
   `git merge-file -p current old target` to preview the merge. Keep local edits
   and additions. For a newly introduced rule, add it and link it only when the
   path is free. Treat a missing old workspace file as a possible local removal.
3. Compare root and documentation-map templates for applicable routing changes,
   including the delegate role guard. Apply those changes in place, keeping
   project text and links.
   Preserve the brief, vision, architecture, module instructions, imported
   standards, and local permissions. If the owner requests profile changes, review
   the affected sections against the old and target profiles and migrate only the
   relevant rules. Retiring or moving an existing local rule needs an explicit
   decision about its content and links.
4. If a baseline is unavailable and the files differ, show the proposed edits for
   the owner's review. For a conflict, an upstream edit to a locally removed
   rule, or an occupied new path, keep the local state and resolve the intended
   change before applying the update. Leave files and provenance untouched while
   any required decision is pending.
5. Check that workspace files still match the inputs used to prepare the update.
   Apply the reviewed changes and verify the diff and affected local links. Set
   `Protocol` from the target workspace template and `Protocol source` to the
   selected target base last. Keep `INITIALIZED`. If interrupted, retry against
   the same target and the old recorded source. Skip routing edits already made
   and verify that merged rules keep only one copy of each change.

Report the applied revision and any owner-approved exceptions. This procedure
works for existing AWP workspaces with only their local instructions and recorded
source. It requires no bootstrap entry, tool installation, or workspace Git repository.
