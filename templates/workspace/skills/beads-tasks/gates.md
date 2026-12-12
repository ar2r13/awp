# Gates

A gate is a Beads issue that blocks another. While it is open, the blocked
issue stays out of `bd ready`; when it is resolved, the issue is ready again
and nothing has to restore a status. Use a gate for a decision only the user
can make when nobody is there to answer, and for a blocker someone outside the
session must clear.

Use only human gates. Timer and GitHub gates close only when something runs
`bd gate check`, which AWP does not schedule.

## Ask

1. Add a comment with the question or the unblock condition, the options
   considered, and what each would change.
2. Create the gate:

   ```sh
   bd gate create --type=human --blocks ID --reason "QUESTION" --actor SESSION
   ```

3. Release the claim as a [planned handoff](handoff.md) and stop.

## Answer

The session that has the user's answer, or sees the condition met, adds it to
the blocked issue as a comment, then runs:

```sh
bd gate resolve GATE --reason "ANSWER"
```

`bd gate list` shows open gates. In `bd show ID` a gate appears under the
issue's dependencies.
