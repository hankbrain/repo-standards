# Align the delivery plan module with adopter practice

**Date:** 2026-12-09
**Status:** Accepted

## Context

The delivery plan and session hand-off module was written from the idea of the
pattern, not from the working rules of the repo that first ran it. Checked
against that repo's locked plan and session protocol, the module had three
errors and left out five rules the first adopter needed in practice. The
original decision record said the first adopter that found a rule that did not
hold should propose a change. This is that change.

## Decision

Amend [`modules/delivery-plan.md`](../modules/delivery-plan.md) and the
adoption record template, and supersede in part
[`2026-12-09-delivery-plan-and-session-hand-off-module.md`](2026-12-09-delivery-plan-and-session-hand-off-module.md),
which is left as written apart from a pointer to this file.

Corrections:

- **Ready check.** Every dependency exists, or is the output of an issue that
  is closed. An issue blocked by an open issue is not ready. This replaces the
  "Define a ready check" bullet of the earlier record, which allowed a
  dependency that was the output of an open, natively blocked issue. The open
  and blocked case is handled by the failed-check rule: link it and apply
  `blocked`. A dependency exists only when it is merged or ratified, not when
  it is in a branch or a draft.
- **Gaps.** A gap found mid-session gets an issue and a plan PR in the same
  session, on a separate branch from any build work, and work on the affected
  item stops. A gap is never left only in a hand-off, a comment or a
  checklist. This replaces "proposes a plan change and stops".
- **Hand-off.** It is a file or the body of a designated tracking issue, named
  in the adoption record as a location and not a file path. It has an optional
  environment-state field and is authoritative for environment state and for
  nothing else. This replaces "the hand-off decides nothing". A tracking issue
  is excluded from the deviation check's comparison with the plan, and each
  overwrite first archives the previous body as a comment on it. Other history
  lives in pull requests, the changelog and issue comments.

Additions:

- **Requests that differ from the plan.** The session says which plan item the
  request maps to (or that it has none), what is open ahead of it and the
  risk. The person chooses to proceed as a recorded deviation, switch to the
  ready item, or change the plan. A deviation is a comment on the affected
  issue and an entry in the hand-off's "Deviations from the plan" field while
  it is in force. One that changes scope goes through the lock.
- **Selection step gate.** A selection step's result that differs from the
  session's current model stops the session for confirmation, is recorded in
  the hand-off, and changes mid-issue only on the step's own upgrade
  condition. The base still names no models.
- **No status in the plan.** Done, open and blocked live on issues only.
  Matrix cells point at issues. The deviation check no longer looks for done
  marks.
- **`## Depends on`** in every build issue, read by the ready check. The plan
  owns dependencies, the section is the issue-level copy and native links with
  the `blocked` label are the queryable mirror. A mismatch among the three is
  a deviation-check finding, reconciled through the plan.
- **Close-out hook.** The End protocol runs the adopter's own close-out steps,
  if the adoption record names any, after the plan step and before the
  hand-off is written.
- **Start reads what changed since the hand-off's date** (commit history,
  merged pull requests, issues closed or opened), so work that landed outside
  the plan is caught. The sources are reconciled before anything else.
- **Start briefing** reports every difference the deviation check finds,
  including the work breakdown against the milestone and the hand-off's claims
  about branches and pull requests.
- **End derives the next action** from a plan item that passes the ready
  check, never only from the step after the one just finished. The next start
  derives it again as a cross-check.

Settled points:

- The base keeps its neutral opening prompt as the default. The adoption
  record may set the exact prompt.
- Only a scope change (a capability added to the release, removed from it or
  moved out of it) needs a decision record. An order or dependency change
  needs the plan PR and a table row. Filling in an issue number needs the plan
  PR only. A typo follows the repo's own direct-to-trunk exception, if it has
  one. The base defines no new exception.

## Consequences

- A new base tag, `v0.11.0`, is cut after this lands. The ready check is
  stricter and the module gains surface, and the branching module permits
  breaking changes in `0.x` minors.
- A profile that vendors the base refreshes to the new tag and aligns its
  selection-step value with the gate text.
- Adopters of `v0.10.0` re-check their adoption records and the deviations
  they listed, since some are now covered by the module. An adopter may stay
  on `v0.10.0` until it moves.
- The adoption record template asks for a hand-off location and may name
  close-out steps and the exact opening prompt.
