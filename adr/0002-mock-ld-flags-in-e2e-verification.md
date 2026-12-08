# 0002. Mock LaunchDarkly flags explicitly when validating flagged changes in E2E

Status: Accepted

## Context

A green E2E CI run on a feature-flagged PR does not guarantee that the flagged code path actually ran.

Suite-wide E2E LaunchDarkly harnesses that auto-enable boolean flags (for example, intercepting LaunchDarkly's client `evalx` response and rewriting `Object.keys(body)` booleans to `true`) only rewrite flags that already exist in LaunchDarkly's response payload. If a new flag has not been created yet—or does not yet have client-side SDK visibility (*"SDKs using Environment ID"*) enabled when CI runs—the key is absent from `body`, the app falls back to its code default (`false`), and every E2E test passes while running only the legacy path. As soon as the flag is later created or client-SDK-enabled in LaunchDarkly, existing E2E specs across `develop` flip onto the new path at once and can fail on load-time or navigation side effects that unit tests did not cover.

## Decision

When authoring or judging verification/validation for any PR gated behind a LaunchDarkly flag:

- **Mock the LaunchDarkly flag explicitly in E2E tests.** If an E2E test exercises a path or change behind your LaunchDarkly flag, pass an explicit per-test flag override (for example, `launchdarklyFlagsToMock: [{ name: '<flag-key>', value: true }]` and backend `X-Dutchie-LD-Overrides`) so the flag is injected even if LaunchDarkly does not return it yet.
- **Do not credit passive E2E runs as validation of a new flag.** During self-review or PR judgment, treat "CI E2E passed" without an explicit flag mock (or confirmed client-SDK exposure in LaunchDarkly before the run) as **flag-off (`false`) coverage only**—not validation of the new behavior.
- **Check ambient page behavior under `flag = true`, not just the isolated widget.** When a flagged change touches shared page state or form initialization (such as normalizing fields on load), verify untouched page load, dirty-state/Save-button state, and navigation away from the page with the flag mocked `true`, because suite-wide default-on harnesses will run every existing E2E spec on that page with the flag `true` once it is registered in LaunchDarkly.
- **Mock both states deliberately when needed.** Use explicit `{ value: true }` to validate the new path and `{ value: false }` when asserting legacy parity.

## Consequences

- E2E validation is deterministic regardless of whether the flag exists or is client-SDK-enabled in LaunchDarkly when CI runs.
- Eliminates false-green PRs that pass CI with the flag silently `false` and break `develop` once LaunchDarkly configuration catches up.
- PR reviewers and agents have an unambiguous validation rule: unmocked E2E on an unexposed flag counts as zero E2E coverage of the flagged path.
- Per-test flag mocks add minor setup that is deleted mechanically in the flag-removal PR (see [ADR 0001](0001-optimize-for-simple-flag-removal.md)).

## Example

`GetDutchie/dutchie-pos#2514` and `#2550` (POS-22945). `#2514` gated a Register customer-profile change behind `pos.customers.email-opt-in-requires-email-address.rollout`, normalizing `OptInEmail: false` in `useEditCustomerPage` when a customer had no email. When `#2514` ran CI, the flag did not yet have *"SDKs using Environment ID"* enabled in LaunchDarkly, so `launchdarkly-mocks.ts`'s `Object.keys(body)` default-on loop never saw the flag; E2E ran with the code default (`false`) and passed. Once client-SDK visibility was enabled in LaunchDarkly, existing customer-profile E2E specs ran with the flag `true` on no-email test customers and failed because `FormObserver` still compared Formik values against raw Redux customer state (`#2550`). Mocking the flag `true` in E2E—or treating unmocked E2E as unverified before merge—catches the mismatch before landing.
