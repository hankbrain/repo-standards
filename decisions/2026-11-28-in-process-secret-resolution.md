# Allow in-process resolution of secret references

**Date:** 2026-11-28
**Status:** Accepted

## Context

The local development secrets module assumed a launch step resolves the
references in `.env`: a secrets manager's CLI runs the command with them
resolved into its environment. A consumer can instead resolve them in its own
process. An adopter does so because re-executing under a command runner
replaces the process and affects CLI output formatting. This keeps what the
rule protects, that `.env` holds references and never values, but the module's
wording read as if launch-time resolution were the only valid mechanism.

A loader takes on decisions a command runner never faced in the consumer's
code: which references to resolve, and where a credential may be sent. An
offline test of one loader and the library it feeds, using a fake secrets
manager and no network, found that its guards held only as far as their own
configuration was trusted:

- A host allowlist and opt-out switch read from the `.env` being checked let
  that file disable the guard. A credential already in the environment was
  then sent to a host the file chose.
- The destination was checked only when a reference was resolved, so a
  credential from the environment skipped the check.
- An unresolved reference already in the environment was sent as the
  credential.
- A prefix allowlist on references let one key carry another key's secret. A
  domain-suffix host check admitted any tenant on a shared domain.

## Decision

- References may be resolved at launch or by a loader in the consumer process.
  The core rule is unchanged.
- For every consumer, a value that is still a reference when it is about to be
  used is a configuration error. It is never sent or silently resolved.
- In-process loaders must keep the guards listed in the module. They are
  required, not advisory, because each failure is silent: the program can
  appear to work while a credential goes to the wrong place. The first three
  findings above are failures of this kind that the requirements close.
- Pinning each key to one item, allowing an exact host instead of a shared
  domain suffix, and reading `.env` from a fixed location are recommendations.
  The first two narrow what an allowlist admits. Whether a tenant owner on a
  shared domain can capture a credential sent this way is uncertain. A fixed
  location reduces exposure to an untrusted file, but the required guards are
  what make reading one safe.
- The guards name no vault, scheme or service. Those values stay in the
  ecosystem profile or adoption record.

## Consequences

- Repos with a launch-time resolver keep it. This is not a rollout, and only
  the "reference is never a credential" rule applies to them.
- A repo with an in-process loader checks it against the required guards when
  it refreshes to the tag carrying this change.
- A loader that exports resolved secrets to the process environment exposes
  them to child processes, as a launch-time runner does. The module says so
  and does not forbid it.
- The module supplies no loader implementation.
- Released as a new tag.
