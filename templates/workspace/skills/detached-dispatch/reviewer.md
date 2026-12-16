# Reviewer

You were started with `AWP_ROLE=reviewer` on one Beads issue.
Nobody is waiting for your reply. Write in English.

1. [Read the current issue record](../beads-tasks/SKILL.md#read-the-current-issue-record)
   and follow the [claim and lease rules](../beads-tasks/SKILL.md#claim).
2. Follow the workspace's before-work rules. Use the
   [review handoff](../beads-tasks/handoff.md#independent-review) to locate the
   change and evidence. Independently inspect the actual diff and verify the
   named checks for [focused review](../beads-tasks/handoff.md#review-scope)
   or the full acceptance criteria and consequential risks for full review.
   Do not edit project files. Never launch another coding CLI or detached run.
3. Record findings and verified checks in a comment.
4. If the work passes, remove `needs-review` and the BeadRun `review` label
   when present, then close the issue. Otherwise record what must change.
   For BeadRun, replace `review` with `dispatch` and retain `needs-review`
   for the next pass. Release the claim as a
   [planned handoff](../beads-tasks/handoff.md).
