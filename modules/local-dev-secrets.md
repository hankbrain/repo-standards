# Module: local development secrets

Opt-in, for code repos. This module states the rule only. The vault name,
the scope values, the naming of the items and any host allowlists belong to a
profile or the repo's own adoption record.

Scope: local development only. Deployed environments get credentials from
whatever the deployment uses, not from this mechanism.

## Rule

A repo's `.env` never holds secret values. Secret keys hold secret references
that a secrets manager resolves, and non-secret configuration (hosts, ports,
IDs, feature flags) stays a plain value. References are resolved in one of two
ways:

- **At launch:** the secrets manager's CLI runs a command with the references
  in `.env` resolved into its environment.
- **In process:** a loader in the consumer resolves them through the secrets
  manager. It must keep every requirement under
  [In-process loaders](#in-process-loaders).

Whichever way is used:

- **A reference is never a credential.** A value that is still a reference
  when it is about to be used is a configuration error. It is never sent, and
  the code about to use it does not silently resolve it as a fallback.
- **Commit an example file** (`.env.example`) that shows the reference shape
  with no real values.
- **Never commit or keep a resolved copy** of `.env` anywhere in a repo.
  `.gitignore` covers `.env*` except the example file.
- **Reference items by title, never by opaque ID.** IDs are unreadable in
  review.
- **One item per secret, per scope.** Do not duplicate a shared secret into a
  repo-scoped item. Reference the shared item, so rotation happens once.
- **Rotating a secret edits the item**, and references do not change.
  Renaming an item or field breaks every `.env` that points at it, so search
  every repo's `.env*`, example files and READMEs first.

## In-process loaders

This section applies to repos that resolve references in the consumer process.
Launch-time resolvers remain valid, and nothing here is a rollout: a repo that
uses one keeps it, and this section adds nothing it must do. The "reference is
never a credential" rule above applies to it like any other consumer.

Every guard below is required. Sentences marked "Recommended" are not.

- **Guard configuration is trusted.** Reference allowlists, host allowlists and
  any switch that relaxes a guard come from code or other trusted
  configuration, never from the `.env` being checked. A file that can
  configure its own checks can turn them off.
- **Allowlist the references.** Resolve only references inside the vault the
  profile or adoption record names.
  Recommended: pin each key to the item it may use, so one key cannot carry
  another's secret.
- **Check the destination before every send.** When a credential goes to a
  host named in configuration, validate that host before the credential is
  used, whatever the credential's source: resolved by the loader, already in
  the environment, or set by a launch-time runner. When a reference must be
  resolved, check before the secrets manager is called.
  Recommended: allow an exact host rather than any host under a suffix of a
  shared, multi-tenant domain.
- **Treat an implicit `.env` as untrusted.** A file picked up from the working
  directory may come from a cloned or downloaded directory. The guards are
  what make reading it safe.
  Recommended: read `.env` from a fixed location, such as the repo root.
- **Resolve only what is needed, lazily.** Load the keys a feature needs when
  it runs, so help output and commands that need no credential never prompt
  for an unlock.
- **Existing environment wins.** The loader does not override a variable that
  already has a value, so launch-time runners, CI and deployed runs behave as
  before. Such a value still gets the destination check, and if it is still a
  reference it is a configuration error.
- **Values stay in memory.** Never write a resolved value to disk or logs, in
  whole or in part. Errors name the key and the reference, never a value.
  Bound the secrets-manager call with a timeout and discard its stderr.
- **Fail clearly.** A missing tool, a locked vault, a timeout, a bad reference
  or a failed guard is a configuration error, never a silent fallback.

A loader that exports resolved secrets to the process environment exposes them
to child processes, as a launch-time runner does.

## Reference shape

```
<scheme>://<vault>/<item>/<field>
```

Recommended conventions, to be filled in by the profile or adoption record:

- **Scheme:** the URI scheme the chosen secrets manager uses for references.
- **Vault:** one named vault for the repos covered.
- **Item title:** `<scope>-<system>[-<env>]`, lowercase, characters `a-z 0-9 -`
  only. Spaces, parentheses, slashes, underscores and capitals can make a
  reference invalid.
  - `<scope>` is `shared` when two or more repos use the item, otherwise the
    repo's short name.
  - `<env>` is `dev`, `stage` or `prod`, omitted when the system has a single
    environment.
  - Examples: `shared-mail-provider`, `shared-source-host`, `api-database-dev`.
- **Field names fixed by item type**, so a reference is predictable:
  - Tokens, API keys, session cookies and signing keys: `credential`.
  - Databases: `password`, with `username` and `database` alongside. Hostname
    and port are not secret and stay plain values in `.env`.
  - A system with several credentials may keep them as separate fields on one
    item, using these same names.
