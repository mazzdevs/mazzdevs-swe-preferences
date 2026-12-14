# 0004. Initialize forms from fresh data; do not re-sync mounted forms with effects

Status: Accepted

## Context

When a form can open on stale data, a tempting fix is an effect inside the form that watches a prop and calls `resetField` / `reset` or `setValue` when it changes, usually with extra logic to avoid clobbering fields the user has already edited (`getFieldState(...).isDirty`, a ref remembering the last synced value).

That logic is hard to reason about and needs several tests (clean field, dirty field, other dirty fields). It also guards a case that usually cannot happen: the server value changing under a form the user already has open, with no action of theirs in between.

## Decision

- **Mount the form only once its initial values are current** (see [ADR 0003](0003-fix-stale-data-at-the-fetch-not-by-patching-the-query-cache.md)). The form then needs no sync logic.
- **Do not add effects that call `resetField`, `reset` or `setValue` in response to prop changes** to track server state. If a mounted form must follow the server, state the user-visible scenario that causes it and handle it explicitly (for example, a "this record changed, reload" prompt).
- **Prefer a key change to remount** when the whole record legitimately changes under the form.
- **Never silently overwrite a dirty field.** A mid-edit reset needs a visible decision for the user.

## Consequences

- Form components stay simple: initial values in, submitted values out.
- Fewer unit tests for dirty/clean sync permutations.
- A form left open for a long time can submit over a newer server value. The server's compare-and-swap or version check is the guard for that, not the form.

## Example

`GetDutchie/dutchie-nexus#3773`. `CustomerForm` gained a `useEffect`, a `useRef` and a `resetField('status', { defaultValue })` call to re-sync Status when the detail query updated, plus two tests. Once the detail page fetched fresh data before mounting the form, the effect had no reachable scenario and was removed along with its tests.
