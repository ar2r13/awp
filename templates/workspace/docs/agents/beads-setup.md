# Set up or migrate Beads

Read this during workspace setup, adoption, or recovery. Run task commands
from the AWP workspace root, above any independent module repositories. Beads
stores issues in Dolt, either embedded or on a server. Use one database for
the workspace. JSONL is for interchange, including legacy Beads imports.

## Select the workspace store

1. Check `bd version` and `bd where`. If `bd` is unavailable, report setup as
   pending and use [upstream installation instructions](https://github.com/gastownhall/beads/blob/main/docs/getting-started/installation.md)
   when installation is authorized. Use a version with atomic claims, guarded
   updates, guarded unclaim, heartbeat, ID-scoped reclaim, and gates (verified
   with 1.3.4). Check that
   the detected path and project match the intended workspace before use. A
   module database, global store,
   or an empty clone does not establish the workspace's task history. Beads and
   Dolt have their own [usage metrics settings](https://github.com/gastownhall/beads/security).
2. Reuse an existing workspace database. If metadata or a configured remote
   exists but data is missing, follow [Beads bootstrap and sync](https://github.com/gastownhall/beads/blob/main/docs/getting-started/sync-setup.md)
   for that store. If an existing Beads store needs an upgrade, use the
   [upstream upgrade procedure](https://github.com/gastownhall/beads/blob/main/docs/getting-started/upgrading.md).
   Never force reinitialization to get past a setup error.
3. For a genuinely new local store at a workspace root outside a Git working
   tree, run the following with an installed `bd` that supports these flags
   (verified with 1.3.4). Use a short project prefix in place of `PROJECT`.

   ```sh
   BEADS_DIR="$PWD/.beads" bd init --prefix PROJECT --non-interactive --skip-hooks --skip-agents --remote ""
   bd where
   bd stats
   ```

   Explicit `BEADS_DIR` prevents `bd init` from creating a Git repository.
   Init can update the workspace's `.gitignore`. Inside a Git working tree,
   `bd init` can also change Git config, stage files, or commit. For that case,
   use an owner-approved existing store or get approval for those init effects
   separately from the AWP update. Verify the path and database before writing
   tasks. If the owner selects a nondefault store, record how to reach it in
   the workspace rules without recording credentials.
4. For multi-machine collaboration, use the owner's approved shared server
   or Dolt remote. For replicas, run `bd dolt pull` before planning or changing
   existing tasks and `bd dolt push` after verified updates. Resolve sync
   conflicts before reporting updates as shared. Replication is asynchronous;
   use a common database for cross-agent claims or coordinate ownership before
   work on separate replicas. Use Beads sync commands and keep backups through
   the chosen Dolt/Beads workflow.

## Migrate an existing AWP workspace

Have one session perform the migration. Coordinate with active agents to pause
legacy writes and tell them when they can resume in Beads. Keep the legacy
sources intact until verification. Inventory `docs/tasks/`, its index links,
and any other workspace backlog or handoff sections. Keep architecture,
accepted decisions, and durable requirements in their owning documents.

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
