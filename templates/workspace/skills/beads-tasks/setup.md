# Set up Beads

Read this during workspace setup or when the store is unavailable. Run task
commands from the workspace root, above any independent module repositories.
Beads stores issues in Dolt, embedded or on a server. Use one database for the
workspace.

1. Check `bd version` and `bd where`. If `bd` is missing, report setup as
   pending; install it from the
   [upstream instructions](https://github.com/gastownhall/beads/blob/main/docs/getting-started/installation.md)
   only when installation is authorized. AWP needs atomic claims, guarded
   updates, guarded unclaim, heartbeat, ID-scoped reclaim, and gates (verified
   with 1.3.4). Check that the detected path and project match this workspace;
   a module database, a global store, or an empty clone is not the workspace's
   task history.
2. Reuse an existing workspace database. If metadata or a remote exists but
   data is missing, follow
   [Beads sync setup](https://github.com/gastownhall/beads/blob/main/docs/getting-started/sync-setup.md).
   To upgrade a store, follow the
   [upstream upgrade procedure](https://github.com/gastownhall/beads/blob/main/docs/getting-started/upgrading.md).
   Never force reinitialization to get past an error.
3. For a new local store at a workspace root outside a Git working tree, with
   a short project prefix in place of `PROJECT`:

   ```sh
   BEADS_DIR="$PWD/.beads" bd init --prefix PROJECT --non-interactive --skip-hooks --skip-agents --remote ""
   bd where
   bd stats
   ```

   `BEADS_DIR` keeps `bd init` from creating a Git repository; it can update
   `.gitignore`. Inside a Git working tree, `bd init` can also change Git
   config, stage files, or commit: use an owner-approved existing store or get
   approval for those effects. If the owner selects another store, record how
   to reach it in the root `AGENTS.md`, without credentials.
4. For several machines, use the owner's approved shared server or Dolt remote.
   With replicas, run `bd dolt pull` before planning or changing tasks and
   `bd dolt push` after verified updates. Replication is asynchronous: claims
   are safe only on a common database.

Beads and Dolt have their own
[usage metrics settings](https://github.com/gastownhall/beads/security).
