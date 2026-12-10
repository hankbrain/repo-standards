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
| Session state | Where the last session stopped and what it saw | A hand-off file, overwritten each session | The close-out of each session |

Precedence, per question:

- **Scope, order and dependencies:** the plan wins.
- **Whether a piece of work is done, open or blocked:** the issues win.
- **Where to start:** neither the hand-off nor the opening prompt decides it.
  The next action is derived from the plan and the status. The hand-off is a
  pointer and a record of what the last session noticed.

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
  verified. A requirement with no build issue, or a build issue with no
  requirement, is a gap.
- **Work breakdown:** the build issues in order, each with the spec topic it
  implements and the things it depends on (other issues, tables, interfaces).
  Each is one branch and one pull request.
- **Blockers:** anything outside the repo that the release waits on, with the
  date or person to ask.
- **Plan-change table:** one row per change after the lock, with the date, the
  change, the reason and a link to the pull request or decision.

Every spec topic and build issue is filed as an issue and added to one
milestone for the release. A topic that is not an issue does not exist for the
ready check below.

## The lock

Once the plan is accepted it is locked. Nothing edits it in passing, and an
agent never edits it as part of build work.

- A change goes through its own pull request, which also adds a row to the
  plan-change table.
- A change to scope (the release definition, a matrix row, or a work item
  added, dropped or reordered) also needs a decision record. See
  [`modules/decision-log.md`](../modules/decision-log.md).
- Filling in an issue number or fixing a typo needs the pull request and the
  table row, and no decision record.

A session that finds the plan wrong proposes a plan change and stops. It does
not work around the plan.

## Dependencies

Record dependencies between plan items with native issue links, and apply the
`blocked` label to any item that cannot proceed. The rules are in
[`core/issues.md`](../core/issues.md) section 3. The plan file lists the
dependencies, and the links make them queryable.

## Ready check

A build issue is ready to start only when all of these hold. The session runs
the check before starting an issue and reports the result.

1. The issue is a row in the traceability matrix and a work item in the plan.
2. The spec topic it implements exists as a filed issue or a ratified
   document, and is not a draft.
3. Every table, interface or other artifact it depends on exists, or is the
   output of an open issue that the build issue is natively blocked by and
   labelled `blocked`.
4. Its acceptance criteria can be checked.
5. It fits one branch and one pull request. If it does not, split it and
   update the plan through a plan PR.

A failed check is a finding. File the missing issue, apply the `blocked`
label if needed, and report. Do not start building on the assumption that the
missing piece will appear.

## Session protocol

### Opening prompt

Use a neutral prompt that names the repo and the protocol and nothing else:

```text
Start a session on this repo. Follow the delivery plan session protocol.
```

The prompt does not name a next step. If the person starting the session names
one, the session still derives its own and reports any difference.

### Start

1. Read the plan, the hand-off and the milestone status.
2. Run the deviation check below.
3. Run the ready check on the next unblocked work item.
4. Give a short briefing: where the release stands, the next action according
   to the plan, the ready check result and any deviations.
5. Wait for the go-ahead. Do not start building before it.

### Deviation check

Compare, and report each difference:

- the hand-off's next action against the plan's next unblocked item;
- the plan's work breakdown against the milestone's issues (missing, extra,
  closed but not marked done);
- the hand-off's claims about open pull requests and branches against what
  exists.

### Model selection (optional)

A profile or repo may define a step between the briefing and the go-ahead
that proposes a model or effort level for the next item. The base defines no
such step and names no models. A repo that adopts one records it in its
adoption record.

### End

Close out in this order:

1. Update the issues that changed: close what is done, comment on what moved,
   file anything discovered during the work.
2. If the plan needs a change, propose it as a plan PR. Do not edit the plan
   directly.
3. Overwrite the hand-off using the template below.
4. Stop for review. The commit and push rule in
   [`core/issues.md`](../core/issues.md) section 6 still applies.

## Hand-off file

One file at a path the adoption record names. Each close-out overwrites it.
Do not append. Git history is the log. Keep it short, about twenty lines.

```markdown
# Session hand-off

**Date:** YYYY-MM-DD
**Release:** <release name or milestone>

**Last completed:** <issue or pull request, one line>

**In flight:** <branch or pull request, and its state, or "nothing">

**Next, per the plan:** <plan work item and issue number>

**Noticed:** <deviations, gaps or surprises, each one line, or "nothing">

**Needs a decision:** <questions for the maintainer, or "nothing">
```

The next-action line points at the plan. It is a hint for the next session's
deviation check, not an instruction the next session follows.

## Adopting

The adoption record names the plan file path, the hand-off file path, the
milestone naming and any model-selection step. Neither file needs to exist
until a release is planned.
