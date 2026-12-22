---
name: delegate-step
description: Delegate a bounded step to a native subagent when useful and verify the result. Read before spawning a subagent.
---

# Delegate a step

The session that talks to the user is the orchestrator. Work directly unless
delegation offers a concrete benefit and the tool supports it.

## The test

Use a native subagent for independent work or a separate perspective. Keep
tightly coupled steps, decisions, questions to the user, and updates to owning
documents in the primary session. Run steps in parallel only with independent
scopes. Sequence overlapping edits.

Compare doing the step here with briefing, context loading, integration
and verification. Keep small edits local. Group reads of shared sources
and pass findings, unresolved questions and exact edit boundaries once.
Reserve shared integration files for one writer. Repeat research only for
a concrete gap, changed input or required independent review.

## The tier

AWP uses one scale, relative to the models the tool offers:

- `fast`: the cheapest capable model, for clear, specified work.
- `work`: the least expensive model able to make the required technical
  judgments across dependencies.
- `top`: the strongest model. Only for a piece that needs it, after telling
  the user why; it goes through [external-executors](../external-executors/SKILL.md).

Use available capabilities and known costs, respecting host, owner and
workspace limits. Local preferences in `.local/agents/delegation.md` are
optional. Do not require a service or a fixed model list. When selection
is unavailable, account for possible parent cost and prefer local work
unless delegation still pays off. Distinguish requested and observed
models; record unsupported selection as `default` and missing evidence as
`unknown`. Diagnose a failed check before retrying. Escalate only for an
identified capability gap and preserve required review.

## The brief

Start the prompt with:

```text
AWP_ROLE=delegate
Remaining native depth: 0
```

Then give, in English: the task ID and step label, the goal, the sources to
read, the allowed edit scope, the expected result, and the check. Name the
narrowest check that covers the step, not the whole suite. State the
project documentation language and the user's `Reply language` if the subagent
edits docs or writes text for the user. Pass on external facts already
verified, with version and source. Share the minimum context; keep
credentials and unrelated data out.

Prefer a fresh subagent with a tight brief to resuming one whose context has
grown large. For concurrent edits in one repository, use disjoint files or
separate worktrees.

## After it returns

- Collect the result, evidence, checks run, and open issues.
- Verify consequential claims and changes before integrating them. Do not
  repeat the delegated investigation.
- A subagent works under the orchestrator's claimed issue. Add one issue
  comment naming the step, requested model, observed model and effort.
- Track each run until it completes, fails, or is stopped. Stop a stalled run
  before giving its files to another.

## Nesting

Allow nesting only when it is useful, authorized, and supported: set a finite
depth, pass the remaining depth and the ancestor task IDs, and give each child a
smaller, distinct subtask. A delegate never launches another coding CLI; it
returns such a request to the orchestrator.
