# 0005. Do not re-check an invariant that an upstream gate already guarantees

Status: Accepted

## Context

Defensive code is cheap to write and expensive to keep. Re-checking a condition that a parent gate, route configuration or framework behavior already guarantees adds branches, props, disabled states, user-facing messages and tests, for scenarios the user cannot reach. Reviewers must read all of it to confirm it is dead.

Typical forms:
- Re-checking selected-store count or identity on a page already wrapped in a single-store gate.
- Capturing and comparing a "scope" snapshot to detect a store change while a modal dialog is open, when the modal makes the store selector inert.
- Re-checking a permission at confirm time when the action is already hidden by a `visible` flag, and the server enforces the permission.

## Decision

Before adding a guard, **name the reachable path that violates the invariant**. Trace who enforces it today (route scope gate, parent component, framework, server) and write one sentence in the PR: "this can happen when X".

- If the path is not reachable, do not add the guard. Rely on the upstream enforcer and the server.
- If it is reachable but rare and the server rejects it safely, prefer the server check. Do not duplicate it in the client with its own state and messaging.
- Keep a client guard when it protects a user-visible contract the upstream gate does not cover (for example, the super-user read-only state), and add a test that fails without it.
- Do not write tests whose only job is to exercise a guard that the earlier steps removed.
- Treat a PR where most added lines are guards, scope snapshots and their tests as a review flag, and ask for the scenario for each one.

## Consequences

- Smaller diffs that are easier to review.
- One enforcement point per invariant, so changes happen in one place.
- If an upstream gate is later removed, the guard it covered must be restored. Note the dependency in the PR description when relying on one.

## Example

`GetDutchie/dutchie-nexus#3773`. The customer directory page added `scopeMatches`, per-dialog `scope` snapshots, `locations.length` checks, a `bulkPermissions` map and `confirmDisabled` props on three dialogs, with about eight tests of mid-dialog store, permission and read-only changes. A reviewer showed the page is already single-store (`/customers/customers` is not an exact multi-store route in `route-meta.ts`, and the hub renders it through `GatedOutlet`), that a modal dialog blocks the store selector, and that bulk actions are already hidden by `visible:` flags. The redundant guards were removed. The read-only super-user gate stayed, because an end-to-end spec showed nothing else covers it.
