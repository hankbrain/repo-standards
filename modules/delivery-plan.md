# Module: delivery plan and session hand-off

Opt-in, for any repo that builds one release across many issues and several
sessions, especially when LLM agents do much of the building.

When one standing issue serves as plan, state and log, it grows without
bound, spec topics are never filed as issues, and each session's next action
rolls forward from the last build step instead of from the plan. A build issue
can then be declared ready while it depends on a spec topic or tables that do
not exist. This module separates the three jobs and adds a check and a session
protocol that catch the drift.

## Three sources, one job each

| Source | Holds | Lives in | Changes by |
|---|---|---|---|
| Plan | What the release is, how it breaks down, what depends on what | A committed plan file, one per release | A plan PR (see "The lock") |
| Status | What is done, open and blocked | Issues in the release's milestone | Normal issue work |
| Session state | Where the last session stopped, what it saw, and the state of any environment outside the repo | A hand-off, overwritten each session | The close-out of each session |

Precedence, per question:

- **Scope, order and dependencies:** the plan wins.
- **Whether a piece of work is done, open or blocked:** the issues win.
- **Environment state** (what is deployed, synced, unpromoted or running
  outside the repo, where a session cannot derive it from the plan or the
  issues): the hand-off wins, and it is authoritative for this and for
  nothing else.
- **Where to start:** neither the hand-off nor the opening prompt decides it.
  The next action is derived from the plan and the status. The hand-off's
  next-action line is a pointer and a record of what the last session
  noticed.

When two sources disagree, the session reports the disagreement and stops for
a decision. It does not resolve it by trusting the most recent one.

The hand-off holds no work items. Pending work is issues, as
[`core/issues.md`](../core/issues.md) section 1 requires.

## The plan file

One file per release, at a path the adoption record names. It holds:

- **Release definition:** the outcome, the done criteria and what is out of
  scope.
- **Traceability matrix:** one row per requirement or spec topic, naming the
  issue that specifies it, the build issues that implement it and how it is
  verified. Cells point at issues. A requirement with no build issue, or a
  build issue with no requirement, is a gap.
- **Work breakdown:** the build issues in order, each with the spec topic it
  implements and the things it depends on (other issues, tables, interfaces).
  Each is one branch and one pull request.
- **Blockers:** anything outside the repo that the release waits on, with the
  date or person to ask.
- **Plan-change table:** one row per change after the lock, with the date, the
  change, the reason and a link to the pull request or decision.

**The plan carries no status.** No checkboxes, no done marks, no "in
progress". Done, open and blocked live on issues only, so there is one source
of truth for "done".

Every spec topic and build issue is filed as an issue and added to one
milestone for the release. A topic that is not an issue does not exist for the
ready check below.

## The lock

Once the plan is accepted it is locked. Nothing edits it in passing, and an
agent never edits it as part of build work.

- A change goes through its own pull request, on its own branch and separate
  from any build work, which also adds a row to the plan-change table.
- A change to scope (a capability added to the release, removed from it or
  moved out of it) also needs a decision record. See
  [`modules/decision-log.md`](../modules/decision-log.md).
- A change to order or dependencies needs the pull request and the table row,
  and no decision record.
- Filling in an issue number needs the pull request and no table row or
  decision record, because it changes neither scope nor order.
- Fixing a typo follows the repo's own exception for direct commits to trunk,
  if it has one. The base defines no such exception.

**Gaps.** A session that finds the plan wrong or incomplete (a missing spec,
table, dependency or capability) files the issue and opens the plan PR in the
same session, then stops work on the affected item. It does not work around
the plan. A gap is never left only in a hand-off, a comment or a checklist,
because a gap that is noted and never filed is the failure this module exists
to prevent.

## Dependencies

Dependencies are held in three places, with one owner:

- **The plan owns them.** Its work breakdown lists what each item depends on.
- **`## Depends on` is the issue-level copy.** Each build issue carries it
  (see "Ready check"), and the ready check reads it.
- **Native issue links and the `blocked` label are the queryable mirror.**
  Apply the links, and the label to any item that cannot proceed, as
  [`core/issues.md`](../core/issues.md) section 3 requires.

A mismatch among the three is a finding for the deviation check. Reconcile it
through the plan; do not resolve it silently in either of the other two.

## Ready check

Every build issue has a `## Depends on` section. It lists, with links:

- the ratified specs it implements;
- the artifacts it needs (tables, interfaces, other outputs);
- the code it calls;
- its plan item.

A build issue is ready to start only when all of these hold. The session runs
the check before starting an issue, reads the `## Depends on` list and not
its memory, and reports the result.

1. The issue is a row in the traceability matrix and a work item in the plan.
2. The spec topic it implements exists as a filed issue or a ratified
   document, and is not a draft.
3. Every dependency exists, or is the output of an issue that is closed.
   Every issue that blocks it is closed. A dependency exists only when it is
   merged or ratified, not when it is in a branch or a draft.
4. Its acceptance criteria can be checked.
5. It fits one branch and one pull request. If it does not, split it and
   update the plan through a plan PR.

