# Delivery plan and session hand-off module

**Date:** 2026-12-09
**Status:** Accepted
**Superseded in part by:** 2026-12-09-align-delivery-plan-with-adopter-practice.md

## Context

A long build split across many sessions tends to put plan, state and log in
one standing issue. That issue grows without bound. Spec topics are described
inside it and never filed as issues. Each session takes its next action from
the last build step instead of from the plan, so the work drifts. A build
issue can be declared ready while it depends on a spec topic or tables that do
not exist yet. Agent-assisted builds are especially exposed because each
session starts with only what it reads.

The failure is not specific to any one repo. Any repo that delivers a release
through many issues and sessions can hit it, so the fix belongs in the base
and not in each repo's instructions.

## Decision

- Add an opt-in module,
  [`modules/delivery-plan.md`](../modules/delivery-plan.md).
- Separate three sources with one job each: the plan (a committed file),
  the status (issues in a release milestone) and the session state (a short
  hand-off that each session overwrites). Precedence is per question: the plan
  for scope, order and dependencies, the issues for done, open and blocked.
  The hand-off decides nothing, and a disagreement between sources is
  reported, not resolved silently.
- Lock the plan. A change is a plan PR with a row in the plan-change table. A
  scope change also needs a decision record.
- Reuse native issue links and the `blocked` label for plan dependencies
  instead of a new mechanism.
- Define a ready check for build issues. It requires a matrix row, a filed or
  ratified spec topic and existing dependencies (or a native blocker).
- Define a session protocol: a neutral opening prompt that names no next step,
  a start briefing followed by a wait, a deviation check, an optional
  model-selection step and an end close-out.
- Leave the model-selection step empty in the base. It names models, which are
  values for a profile to fill in.
- Add a line for the module to the adoption record template and to the
  README scope line.

## Consequences

- Adopters opt in by refreshing `base/` and recording the module, the plan
  and hand-off paths and any model-selection step in their adoption record.
  A repo that does not adopt it is unaffected.
- The hand-off file is session state and not a work list, so the core rule
  that issues are the only pending-work artifact is unchanged.
- The module is new and has no adopters yet. The first adopter that finds a
  rule that does not hold should propose a change here.
- A new base tag is cut after this lands.
