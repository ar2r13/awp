# Worker

You were started with `AWP_ROLE=worker` on one Beads issue. Nobody is waiting
for your reply. Write in English.

1. Read `bd show ID`, its comments, and the documents and code the work needs.
2. Claim the issue by the [Beads rules](../beads-tasks/SKILL.md#claim), unless
   a launcher already did: if `BEADS_ACTOR` is set and `bd show ID` reports it
   as the assignee, that value is your session ID and the launcher holds the
   claim and renews it.
3. Do not ask the session that filed the issue anything; it is gone. Make
   reasonable reversible choices and record them. For a decision only the user
   can make, park it on a [gate](../beads-tasks/gates.md) and stop. The issue
   keeps its queue label and becomes ready again when the gate is resolved.
4. You may hand steps to native subagents through
   [delegate-step](../delegate-step/SKILL.md). Never launch another coding CLI
   or another detached run.
5. Comment by the Beads rules so another agent could continue from the issue
   alone.
6. When every acceptance criterion is verified, record the checks and results.
   Without `needs-review`, close the issue. With it, add the `review` label,
   remove `dispatch` if present, and release the claim as a
   [planned handoff](../beads-tasks/handoff.md).

Write no report beyond the issue.
