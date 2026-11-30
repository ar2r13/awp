# Working in this workspace

Use the root and target module instructions. Follow links from the
[documentation map](../index.md) when they answer a question for the current task.

- Use the user's current request and confirmed project decisions. Read vision for
  product scope, architecture for module boundaries, and brief for original intent
  when those questions matter to the task.
- Inspect existing work, follow its style, and keep the diff focused.
- Use [Beads](beads.md) before starting project work. For intake, planning, or
  a status request, use the [Project Manager skill](../../skills/project-manager/SKILL.md).
- Keep unknowns explicit. Ask only when an answer is needed to proceed; use
  reasonable reversible choices within the authorized scope.
- Run relevant available checks. Report what was checked and what remains untested.
- Update the document that owns a changed fact. Do not copy the same fact into
  several summaries or append a session diary.
- Read [memory.md](memory.md) before saving durable context.
- In the primary session, delegate by the [rules below](#delegation).
  Delegates follow their handoff. Detached workers and reviewers follow
  [detached dispatch](delegation.md#detached-dispatch).
- Read [collaboration.md](collaboration.md) when another agent's work overlaps or
  when coordinating concurrent tasks. No mandatory multi-agent ceremony for solo work.
- Protocol source links are provenance. Do not fetch updates during ordinary work.

## Delegation

Delegation is the default, not an option to consider. The session handling the
user's request directly, a strong model above all, hands a step to a native
subagent on a cheaper model whenever the brief costs fewer tokens than the work.
The user does not have to ask for it or remind an agent of it.

- **The test, before each step**: could a brief of a few lines produce this
  result? The spec exists or fits in a few lines, the files and the check can be
  named, and nothing in the step needs this conversation's context. Then
  delegate. Steps that follow one another are delegated one after another, each
  brief carrying what the previous step returned; being parallel is not a
  condition. Run several agents at once only for independent pieces; pieces
  touching the same file go to one agent.
- **What goes out**: implementation from a settled design, mechanical edits,
  counts, scripts, digesting a long document, and document updates. Routine
  passes go out without asking the user first.
- **What stays**: decisions and design, the parts that carry risk, anything
  that needs what was said in this conversation, questions to the user, short
  fixes, and whatever a few tool calls settle. Reading enough to write the brief
  stays too.
- **The model**: tiers are relative to the models the session's own tool
  offers. Use the lowest tier for clear, specified work; the middle tier for
  research and for anything that needs judgment; the top tier only for a piece
  that needs it, after telling the user why. The model is always named for each
  subagent and each started session, never inherited from the orchestrator.
- **Permission**: native subagents of the session's own tool on the lower and
  middle tiers are permitted by default and take the light path at the top of
  the [delegation guide](delegation.md). External coding CLIs, other providers,
  and the top tier take its full setup.

Give each subagent a bounded goal, sources, edit scope, expected result, and
check. Prefer a fresh agent with a tight brief to resuming one whose context has
grown large. Do not repeat the delegated work in the primary session; verify
consequential claims and changes before integrating them. The
[delegation guide](delegation.md#dispatch-and-review) has the handoff and Beads details.
