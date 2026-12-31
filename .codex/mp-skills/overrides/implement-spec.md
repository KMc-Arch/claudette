---
version: 1
---

# implement-spec overrides

## First: check the repo

Run `git rev-parse --show-toplevel`. If it isn't `^`, stop and tell the operator before anything else:
this project shares a repo with its parent or the apex. Branching here would change sibling projects'
checked-out files, and commits may fail or land in the wrong repo. No hook catches this, because git
runs through Bash. The operator decides whether to go on (BL-104).

## Offer meta-orchestration

Before step 1, ask the operator once whether to run this as **meta-orchestration**: this session
coordinates and stays free to talk; one background sub per ticket does the work, one at a time.
Recommend it when the tickets won't comfortably fit one context (about three or more); recommend
against it for one or two. If the operator declines, run the skill they invoked as written.

## If the operator accepts

This is guidance, not a contract. Adapt it to the effort.

- **Roles.** This session dispatches, verifies and reports; it writes no code. Start each ticket's sub
  in the background and end the turn, so the operator can talk to you while it runs. Post one line
  per ticket event (started, resolved, parked, new dependency), each with a word, not just a symbol.
- **Order.** Next is the lowest-numbered ticket that isn't parked and whose blockers are all resolved.
  One writer at a time; read-only subs (reviewers) may overlap it. This replaces steps 3–6: one
  `feature/<effort>` branch, no worktrees, no merger subagent.
- **No push, no PR.** `remote-guard` allows feature-branch pushes and `gh pr`, so this is on you.
- **Kickoff = pointers.** The spec path, the ticket path, the branch, the ticket's start commit, and
  "read the `## Comments` of the tickets that block you." The sub runs `implement` on its ticket as
  `^/^/.codex/mp-skills/start.md` says, and leaves a short note under its ticket's `## Comments`. Before
  starting a ticket, or resuming a parked one, set `Status: claimed` and `Start: <HEAD>` in it; a crash
  restart keeps the old `Start`.
- **Questions travel up.** Each level answers what the spec, tickets or recorded decisions answer
  (citing the line) and passes the rest up with a recommended answer. Bring the operator decisions
  only; when in doubt, ask.
- **Park, don't stall.** When a ticket can't finish: revert its commits by explicit SHA (never
  `reset`), list those SHAs under its Comments, set `Status: parked`, and go on with the next
  unblocked ticket. Write the operator's answer under its Comments as soon as it comes. Resume it once
  that is there (or its blocker resolves) and no writer is running: the same sub if it is still alive,
  otherwise a fresh one started from its Comments. Either way, tell it which SHAs were reverted and its
  new `Start`. A dependency found mid-ticket (`Blocked by`) is handled the same way.
- **Only this session marks a ticket `resolved`**, after checking for itself: the commit exists, the
  acceptance criteria hold, and the tests are no worse than the baseline (unless the ticket says it
  can't be green alone).
- **End.** Run one review of the whole branch, have a fresh sub fix the findings, then re-review until
  only judgement calls remain. Report those and the branch; the operator decides on a PR.

## Pitfalls (checked 2026-11-27)

- **Baseline.** Before ticket 01, record in the effort folder the test result and `git status --porcelain`
  at the start commit. A suite that is already red there would otherwise fail every ticket. If the spec
  doesn't name the test seams, agree them with the operator then too and add them to the spec.
- **Staging.** Subs stage named paths, never `git add -A`. Keep `^/.state/plans/<effort>/` out of
  ticket commits and commit tracker changes separately (where git tracks them), so reverting a ticket
  doesn't erase its notes.
- **Proving a park.** After reverting, `git diff <ticket start> HEAD` must be empty outside the
  tracker. Green tests alone don't prove it.
- **CLAUDE.md.** Check each revert's file list first. If it would rewrite a `CLAUDE.md`, stop and ask
  (ABSOLUTE HOLD).
- **Subs can be cut off mid-run.** Have them commit after each red → green cycle. Before
  starting the next ticket, confirm the previous writer has finished and `git status --porcelain`
  shows nothing new outside `.state/`.
- **Restart** (after `/pause`, compaction or a crash): the branch and the tickets' `Status` lines are
  the state. A `claimed` ticket with no live sub restarts fresh from its Comments.
- **Attended only.** Start it interactively and schedule nothing.

## Considered and not adopted (2026-11-27)

These were set aside as over-engineering for now: a cheap judge sub deciding what reaches
the operator; per-effort escalation policy files; a summarizer-written index of the codebase; a fixed model-per-role table;
pinning the upstream `implement-spec` hash.
