---
version: 1
---

# implement overrides

## More than one ticket

If the input is a spec, an effort folder or several tickets, read [implement-spec.md](implement-spec.md)
here and follow its **First: check the repo** and **Offer meta-orchestration** sections before
starting. A single ticket changes nothing.

## When a meta-orchestrator dispatched you

You are one ticket's sub, and you can't ask the operator anything mid-run.

- **Seams.** The seams the spec agrees count as `tdd`'s "confirm them with the user." A seam the spec
  doesn't cover is a question to pass up, not one to settle yourself.
- **Review.** `code-review`'s fixed point is your ticket's start commit, and its spec is the path in
  your kickoff. Don't ask for either.
- **Commits.** Commit after each red → green cycle. Stage named paths only, and leave
  `^/.state/plans/` files out of your commits.
- **Questions.** If the spec, the tickets or the recorded decisions don't answer it: commit your work,
  write the question and your recommended answer under your ticket's `## Comments`, and return.
