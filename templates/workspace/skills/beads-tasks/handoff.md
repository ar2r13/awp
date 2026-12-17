# Hand off and resume

## Planned handoff

Record progress in a comment, stop editing, and release the claim:

```sh
bd unclaim ID --if-assignee SESSION --actor SESSION
```

A nonzero exit means the claim moved or the issue is closed: reread the issue.
Give the next session the ID. Record the last usable commit and where to
find uncommitted work. For a cross-machine handoff, identify the pushed
commit the next session can access. Never assume local edits are available
on another machine.

## Review scope

- **Self** for low-risk, reversible work with mechanically checkable criteria.
  The worker runs the relevant checks and records the outcome.
- **Focused** when a specific boundary, public contract, behavior, or test
  needs a second look. An independent reviewer checks the named risk and the
  evidence that addresses it.
- **Full** when mistakes could affect money, security, or irreversible state,
  or when a broad change cannot be verified safely in isolation. An independent
  reviewer checks the full change, acceptance criteria, and consequential risks.

Assess the effect of the change. A project's domain alone does not make
every edit high risk. Group related changes for one review of the complete
outcome where the project permits it. Preserve all required gates. Report
blocking defects with evidence, impact and the affected criterion. Separate
optional improvements. Recheck fixes and affected boundaries, expanding
when new evidence warrants it.

Honor any stricter workspace or owner requirements, including release, audit,
and approval gates. Record the scope and intended checks before handing off.
Upgrade the review if the change exposes more risk. A reviewer reports newly
discovered scope or evidence gaps before approval.

## Independent review

Leave one compact readiness comment before releasing the claim. Include:

- Repository, branch or worktree, and commit or diff reference. Point to any
  uncommitted work.
- Changed scope and decisions that affect review, with links to their sources.
- Acceptance criteria checked, commands or observations and their results,
  and any gaps or risks that need the reviewer's attention.

The reviewer uses the issue criteria and current code and checks the result
independently. Keep the comment to pointers and evidence that affect review.

## After an unexpected stop

Run `bd reclaim --id ID` on the store that granted the lease. Beads enforces
expiry and its grace period. Reread the issue and keep an active owner's
assignment. If recovery is unavailable, report it and coordinate with the
owner or store operator.

## Resume by ID

[Read the current issue record](SKILL.md#read-the-current-issue-record). Check
the current files, Git status, and diff in the recorded repository and branch
or worktree. Check dependencies, gates, and ownership, [claim](SKILL.md#claim),
and continue from the nearest unfinished step.

`bd prime --no-memories` reloads Beads workflow context after a context reset.
AWP's rules govern authorization, sync, and memory.