A failed check is a finding. If a dependency is missing, file the issue for it
and apply the `blocked` label. If it is the output of an issue that is still
open, the issue is blocked: link it natively and apply `blocked`. Report
either way. Do not start building on the assumption that the missing piece
will appear.

## Session protocol

### Opening prompt

Use a neutral prompt that names nothing but the start of a session. The
instructions file carries the protocol, so the prompt need not name it. This
is the default:

```text
Start a session on this repo. Follow the delivery plan session protocol.
```

The adoption record may set a different exact prompt. Either way the prompt
does not name a next step. If the person starting the session names one, the
session still derives its own, reports any difference, and handles the request
as "Requests that differ from the plan" describes.

### Start

1. Read the plan, the hand-off and the milestone status.
2. Read what changed since the hand-off's date: the commit history of the
   long-lived branches, pull requests merged, and issues closed or opened.
   This catches work that landed outside the plan.
3. Run the deviation check below. If the sources disagree, report it and
   reconcile that first.
4. Run the ready check on the next unblocked work item, derived from the plan
   and the issues.
5. Give a short briefing: where the release stands, the environment state, the
   next action according to the plan, the ready check result, the model
   selection result if the repo defines that step, and every difference the
   deviation check found.
6. Wait for the go-ahead. Do not start building before it.

### Deviation check

Compare, and report each difference in the briefing:

- the hand-off's next action against the plan's next unblocked item;
- the plan's work breakdown against the milestone's issues (a plan item with
  no issue, or an issue with no plan item). A designated tracking issue that
  holds the hand-off is not an extra issue;
- the hand-off's claims about open pull requests and branches against what
  exists;
- the plan, the `## Depends on` sections and the native links against each
  other (see "Dependencies").

### Requests that differ from the plan

If the person asks for work that is not the next ready item, or whose
dependencies are not closed, the session says so before starting:

- which plan item the request maps to, or that it has none;
- what is still open ahead of it;
- the risk.

The person then chooses one of:

- **Proceed as a recorded deviation.** Record it as a comment on the affected
  issue, and in the hand-off's "Deviations from the plan" field while it is in
  force. A deviation that changes scope is a plan change and goes through the
  lock instead.
- **Switch to the ready item.**
- **Change the plan**, through "The lock".

The session neither refuses nor silently complies.

### Model selection (optional)

A profile or repo may define a step between the briefing and the go-ahead
that recommends a model or effort level for the next item. The base defines no
such step and names no models. A repo that adopts one records it in its
adoption record. When it does, the step is a gate:

- If its result differs from the session's current model, the session stops
  and waits for the person to confirm the result or switch.
- The choice is recorded in the hand-off.
- The model changes mid-issue only when the step's own upgrade condition is
  met, and the session says so when it does.

### End

Close out in this order:

1. Update the issues that changed: close what is done, comment on what moved,
   file anything discovered during the work. Keep native links current and the
   `blocked` label added to what is newly blocked and removed from what is
   unblocked.
2. If the plan needs a change, open the plan PR as "The lock" describes. Do not
   edit the plan on a build branch.
3. Run the adopter's own close-out steps, if the adoption record names any.
   They run before the hand-off is written, so the hand-off can record their
   result.
4. Write the hand-off using the template below. Its next action is a plan
   item whose blocking issues are all closed and that passes the ready check,
   with its model-selection result if the repo defines that step. It is never
   derived only from the step after the one just finished. The next start
   derives it again as a cross-check.
5. Stop for review. The commit and push rule in
   [`core/issues.md`](../core/issues.md) section 6 still applies.

## Hand-off

The adoption record names where the hand-off lives. It is either:

- **A file** at a path the adoption record names, overwritten at each
  close-out. Git history is the log.
- **The body of a designated tracking issue**, overwritten at each close-out.
  Before each overwrite, archive the previous body as a comment on that issue.
  Other history lives in pull requests, the changelog and issue comments. The
  issue is not a work item and is not counted in the deviation check's
  comparison with the plan.

Do not append. Keep it short, about twenty lines.

```markdown
# Session hand-off

**Date:** YYYY-MM-DD
**Release:** <release name or milestone>
**Model:** <model or effort used, if the repo defines a selection step>

**Last completed:** <issue or pull request, one line>

**In flight:** <branch or pull request, and its state, or "nothing">

**Environment:** <state outside the repo that the next session cannot derive
from the plan or the issues, or "nothing"> (optional)

**Deviations from the plan:** <each accepted deviation and why, or "none">

**Next, per the plan:** <plan work item and issue number>

**Noticed:** <gaps or surprises, each one line, or "nothing">

**Needs a decision:** <questions for the maintainer, or "nothing">
```

The hand-off is authoritative for the environment field and for nothing else.
The next-action line points at the plan. It is a hint for the next session's
deviation check, not an instruction the next session follows. "Noticed" is
not a place to leave a gap. A gap gets an issue and a plan PR, as "The lock"
requires.

## Adopting

The adoption record names the plan file path, the hand-off location (a file
path, or the tracking issue), the milestone naming, any model-selection step,
any adopter-specific close-out steps and, if it differs from the default, the
exact opening prompt. Neither the plan nor the hand-off needs to exist until a
release is planned.
