---
name: delegate-step
description: Hand one step of the current task to a native subagent on a cheaper model, then verify what comes back. Use before spawning a subagent, or when a step could be settled by a brief of a few lines.
---

# Delegate a step

The session that talks to the user is the orchestrator. It saves its own
tokens by handing settled steps to native subagents of its own tool. The user
does not have to ask for this.

If the tool has no subagents, skip this skill and do the work directly.

## The test

Delegate a step when a brief of a few lines would produce the result: the spec
exists or fits in a few lines, the files and the check can be named, and the
step does not need this conversation's context. Steps that follow one another
qualify as much as parallel ones; each brief carries what the previous step
returned. Run several subagents at once only for independent pieces; pieces
that touch the same file go to one subagent.

**Goes out:** implementation from a settled design, mechanical edits, counts,
scripts, searches, and reading a long source to answer a stated question.

**Stays here:** decisions and design, risky parts, anything that needs what was
said in this conversation, questions to the user, short fixes, whatever a few
tool calls settle, recording decisions, and updating owning documents.

## The tier

AWP uses one scale, relative to the models the tool offers:

- `fast`: the cheapest capable model, for clear, specified work.
- `work`: the main model one step below the top, for research and anything
  that needs judgment.
- `top`: the strongest model. Only for a piece that needs it, after telling
  the user why; it goes through [external-executors](../external-executors/SKILL.md).

`fast` and `work` subagents of the session's own tool need no permission,
inventory, or quota check, unless the user restricts them in the current prompt
or in `.local/agents/delegation.md`. Name the model when the tool lets you
choose one; if it does not, the subagent runs on the tool's default. Raise the
tier after a failed verification.

## The brief

Start the prompt with:

```text
AWP_ROLE=delegate
Remaining native depth: 0
```

Then give, in English: the task ID and step label, the goal, the sources to
read, the allowed edit scope, the expected result, and the check. State the
project documentation language and the user's `Reply language` if the subagent
edits docs or writes text for the user. Share the minimum context; keep
credentials and unrelated data out.

Prefer a fresh subagent with a tight brief to resuming one whose context has
grown large. For concurrent edits in one repository, use disjoint files or
separate worktrees.

## After it returns

- Collect the result, evidence, checks run, and open issues.
- Verify consequential claims and changes before integrating them. Do not
  repeat the delegated investigation.
- A subagent works under the orchestrator's claimed issue. Add one issue
  comment naming the step and the model used, or `default` if the tool did not
  say.
- Track each run until it completes, fails, or is stopped. Stop a stalled run
  before giving its files to another.

## Nesting

Allow nesting only when it is useful, authorized, and supported: set a finite
depth, pass the remaining depth and the ancestor task IDs, and give each child a
smaller, distinct subtask. A delegate never launches another coding CLI; it
returns such a request to the orchestrator.
