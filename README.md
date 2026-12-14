# mazzdevs-swe-preferences

Personal software engineering preferences, recorded as short ADRs so agents and humans apply them consistently.

| ADR | Title |
|-----|-------|
| [0001](adr/0001-optimize-for-simple-flag-removal.md) | Build feature-flagged changes to make the flag-removal PR trivial |
| [0002](adr/0002-mock-ld-flags-in-e2e-verification.md) | Mock LaunchDarkly flags explicitly when validating flagged changes in E2E |
| [0003](adr/0003-fix-stale-data-at-the-fetch-not-by-patching-the-query-cache.md) | Fix stale server data at the fetch, not by patching the query cache |
| [0004](adr/0004-form-initial-values-come-from-fresh-data-not-effect-based-resets.md) | Initialize forms from fresh data; do not re-sync mounted forms with effects |
| [0005](adr/0005-do-not-re-check-an-invariant-an-upstream-gate-already-guarantees.md) | Do not re-check an invariant that an upstream gate already guarantees |
